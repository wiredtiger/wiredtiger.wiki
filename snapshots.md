### Snapshots:

WiredTiger will support multiple snapshots for each file.

> [mjc]  This document needs a motivation section: who is going to use snapshots? What are the use cases?  Why support both named and unnamed snapshots?  How would a user decide when to use snapshots: what are the tradeoffs?
>
> [mjc] Snapshots should be part of a durability story: in v1, WiredTiger makes no guarantees about data being preserved if there is a crash.  How much of that problem do snapshots solve?
>
> [mjc] We've thrashed some of this out in #167, including what I think of as the common case where snapshots are unnamed and deleted as soon as (1) there is a newer stable snapshot and (2) there are no readers of the snapshot.  It would be good to get the design doc updated to reflect that.

This is a file format change, we will be storing additional information in the file for each snapshot.

All snapshots will be uniquely numbered in time order, so it will be possible to determine from the schema file the order of the snapshots.

Snapshots will not be writable clones, that is, it will not be possible to modify snapshots (see below for a short discussion of the reasons). 

Snapshots will be optionally "named" (associated with a variable-length string specified by the application).

Flushing or closing a file (WT_SESSION.close, or WT_SESSION.sync without specifying a snapshot name), will create an unnamed snapshots.

Opening a snapshot will return a read-only cursor on the file as of the time of the snapshot.  When a file is opened without specifying a snapshot, the last time-ordered snapshot will be opened and a writable cursor returned. (To distinguish this from operating on a read-only snapshot, let's call this case the "live" tree.)

Any snapshot may be deleted if it has no open cursor, it is not a requirement the snapshots be deleted in any particular order.

In the current system, there's a single free list to which we discard pages and from which we allocate pages, that is, if a page is "freed", it may immediately be re-used.  To implement snapshots, we will add two additional lists: an "allocated" list (used to log pages allocated since the last snapshot) and a "discarded" list (used to log pages determined to no longer be useful since the last snapshot).

A snapshot will be defined by three pieces of information: the root page and the allocated and discarded lists.  All three are locations in the file (address cookies), stored in the schema file.   The file's free-list will be handled as before, entirely in the block manager layer.

### Allocated and discarded lists in the live tree:

When we first open a file to create the live tree, we read in the free list and last time-ordered snapshot of the file.  We ignore the allocated and discarded lists from the last snapshot (in other words, we re-create the situation that existed immediately after the last snapshot was made).

* As an optimization, whenever we read the last snapshot to create the live tree, we'll check if the file grew after the snapshot was made: if so, we'll truncate the file to the end-of-file recorded for the snapshot, as any blocks after that point must have been allocated after the last snapshot.

Whenever we create a snapshot from the live tree, we'll write out both the allocated and discarded lists, as well as the current end of file, as part of the snapshot.  The live tree's allocated and discarded lists will be cleared.

When running in the live tree, allocating a page is done by moving a page from the free list to the allocated list; when page reconciliation determines a page is no longer useful, the page is added to the discarded list.

* As an optimization, whenever a page being placed on the discarded list also appears on the allocated list, instead of placing it on the discarded list, it will be removed from the allocated list and added to the free list.

### Snapshot Deletion:

When a snapshot is deleted, and there is a previous snapshot but no subsequent snapshot, the pages on the snapshot's allocated list are moved to the free list, and the pages on the snapshot's deleted list are merged into the previous snapshot's deleted list.  Then, any pages that appear in both the previous snapshot's allocated and deleted lists are removed from both lists and moved to the free list, and the previous snapshot's allocated/deleted lists are re-written.

When a snapshot is deleted, and there is a subsequent snapshot, the pages on the snapshot's allocated/deleted lists are  merged into the subsequent snapshot's allocated/deleted list.  Then, any pages that appear in both the subsequent snapshot's allocated and deleted lists are removed from both lists and moved to the free list, and the subsequent snapshot's allocated/deleted lists are re-written.

When the first snapshot in the system is deleted, the pages on any subsequent snapshot's deleted list are moved into the free list and the subsequent snapshot's deleted list is re-written.
        
### Schema file entries:

The schema file currently has an entry for each file's root page, of the form:

```
key=root:[file name]
value=root address
```

This will change to:
```
key=snapshot:[file name]:[snapshot name]:[time-stamp]:[snapshot ID]
value=[root-address]:[allocated list address]:[deleted list address]
```

Note that the "snapshot name" will be empty in the case of an unnamed snapshot.

### Changed APIs:

##### WT_SESSION.close:

Change close to call WT_SESSION.sync before closing its handle.

##### WT_SESSION.drop:

Takes three additional configuration arguments:
```
1. "snapshot=name", which discards the specified snapshot,
2. "snaptime=time", which discards the snapshot taken at the specified time.
3. "snapshotall", which discards all snapshots but the last one.
```

##### WT_SESSION.open_cursor:

Takes three additional configuration arguments:
```
1. "snapshot=name", which opens a read-only cursor on the specified snapshot,
2. "snaptime=time", which opens a read-only cursor on a snapshot at or as close as possible before the specified time,
3. "snapafter=time", which opens a read-only cursor on a snapshot at or as close as possible after the specified time.
```

If a snapshot is specified, a read-only cursor is returned into the snapshot.   If no snapshot is specified, the last snapshot is read, a live tree is created, and a writable cursor is returned into the live tree.

##### WT_SESSION.salvage:

Discards all snapshots, salvages the file and creates an unnamed snapshot.

##### WT_SESSION.sync:

By default, WT_SESSION.sync will create an unnamed snapshot and then delete any previous unnamed snapshots.

WT_SESSION.sync will take an additional configuration argument, "snapshot=name", that will allow applications to name snapshots.

##### WT_SESSION.verify:

Verifies all of the snapshots in the file (there's going to need to be some work to avoid repeatedly verifying the same physical pages over and over).  Additionally, it might be worth while having a mode where verify would clean up the free list (after verification, we'd know which pages should be a on a free-list but aren't), and discard any snapshots that didn't verify (it's a clean-up mode that avoids doing a full salvage of the file, some of the snapshots might be valid and we can use them).

### Implementation Notes:

Split apart the code in btree/bt_handle.c and move most of __wt_btree_open() and __wt_btree_reopen() functions out of the btree layer.  The btree code should only be responsible for opening a handle on a single chunk of information, which is the snapshot retrieved from the schema layer and passed into the btree code.

Change the schema-level cursor open code to handle snapshot identification, defaulting to the last snapshot in the file the case of no snapshot being specified.

A snapshot cursor's set_key, set_value, insert, update, and remove methods should be references to __wt_cursor_notsup().

Add a schema-level snapshot method for tables and files: the table code loops through its entries, snapshots each underlying WT_BTREE handle, the file code snapshots a single WT_BTREE handle.  File snapshot will be the sync call into the btree code which will use the eviction server to perform the sync call functionality, then call into the block manager to manipulate the allocated/discarded lists.

The rest of this work is manipulating the allocated/discarded lists, and I'm planning to implement most of that in the block manager (which is a triumph of reality over layering).  I'd much rather not do it that way: what I'd prefer is to have the btree layer entirely own snapshots and the allocated/discarded lists (writing the lists out at each snapshot, reading, merging and and re-writing the lists when snapshots are deleted, and calling the block manager only to truly "free" blocks to the free list), and have the block manager only own the free list.  In other words, there's no reason the block manager needs to know anything about snapshots.   The problem is the btree layer only has logical address cookies as opposed to file offsets/length pairs.  This means the btree layer can't merge adjacent entries in the discard list (so we'll potentially write much larger discard lists and merging the discarded lists during snapshot deletion will be just concatenation), and we'll spend a lot more memory and CPU manipulating variable-length strings in the btree engine rather than manipulating fixed-size offset/length pairs in the block manager.

To make this work, I think we'll need block manager level snapshot create/remove APIs.  Something like:

```
block-manager.snapshot_write(
        WT_SESSION_IMPL *session,       /* enclosing session */
        WT_ITEM *buf,                   /* returned snapshot information */
        uint8_t *root,                  /* root address */
        uint32_t *root_size)

block-manager.snapshot_remove(
        WT_SESSION_IMPL *session,       /* enclosing session */
        WT_ITEM *buf,                   /* returned previous snapshot information */
        uint8_t *snapshot,              /* snapshot address */
        uint32_t *snapshot_size,
        uint8_t *previous,              /* previous snapshot address (if any) */
        uint32_t *previous_size,
        uint8_t *next,                  /* previous snapshot address (if any) */
        uint32_t *next_size)
```

Alternatively, we could avoid the snapshot-create API by setting a flag whenever the root page is written, what we're saying then is that the act of writing the root page creates a snapshot.

The snapshot-creation code should flush the file to disk, before returning success.

We'll need a snapshot-remove API regardless, the block manager needs to know which two snapshots are being merged.   (There is also a bit of confusion here as to the level of the system that will be responsible for ensuring that free'd blocks, loaded into the file's free list, are not subsequently lost should the system crash: I've been thinking we could always do a snapshot of the live tree as part of doing a snapshot removal, but a better approach might be to delay snapshot removal from the schema file until either a snapshot is done normally?)

> > [keith] I've been looking at the structure of the code with respect to the snapshot changes.
> >
> > [keith] The question is if a snapshot has its own WT_BTREE structure, or if there is a shared WT_BTREE structure referenced by all of the snapshots. We used to have a btree per file, mapping a WT_BTREE to a single file, but with snapshots that is no longer the case.
>
> [mjc] As discussed, it will be simplest for the schema layer if there is a 1:1 relationship between WT_BTREE handles and snapshots.  The code to lookup a btree handle will need to deal with snapshots, but that seems unavoidable.

### Writable snapshots:

The problem with supporting writable snapshots is the algorithm used in snapshot deletion: once a snapshot branches, pages might appear to be deleted (allocated in snapshot #3, deleted in snapshot #4, free'd when snapshot #3 is deleted), but if snapshot #3 was modified, then the page might appear in snapshot #3a and so it's still in use.  In other words, once the relationship between the snapshots is no longer linear, it's more difficult to find the "next" snapshot (but possible by including more information in the schema file when creating a snapshot), and it's far more difficult to determine if a block is in use.   Absent some clever idea, we either have to disallow writable snapshots or maintain auxiliary information as to where every block is used: for more discussion, see [Tracking Back References in a Write-Anywhere File System] (http://www.eecs.harvard.edu/~pmacko/papers/backref-fast10.pdf).

### Questions:

1. I'm planning to use the current locking mechanisms here, that is, instead of opening a "file" described in the schema table, we'll be opening a "snapshot" described in the schema table.  Does that increase in the number of objects being handled in the schema layer cause problems?

2. We're treating "snapshot" and "consistency point" as the same thing in this design, and that's not necessary, we could create snapshots that weren't consistent until some future time.  The advantage is that a snapshot could be done lazily, so a snapshot of a complex object (table) could be consistent: we'd block table modifications only long enough to update meta-data in each underlying file of the table and then do copy-on-write until the snapshot was complete.   In the current design, the only way to make the snapshot of a complex object consistent is to block modifications until each underlying file finishes its snapshot, which potentially requires waiting for a large amount of disk I/O. 
