## Motivation

Common benchmark workloads measure the sustained throughput under a load of random inserts, where either the key range is chosen so that inserts are very unlikely (e.g., 128-bit hashes), or where inserts are expected to overwrite existing values.  With the current version of WiredTiger and most conventional storage engines, this leads to a performance graph that looks something like this:

<center><img alt="performance graph" src="suite_1db_dio_gz4.png" width="66%" /></center>

That is, inserts are very fast while the data set remains in cache, but once the tree overflows the cache, performance drops significantly.  There are two factors involved:

1. once the data fills the cache, new inserts have some probability of going to a page that is not in cache, requiring a read; and
2. the cache is full, so pages have to be flushed from cache to free space before the read can be satisfied.

### Benchmark

The riak benchmark to evaluate LevelDB vs InnoDB did the following:

* insert 100 million items with integer keys (1, 2, ..., 100M)
* 100 byte values

In other words, a total of 10.4GB data (assuming 4 byte keys), where the key size is 400MB.

The goal should be over 20K inserts / second, and the 99th percentile latency under 0.25ms.  This should be sustained regardless of data volume, which implies no I/O in the ordinary insert path.  In contrast, random reads have ~20ms 99th percentile latency and a throughput around 100 reads / second.

## Constraints

* The total amount of disk space required should be bounded.  For example, the bound may be 2x the data volume.  On expensive storage such as SSDs, this bound translates directly into hardware cost.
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

In particular, the normal cursor interface will be fully implemented.

### Caveats

Empty values are not permitted from the application (they are used internally to mark deleted values).

If a bloom filter is required, the application will need to supply sizing configuration when the LSM tree is created.

## Design

As described in [lsm paper], we propose splitting the logical tree into several physical pieces so that the most-recently-updated portion of data is in a tree that fits entirely in memory.

<center><img alt="Figure from LSM paper" src="lsm-fig-components.png" width="66%" /></center>

Once the in-memory tree reaches a threshold size, a new in-memory tree will be created and the old tree synced to disk.  Once written to disk, trees are never modified, though they are merged in the background with other on-disk trees to minimize the cost of reads.

With this structure, "blind writes" can be performed entirely on the in-memory tree.  This corresponds to the `"overwrite"` configuration in the WiredTiger `open_cursor` method.

Operations that need to check for existence of records, including search as well as checked inserts and updates, use the following algorithm:

```
for i in 0..k:
    if key in c[i]:
        if c[i][key] == '': break
        return 0
return WT_NOTFOUND
```

## Analysis

Assume a storage subsystem with the following characteristics, chosen to make calculations simple rather than for real-world accuracy.  It can sustain 100MB / second for sequential reads or writes, but seeks take 1ms, so only 1000 IOPS.  This is in between a fast HDD RAID and a slow SSD.

## Usage examples

## References

[lsm paper]: http://www.cs.umb.edu/~poneil/lsmtree.pdf
[lsm paper][]

[basho bench]: http://basho.com/blog/technical/2011/07/01/Leveling-the-Field/ "Basho Benchmark of LevelDB"
[basho bench][]

[bloom lesshash]: http://www.eecs.harvard.edu/~michaelm/CS223/lesshash.pdf "how to combine two hash functions to build a Bloom filter with arbitrary numbers of bits per key"
[bloom lesshash]