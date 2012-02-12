### Snapshots:

WiredTiger will support multiple snapshots for each file.

This is a file format change, we will be storing additional information in the file.

All snapshots will be uniquely numbered in time order, so it will be possible to determine from the schema file the order of the snapshots.

Snapshots will be optionally "named", that is, associated with a variable-length string specified by the application.

Flushing or closing a file (WT_SESSION.close or WT_SESSION.sync), will create an unnamed snapshot, logically last in the time-ordered list of snapshots.

Opening a snapshot will return a read-only cursor on the file as of the time of the snapshot.  When a file is opened without specifying a snapshot, the last time-ordered snapshot will be opened and a writable cursor returned. (To distinguish this from operating on a snapshot, let's call this case the "live" tree.)

Any snapshot may be deleted if it has no open cursors (deleting a snapshot may or may not free pages from the underlying file, and/or make new pages available for allocation).  It is not a requirement the snapshots be deleted in any particular order.

In the current system, there's a single free list to which we discard pages and from which we allocate pages, that is, if a page is "freed", it may immediately be re-used.  This will change to into two lists: an "allocation" list, from which we allocate pages, and a "discard" list, which is a list of pages determined to no longer be useful within the current snapshot.  To be clear, the discard list is a list of pages that were deleted or emptied or for whatever reason no longer contain useful data, since the last snapshot was made.  Each snapshot as well as the live tree will have both of these lists (but the lists will only be modified in the live tree, of course).

A snapshot is defined by three pieces of information: the root page and the snapshot's allocation and discard lists.  They are all locations in the file (address cookies), stored in the schema file.

### Allocation and discard lists in the live tree:

The big change required to implement snapshots will be splitting the current free-list into the paired allocation and discard lists.

Because snapshots are read-only, we ignore the allocation and discard lists for the purposes of snapshots, except when a snapshot is deleted (more on that later).  The only place the lists actually change is in the live tree.

Whenever we create a snapshot from the live tree, we'll record both the allocation and the discard lists, as well as the current end of file, as part of the snapshot. The live tree's allocation list will be left unchanged, the live tree's discard list will be cleared.

When we open a file, we read in the last time-ordered snapshot of the file, which includes reading in the allocation list.  We ignore the discard list from the last snapshot (in other words, we re-create the situation that existed immediately after the last snapshot was made).

* As an optimization, whenever we read the last snapshot to create the live tree, we'll check if the file grew after the snapshot was made: if so, we'll truncate the file to the end-of-file recorded for the snapshot.

When running in the live tree, we allocate pages from the allocation list; when page reconciliation determines a page is no longer useful, the page is added to the discard list.

* As an optimization, whenever a page being placed on the discard list is past the last snapshot's end-of-file, the page will instead be placed on the allocation list, as it must have been first allocated since the last snapshot. 
* As an optimization, whenever there are no snapshots in the system, a page being placed on the discard list will instead be placed on the allocation list, that is, a system without snapshots will not maintain a discard list, and will behave like the current system.  This will keep the file more compact when snapshots are not in use.

To summarize, when a snapshot is made, the live tree's allocation and discard lists are recorded, and the discard list is cleared. When a snapshot is read to create the live tree, the allocation list is read in, the discard list is ignored.

### Snapshot Deletion:

The allocation list is ignored when snapshots are deleted.

When the first time-ordered snapshot in the system is deleted, the snapshot's discard list is merged into the live tree's allocation list, and a new unnamed snapshot for the file is created.  (It is not necessary to create a new snapshot for correctness, but that will minimize page loss if the system crashes.)

```
1. Read in the snapshot's discard list
2. Add the snapshot's discard list and allocation list file locations to the snapshot's discard list.
3. Merge the snapshot's discard list into the live tree's allocation list
4. Create an unnamed snapshot.
```

When any other snapshot in the system is deleted, its discard list is merged into the previous snapshot's discard list, and that discard list is re-written and the schema file updated.

```
1. Read in the snapshot's discard list
2. Add the snapshot's discard list and allocation list file locations to the snapshot's discard list.
3. Read in the previous snapshot's discard list
4. Merge the two snapshot discard lists
5. Record the merged snapshot discard lists as the discard list for the previous snapshot.
```
        
### Schema file entries:

The schema file currently has an entry for each file's root page, of the form:

```
key=root:[file name]
value=root address
```

This will change to:
```
key=snapshot:[file name]:[snapshot name]:[time-stamp]:[snapshot ID]
value=len/root-addresss, len/free-address
```

Note that the "snapshot name" will be empty in the case of an unnamed snapshot.

### New and changed APIs:

Add the snapshot method:

```
int WT_SESSION.snapshot( 
    WT_SESSION *session,        /* session handle */
    const char *uri,            /* file or table */
    const char *name,           /* snapshot name */
    const char *config);        /* configuration */
```

Change several methods:

##### WT_SESSION.open_cursor:

Takes three additional configuration arguments:

```
1. "snapshot=name", which opens a cursor on the specified snapshot,
2. "snaptime=time", which opens a cursor on a snapshot at or as close as possible before the specified time,
3. "snapafter=time", which opens a cursor on a snapshot at or as close as possible after the specified time,
4. "readonly", which opens a read-only cursor.
```

If a snapshot is specified, a read-only cursor is returned into the snapshot.   If no snapshot is specified, and no live tree is available, the last snapshot is read, a live tree is created, and a writable cursor is returned into the live tree.

##### WT_SESSION.drop:

Takes three additional configuration arguments:
```
1. "snapshot=name", which discards the specified snapshot,
2. "snaptime=time", which discards the snapshot taken at the specified time.
3. "snapshotall", which discards all snapshots,
```

If deleting the specified snapshot makes an unnamed snapshot the earliest snapshot in the system (that is, a snapshot resulting from closing the file), the unnamed snapshot will be silently discarded.

##### WT_SESSION.salvage:

Discards all snapshots, salvages the file and creates an unnamed snapshot.

##### WT_SESSION.sync:

Removed (it's the same thing as creating an unnamed snapshot).

### Implementation Notes:

Split apart the code in btree/bt_handle.c and move most of __wt_btree_open() and __wt_btree_reopen() functions out of the btree layer.  The btree code should only be responsible for opening a handle on a single chunk of information, which is the snapshot retrieved from the schema layer and passed into the btree code.

Change the schema-level cursor open code to handle snapshot identification, defaulting to the last, unnamed snapshot in the case of no snapshot being specified.

Add support for read-only cursors, either add checks in cursor methods or have read-only cursors fill in references to __wt_cursor_notsup() for set_key, set_value, insert, update, and remove methods.

Delete the WT_SESSION.sync method.

Change the WT_SESSION.close method to create an unnamed snapshot.

Add a schema-level snapshot method for tables and files: the table code loops through its entries, snapshots each underlying WT_BTREE handle, the file code snapshots a single WT_BTREE handle.  File snapshot will be a call into the btree code (replacing the current sync code), which will use the eviction server to perform the sync call functionality, then call into the block manager to manipulate the allocation/discard lists.

The rest of this work is manipulating the new allocation/discard lists, and I'm planning to implement most of that in the block manager (which is a triumph of reality over layering).  I'd much rather not do it that way: what I'd prefer is to have the btree layer entirely own snapshots and the discard list (writing the discard list out at each snapshot, reading, merging and and writing it when snapshots are deleted, and calling the block manager only to truly "free" blocks to the allocation list), and have the block manager only own the allocation list.  In other words, there's no reason the block manager needs to know anything about snapshots.   The problem is the btree layer only has logical address cookies as opposed to file offsets and length pairs.  This means the btree layer can't merge adjacent entries in the discard list (so we'll potentially write far larger discard lists and merging the discard lists during snapshot deletion will be simple concatenation), and we'll spend a lot more memory and CPU manipulating variable-length strings in the btree engine rather than manipulating fixed-size offset/length pairs in the block manager.

To make this work, I think we'll need block manager level snapshot create/remove APIs.  Something like:

```
block-manager.snapshot_write(
        WT_SESSION_IMPL *session,       /* enclosing session */
        WT_ITEM *buf,                   /* returned snapshot information */
        uint8_t *addr,                  /* root address */
        uint32_t *addr_size)            /* root address length */

block-manager.snapshot_remove(
        WT_SESSION_IMPL *session,       /* enclosing session */
        WT_ITEM *buf,                   /* returned previous snapshot information */
        uint8_t *snapshot_addr,         /* snapshot address */
        uint32_t *snapshot_size,        /* snapshot address length */
        uint8_t *previous_addr,         /* previous snapshot address (if any) */
        uint32_t *previous_size)        /* previous snapshot address length */
```

Alternatively, we could avoid the snapshot-create API by setting a flag whenever the root page is written, what we're saying then is that the act of writing the root page creates a snapshot.

We'll need a snapshot-remove API regardless, the block manager needs to know which two snapshots are being merged, or if the discarded blocks from the removed snapshot are being loaded into the current allocation list.   (There is also a bit of confusion here as to the level of the system that will be responsible for ensuring that discarded blocks, loaded into the current allocation list, are not subsequently lost should the system crash: I've been thinking we could always do a snapshot as part of doing a snapshot removal, but a better approach might be to delay snapshot removal from the schema file until either a snapshot is done normally?)

### Questions:

1. We don't currently support "read-only" cursors.  Since a snapshot's cursor will be read-only by definition and we'll have to check that in the cursor methods, I'm surfacing a read-only configuration option for applications that returns a read-only cursor.

2. I'm planning to use the current locking mechanisms here, that is, instead of opening a "file" described in the schema table, we'll be opening a "snapshot" described in the schema table.  Does that increase in the number of objects being handled in the schema layer cause problems?

3. We could do maintain more compact trees by maintaining an "allocation" list, the list of pages allocated by the live tree, which should result in more compact trees at the cost of some CPU whenever a page is being placed on the discard list and some number of file chunks to store the allocation list when a snapshot is created.

4. There's no reason we can't support snapshot modification, that is, you can move the snapshot forward separately from the main tree, if you want, it's basically forking the database.
