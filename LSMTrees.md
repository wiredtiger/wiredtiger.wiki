## Motivation

Common benchmark workloads measure the sustained throughput under a load of random inserts, where either the key range is chosen so that inserts are very unlikely to conflict (e.g., 128-bit hashes), or where inserts are expected to overwrite existing values.  With the current version of WiredTiger and most conventional storage engines, this leads to a performance graph that looks something like this:

<center><img alt="performance graph" src="suite_1db_dio_gz4.png" width="66%" /></center>

That is, inserts are very fast while the data set remains in cache, but once the tree overflows the cache, performance drops significantly.  There are two factors involved:

1. once the data fills the cache, new inserts have some probability of going to a page that is not in cache, requiring a read; and
2. the cache is full of dirty pages, so pages have to be written to free space in the cache before the read can be satisfied.

### Benchmark

The Basho benchmark to evaluate LevelDB vs InnoDB [basho bench][] did the following:

* insert 100 million items with integer keys (1, 2, ..., 100M)
* 100 byte values

In other words, a total of 10.4GB data (assuming 4 byte keys), where the key size is 400MB.

The goal should be over 20K inserts / second, and the 99th percentile latency under 0.25ms.  This should be sustained regardless of data volume, which implies no I/O in the ordinary insert path.  In contrast, random reads have ~20ms 99th percentile latency and a throughput around 100 reads / second.

## Constraints

* The total amount of disk space required should be predictable.  For example, LSM trees may require 2x the storage space of a single tree.  On expensive storage such as SSDs, this bound translates directly into hardware cost.
* The WiredTiger cursor API should be fully implemented for this type of storage: it should look much like "file:" data objects. 

## Interface

The API for LSM trees should be virtually identical to accessing a WiredTiger file:

```c
WT_CURSOR *c;

session->create(session, "lsm:bucket", NULL);
session->open_cursor(session, "lsm:bucket", NULL, "overwrite", &c);
for(;;) {
    c->set_key("key");
    c->set_value("data");
    c->insert();
}
```

The normal cursor interface will be fully implemented for LSM trees.

A new URI type will be introduced because LSM trees involve multiple files and will primarily require a new cursor implementation, as described below in the Implementation Notes.

Tables can be created over LSM trees with an extension to the `WT_SESSION::create` method:

```c
session->create(session, "table:T", "type=lsm");
```

The default `type` will continue to be `btree`.

Applications can configure an LSM tree with Bloom filters with the following syntax:

```c
session->create(session, "lsm:bucket", "type=lsm,bloom=error_probability");
```

> [keith] We can implement and roll-out the LSM trees before we do bloom filters.

In an LSM tree, files need to be merged to bound the time required to read a record.  This will be triggered by a call to `WT_SESSION::sync` on an LSM tree.

> [keith] Why would sync do the merge?   That's going to make snapshots even slower than they are now.  Also, there's no code commonality, merges don't share any code with sync.

> [keith] We want to merge the LSM trees from the command line wt utility, but, a merge has to update the schema file, which the wt utility can't do in a running system.
  
### Caveats

If a bloom filter is required, the application will need to supply sizing configuration when the LSM tree is created.

## Design

As described in the [lsm paper], we propose splitting the logical tree into several physical pieces so that the most-recently-updated portion of data is in a tree that fits entirely in memory.

<center><img alt="Figure from LSM paper" src="lsm-fig-components.png" width="66%" /></center>

Once the in-memory tree reaches a threshold size, a new in-memory tree will be created and the old tree synced to disk.  Once written to disk, trees are read-only, though they are merged in the background with other on-disk trees to minimize the cost of reads.

> [keith] Should the threshold size be configurable?

> [keith] Do you intend to sync the tree explicitly, or let eviction gradually push it out?

With this structure, "blind writes" can be performed entirely on the in-memory tree.  This corresponds to the `"overwrite"` configuration in the WiredTiger `open_cursor` method.

Deletes will be implemented by inserting an empty record into the in-memory tree.  Applications will not be permitted to store empty records in LSM trees.

> [keith]
Did you consider a separate tree that holds the deleted values, that is, each LSM has two trees, one of which is the existing values, one of which are the deleted values?   If there aren't many deleted values (and for many workloads there won't be, this is a high-rate-of-insert design), the deleted tree should be small.

> > [michael]
I did think about it a little.  My concern is that it makes every operation access twice as many btrees.  Even blind inserts would need to make sure the key being inserted is not in the deleted tree.  If the deleted tree is small, that extra lookup may not cost much, but it will be a bottleneck for concurrent inserts.
> >
That said, the more I think about it, the less I like empty values.  One additional problem they cause is that indices make extensive use of empty values, and indices are one of the places where LSM trees are particularly useful.
> >
Another thought I had was to modify values on the way through to create an out-of-bound value (in effect, adding a "deleted" column), but that is space inefficient and doesn't work for fixed-width values.
> >
I guess I could live with a tree of deleted items (per LSM component), but only create the tree lazily when the first record is deleted.  Then the extra checks can be skipped for workloads with no deletes...  I'm pretty sure that's going to lead to some ugliness but I think I can make it work.  It's the best idea I've got at the moment.

> > > [keith]
I was thinking of some kind of encoding in the cursor layer, too.  What fixed-width values are you concerned with?  Column-store is already LSM-like because you can only insert at the tail of the tree, so I think we're only talking about row-store btrees.  So, imagine a cheap encoding: any entry that's a single 0x1 byte is a deleted entry.  If the application attempts to insert a single 0x1 byte as the key, we make it two 0x1 bytes (any get/set of byte-strings consisting of only 0x1 bytes get one additional 0x1 byte appended/discarded from the byte string in the LSM cursor functions).   Given a low probability of actually inserting strings of 0x1 bytes, it's cheap computationally, it's space efficient, and we can discard the 0x1 bytes during the merge if we want to. 

Operations that need to check for existence of records, including search as well as checked inserts and updates, use the following algorithm:

```
for i in 0..k:
    if key in c[i]:
        if c[i][key] == '': break
        return 0
return WT_NOTFOUND
```

This may be acceptable for applications where read performance is non-critical.  With some moderate assumptions, reads may be 3x slower than reading from a single tree containing all of the data.

### Bloom filters

If this read overhead is unacceptable, the usual approach is to add Bloom filters, which reduce the probability of reading from on-disk trees.   The tradeoff is some additional space and some additional work during the merge phases.  Then the lookup algorithm becomes:

```
for i in 0..k:
    if b[i] != NULL and not bloom_contains(b[i], key): continue
    if key in c[i]:
        if c[i][key] == '': break
        return 0
return WT_NOTFOUND
```

A Bloom filter is a bitmap where _k_ bits are set using _k_ different hash functions for each key in a collection.  To check whether a key is in the collection, check whether all of its _k_ bits are set in the bitmap.  If all of the bits are set, the key may be in the collection, but there is a chance of a false positive depending on the proportion of zero bits in the bitmap.  If any bit is not set, the key is definitely not in the collection and further searching can stop.

The [bloom lesshash][] paper describes how to create a Bloom filter with any number of bits _k_ using just two hash functions, without any loss of precision.

There are two main parameters when configuring a Bloom filter: _k_, the number of bits per key and the total number of bits in the bitmap, which should be larger than _k_ times the expected maximum number of items in the collection.  Otherwise, most of the bits are set to 1 and there are too many false positives.

We plan to optionally create one Bloom filter in the background for each tree on disk.  There are two complexities:

* we can merge the bitmaps at the same time that we merge trees on disk by doing a logical OR.  This is only possible if we make all of the Bloom filters the same size, regardless of the size of each tree.  This is only feasible if the application can reasonably configure a maximum size that all bitmaps can share.
* Bloom filters can't handle deletes.  Tombstone records could be ignored, making reads of deleted records more expensive than reads of records that were never inserted; or deleted keys could be used to populate a separate Bloom filter, but the false positives mean that isn't particularly useful.

Both of these issues could be overcome by recreating Bloom filters from scratch after merging trees.  However, that may make the merge phase more computationally expensive, and it will use more RAM than a simple merge.

> [keith] Building a new bloom filter for a merged tree by merging the existing bloom filters seems only marginally faster than building a new bloom filter (assuming fast hash functions), and it's a background task anyway.   I wouldn't wed myself to the requirement that all bloom filters be the same size unless there's no disadvantage.   You note it's more computationally expensive, but it's LESS I/O expensive, we don't have to read the previous bloom filter from disk.

> > [michael] Reading the Bloom filters should be tiny compared with reading the files: the advantage of merging them is that it can be done with a parallel cursor walk just like merging the data files.
> >
That said, we're walking the data anyway and if the Bloom filters don't fit in RAM, we have other problems.  OK, I think I'm convinced that it's simplest to just recreate Bloom filters from scratch during the merge.


### Merging

Ignoring Bloom filters, merging files involves:

1. a parallel cursor scan through each file being merged and a bulk load into the new file;
2. if all cursors reference different keys, choose the cursor with the smallest key, if the value is non-empty, insert it into the new tree and move the cursor to the next record;
3. if multiple cursors reference the same key, the newest value is inserted (if non-empty) and all of the the equal cursors are moved to the next value.

WiredTiger does all of these steps efficiently, working one page at a time.  Since the files are read-only, this could be done in a separate cache or even in a separate process.

Bloom filters are simple to merge if they are all logically the same sized bitmap: then the resulting Bloom filter is a logical OR of the component filters, and can also be constructed with a cursor scan and bulk load.

Bloom filters can be built lazily for an on-disk file: when complete, it can start being used and reads will get faster.

When on-disk operations are complete, the schema table will be updated to refer to the new files.  Sessions opening cursors on LSM trees need to periodically check the schema table, and if it has changed, open the new files and close the obsolete ones.  Once the reference count on obsolete files goes to zero, they can be closed and dropped.

Background processes: while merging can potentially be done in a background process, dropping old files can only be done safely in the main server process, because it is the only place where open references to files can be tracked.

TODO: describe the merging policy (when a set of files are selected for merging).  The balancing act is between the cost of the merges, extra disk space requirements and the cost of reading through many files.

## Analysis

Assume a storage subsystem with the following characteristics, chosen to make calculations simple rather than for real-world accuracy.  It can sustain 100MB / second for sequential reads or writes, but seeks take 1ms, so only 1000 IOPS.  This is in between a fast HDD RAID and a slow SSD.

Recall the Basho benchmark, inserting 100 million records with integer keys (in random order), and 100 byte values.  Focus on the last insert.

* Read or insert in a single large tree:
 * assume internal nodes are in memory, access time 0.1ms (should be much lower)
 * chance of a leaf fault is ~90%
 * expected response time is 10% of 0.1ms + 90% of 1ms = 0.91ms

* Blind insert/update/delete in an LSM tree:
 * chance of a leaf fault: 0%
 * expected response time: 0.1ms (9x faster).

* Search in an LSM tree without Bloom filters (including checked updates):
 * 500MB in memory
 * 500MB, 1GB and 8GB trees on disk, assuming a merging strategy where on-disk files are merged when the expected size is greater than double the largest tree to be merged.
 * expected read time: 5% of 0.1ms + 95% of 1ms + 90% of 1ms + 80% of 1ms = 2.7ms

* Search in an LSM tree with Bloom filters:
 * 500MB in memory, plus assume Bloom filters fit in memory (should be under 100MB for this data set to get < 5% false positives)
 * 500MB, 1GB and 8GB trees on disk, assuming the same merging strategy.
 * expected read time of non-existent record: 5% of 0.1ms + 95% of 0.1ms + 5% of (95% of 1ms + ...) = ~0.1ms
 * expected read time of existing record: 5% of 0.1ms + 95% of 0.1ms + 90% of 0.1ms + 80% of 0.1ms + 1ms = ~1.3ms

## Implementation Notes

The implementation will primarily consist of two parts:

1. A cursor implementation for reading and writing an LSM tree; and
2. An implementation of WT_SESSION::sync that merges stable trees to reduce the time required to read from trees.

Each component of an LSM tree will be an ordinary btree file.  No changes will be required to the btree layer: files do not know they are part of an LSM tree.

Bloom filters will be implemented with a column store bitmap (with single bit values).  The bitmap will be created by scanning a stable file, computing the bitmap in memory, then bulk-loading the bits into the file.  Since the files are read-only, there is no complexity about scaling the bitmaps: we know the number of records in advance.

TODO: describe the schema table entries for LSM trees and the notification / locking mechanism for background operations.

## Project Planning

* Schema file changes to manage multiple components: 2 days
* Cursor implementation: 2 weeks
* Synchronization / notification of schema changes: 1 week
* Merge implementation: 1 week

## References

[lsm paper]: http://www.cs.umb.edu/~poneil/lsmtree.pdf
[lsm paper][]

[basho bench]: http://basho.com/blog/technical/2011/07/01/Leveling-the-Field/ "Basho Benchmark of LevelDB"
[basho bench][]

[scalable bloom]: http://gsd.di.uminho.pt/members/cbm/ps/dbloom.pdf
[scalable bloom][]

[bloom lesshash]: http://www.eecs.harvard.edu/~michaelm/CS223/lesshash.pdf "how to combine two hash functions to build a Bloom filter with arbitrary numbers of bits per key"
[bloom lesshash][]