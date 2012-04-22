### Snapshots:

WiredTiger supports multiple snapshots for each object; snapshots are read-only, static views of the object.

Intended uses of snapshots are:
* coarse-grained durability: snapshots are a relatively heavy-weight operation, but can be used to ensure durability across application or system failure.  When an object is initially opened, the most recent snapshot in the object is opened and the object rolls forward from that point.
* time-travel and hot-backup (snapshots are consistent views of the object as of a particular time).

Snapshots are not writable clones, and it is not possible to roll forward from any snapshot other than the last in the object (see the implementation notes for a short discussion of the reasons). 

Snapshots are named: applications can name snapshots using arbitrary strings.  Any snapshot not named by the application use the name "WiredTigerInternalSnapshot".  (Snapshots not named by the application are those created by closing a modified file , or flushing a modified file by calling the WT_SESSION.sync method without specifying a snapshot name.)   Applications may use this name, as there is nothing special about it, although it's unclear why they would.

[keith: if an application opens WiredTigerInternalSnapshot explicitly, that would make it read-only and a subsequent open by a different cursor in write-mode might fail?]

Creating a new snapshot deletes all previous snapshots of the same name, as well as all snapshots named WiredTigerInternalSnapshot, that is, there is never more than a single snapshot of any name and creating a new snapshot means that no previous internal snapshot need be maintained.   If a snapshot which would be deleted is currently open in a cursor, the attempt to create a new snapshot will fail.  Any snapshot may be deleted if it has no open cursor, it is not a requirement snapshots be deleted in any particular order.

Snapshots are ordered, and it is possible to determine from the schema file the order of the snapshots.

Opening a snapshot returns a read-only cursor on the snapshot.  When a file is opened without specifying a snapshot, the last snapshot in the file is opened and a writable cursor returned. (To distinguish this case from operating on a read-only snapshot, we refer to this case as the "live" tree.)

In previous releases, WiredTiger had a single free list to which we discarded pages and from which we allocated pages, that is, if a page was "freed", it might immediately be re-used.  Snapshots require we maintain three lists per snapshot: an "allocated" list (used to track pages allocated since the last snapshot), a "discarded" list (used to track pages determined to no longer be useful since the last snapshot), and an "available" list (used to track pages that can be re-used).

More specifically, snapshots are defined by a few pieces of information:
* the root page
* the allocated, available and discarded lists
* the file size after the snapshot was written
* the file's write-generation

The locations, size, and checksums of the root page and lists, the file's size and the file's write-generation are stored in the schema file, associated with the name of the snapshot.   (We only discuss the file's write-generation further: suffice it to say it's required for file salvage.)

Creating a snapshot flushes the file to disk, before returning.

### The live tree:

Whenever we write a snapshot from the live tree, we'll write out the three lists along with the root page, and note the final length of the file after those writes.  There's a separate block-manager API to create a snapshot, but from the btree level it's clear the act of writing the root page creates a snapshot.

Whenever we read the most recent snapshot to create the live tree:

* we truncate the file to its length as of when the snapshot was made, as we know any blocks written after the snapshot in the file  were necessarily written after the snapshot.   This means any changes made after the most recent snapshot are discarded after application or system failure.
* we only read in the available list, we'll ignore the allocation and discard lists.  In other words, the allocation and discard lists are fixed as of the writing of the snapshot, but the available list is used for page allocation as the file is updated.

When running in the live tree, allocating a page is done by taking a page from the available list, or, if the available list is empty, extending the file; in both cases, the new page is added to the allocation list.  When the btree layer determines a page is no longer useful, the page is added into the live tree's discarded list.

### Snapshot Deletion:

Snapshot deletion is done as follows:

1. Iterate through each snapshot being deleted and merge its allocation and discard lists into the lists of the next snapshot in the file, or the lists of the live system, if there is no subsequent snapshot.
2. Any modified snapshots and the live system, if modified, are checked for block ranges that appear on both their allocation and discard lists, and those blocks are removed from their respective lists and added to the live system's available list.
3. Any modified snapshots have their changed allocation and discard lists re-written into the file.
4. A new snapshot is written for the live system.
5. The schema file is updated with new information for all modified snapshots and the live system.
    
### Schema file entries:

The schema file has an entry for each snapshot, of the form:

```
snapshot=([name]=(addr="[snapshot cookie]",order=N,time=seconds.nano-seconds), ...)
```

where [name] is the name of the snapshot and [snapshot cookie] is the information created by the block manager interface to define this snapshot.  There is a order for the snapshot as well, which is simply the order of the snapshot in the file, and finally there is a time-stamp for when the snapshot was taken.   There will be as many entries as there are snapshots in the file.

This information can be displayed using the -s option of the "wt list" command.   For example:

```
% wt list -s
file:WiredTiger.wt
file:__wt
	                   thread-1: Sun Apr 22 12:34:10 2012
	                   thread-5: Sun Apr 22 12:34:10 2012
	                   thread-7: Sun Apr 22 12:34:15 2012
	                   thread-8: Sun Apr 22 12:34:15 2012
	                   thread-2: Sun Apr 22 12:34:15 2012
	                   thread-3: Sun Apr 22 12:34:15 2012
	                   thread-6: Sun Apr 22 12:34:16 2012
	                   thread-4: Sun Apr 22 12:34:16 2012
	 WiredTigerInternalSnapshot: Sun Apr 22 12:34:16 2012
```

### Snapshot APIs:

##### WT_SESSION.close:

Calling WT_SESSION.close creates a snapshot for any modified file.

##### WT_SESSION.drop:

WT_SESSION.drop takes four additional configuration arguments:
```
1. "snapshot=name", discard the specified snapshot,
2. "snapfrom=name", discard all snapshots after, and including, the named snapshot
3. "snapto=name", discard all snapshots before, and including, the named snapshot
4. "snapall=true/false", discard all snapshots
```

##### WT_SESSION.open_cursor:

WT_SESSION.open_cursor takes one additional configuration argument:
```
1. "snapshot=name", opens a read-only cursor on the snapshot,
2. "snaptime=time", opens a read-only cursor on a snapshot at or close as possible before the time,
3. "snapafter=time", opens a read-only cursor on the snapshot at or close as possible after the time.
```

[keith: snaptime and snapafter are not yet implemented]

##### WT_SESSION.salvage:

WT_SESSION.salvage discards all snapshots, salvages the file and creates a snapshot.

##### WT_SESSION.sync:

WT_SESSION.sync takes one additional configuration argument:
```
1. "snapshot=name", create the named snapshot.
```

If a snapshot name is specified, WT_SESSION.sync creates a snapshot using the name, whether or not the file has been modified.  If no snapshot name is specified, WT_SESSION.sync creates a snapshot using the default name, but only if the file has been modified.

##### WT_SESSION.verify:

WT_SESSION.verify verifies all snapshots in the file.

### Implementation Notes:

This is a file format change, are storing additional information in both the underlying files and the schema file for each snapshot.

A new data structure, the WT_SNAPSHOT array, is created in the session layer and passed through the btree layer into the block-manager layer.  In summary, the session layer sets up an array of snapshots, the btree layer modifies that array based on the changes specified by the application, and the block-manager implements the changes, updating the snapshot array with new information.  After the block-manager and btree layer return, the session layer updates the schema file based on the modified WT_SNAPSHOT array.

Snapshots are single-threaded above the block-manager, and additionally further single-threaded in the block manager (modifying the three lists cannot be done while other threads are accessing them).

Snapshot naming and locking are done in the schema layer above the btree code: the logical name of a btree object is a concatenation of the snapshot name and the file name.

[keith: snapshot naming and locking are not yet implemented]

A snapshot cursor's set_key, set_value, insert, update, and remove methods return ENOTSUP.

The allocated, available and discarded lists are implemented in the block manager (which is a triumph of reality over layering).  I'd rather not do it that way: what I'd prefer is to have the btree layer entirely own snapshots and the allocated and discarded lists (writing the lists out at each snapshot, reading, merging and and re-writing the lists when snapshots are deleted, and calling the block manager only to truly "free" blocks to the available list), and have the block manager only own the available list.  In other words, there's no reason the block manager needs to know anything about snapshots.   The problem is the btree layer only has logical address cookies as opposed to file offsets/length pairs.  This means the btree layer can't merge adjacent entries in the discard list (so we'll potentially write much larger discard lists and merging the discarded lists during snapshot deletion will be just concatenation), and we'll spend a lot more memory and CPU manipulating variable-length strings in the btree engine rather than manipulating fixed-size offset/length pairs in the block manager.

### Writable snapshots:

The problem with supporting writable snapshots is the algorithm used in snapshot deletion: once a snapshot branches, pages might appear to be deleted (allocated in snapshot #3, deleted in snapshot #4, free'd when snapshot #3 is deleted), but if snapshot #3 was modified, then the page might appear in snapshot #3a and so it's still in use.  In other words, once the relationship between the snapshots is no longer linear, it's more difficult to find the "next" snapshot (but possible by including more information in the schema file when creating a snapshot), and it's far more difficult to determine if a block is in use.   Absent some clever idea, we either have to disallow writable snapshots or maintain auxiliary information as to where every block is used: for more discussion, see [Tracking Back References in a Write-Anywhere File System] (http://www.eecs.harvard.edu/~pmacko/papers/backref-fast10.pdf).

### Lazy snapshots:

We're treating "snapshot" and "consistency point" as the same thing in this design, and that's not necessary, we could create snapshots that weren't consistent until some future time.  The advantage is that a snapshot could be done lazily, so a snapshot of a complex object (table) could be consistent: we'd block table modifications only long enough to update meta-data in each underlying file of the table and then do copy-on-write until the snapshot was complete.   In the current design, the only way to make the snapshot of a complex object consistent is to block modifications until each underlying file finishes its snapshot, which potentially requires waiting for a large amount of disk I/O.