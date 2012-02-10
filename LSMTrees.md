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

The goal should be 20K inserts / second, and the 99th percentile latency under 0.25ms.  This should be sustained regardless of data volume.  In contrast, random reads have ~20ms 99th percentile latency and a throughput around 100 reads / second.

## Constraints

## Interface

## Design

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