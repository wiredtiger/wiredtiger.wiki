Introduction
------------

The goal of this benchmark is to compare WiredTiger and LevelDB for the original LevelDB benchmark.

Configurations
--------------

The LevelDB code, including the WT benchmark found in doc/bench, can be cloned from github:

[https://github.com/wiredtiger/leveldb](https://github.com/wiredtiger/leveldb)

### Hardware

-   Amazon Web Services (AWS) High I/O instance:
-   60.5 GiB of memory
-   35 EC2 Compute Units (16 virtual cores\*)
-   2 SSD-based volumes each with 1024 GB of instance storage
-   64-bit platform
-   I/O Performance: Very High (10 Gigabit Ethernet)
-   API name: `hi1.4xlarge`

### Operating System

-   Amazon Linux AMI x86\_64 EBS (3.2.30-49.59.amzn1.x86\_64)

### File System

-   XFS

### Benchmark Characteristics

-   Keys are 16 bytes each.
-   Values are 100 bytes each (50 bytes after compression).
-   Number of entries is 1000000.
-   One operation, fill100K, uses values of 100Kb and 1000 entries.

### WiredTiger

-   Compression: Snappy compression
-   LSM and Btree configuration (internal to db_bench_wiredtiger.cc):
    `"internal_page_max=16kb,leaf_page_max=16kb,lsm_chunk_size=20MB,block_compressor=snappy"`
-   Database configuration:
    `"key_format=S,value_format=S"`
-   Arguments to db_bench_wiredtiger:
    `"--cache_size=134217728 [--use_lsm=0]"`
-   WiredTiger release 1.4.2

### LevelDB

-   Release 1.5
-   Compression: Snappy compression
-   Arguments to db_bench: `"--cache_size=134217728"`

Results
-------

The raw data and scripts used to process it are
[hereXX](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/mapkeeper_ycsb.tgz).

Currently the results for WiredTiger for the 'fillsync' operation are not meaningful because WiredTiger does not have fine-grained transactions implemented.

### Sequential Insert Performance

WiredTiger's LSM configuration performs 7% better than LevelDB for sequential insert.  WiredTiger's Btree configuration has more than 7 times the LevelDB performance for the insert of 1000 keys with 100Kb values and the LSM configuration is almost 3 times LevelDB.

[![](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/mapkeeper_ycsb_insert_throughput.png)](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/mapkeeper_ycsb_insert_throughput.pdf)


### Read Sequential Forward and Reverse

WiredTiger performs better than LevelDB in the forward sequential benchmark, and significantly better than LevelDB in the reverse.  Both Btree and LSM configurations get more than double the operations/second of LevelDB for reading reverse.  The throughput numbers for WiredTiger are essentially the same in either direction.  LevelDB suffers a significant performance hit of 54% in its reverse direction.

[![](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/mapkeeper_ycsb_update_latency99.png)](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/mapkeeper_ycsb_update_latency99.pdf)

Comments?
---------

Send me email at <wiredtiger-users@googlegroups.com> or post your comments in the [wiredtiger-users group](http://groups.google.com/group/wiredtiger-users) if you have any questions/suggestions.