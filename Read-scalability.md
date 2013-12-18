# Introduction

WiredTiger is designed to scale linearly on multi-threaded workloads. This test demonstrates that scaling.

# Results

Running a read only in cache workload with a varying number of threads for 240 seconds.

| Thread count | Operations/second | Per thread |
| --- | --- | --- |
| 1 | 507952 | 507952 |
| 2 | 1019348 | 509674 |
| 4 | 2025938 | 506484 |
| 8 | 3744842 | 468105 |
| 12 | 5665164 | 472097 |
| 16 | 7285158 | 455322 |
| 20 | 8489345 | 424467 |
| 24 | 9591922 | 399663 |
| 28 | 10493167 | 374755 |
| 32 | 11223554 | 350736 |

# Setup

## Benchmark configuration

The benchmark inserts 10 million items into a WiredTiger table, with 16 byte keys and 100 byte values creating about 1.4 GB of data.

The read phase of the benchmark uses a 10GB cache, has a variable number of threads doing `WT_CURSOR::search` operations for random values over the key range. The read phase is run for 240 seconds.

The benchmark is run using the `wtperf` application that is included with the WiredTiger package.

The wtperf configuration file is:
```
# wtperf options file: medium btree configuration
conn_config="cache_size=10G"
table_config="type=file"
icount=10000000
report_interval=5
run_time=240
populate_threads=1
threads=((count=28,reads=1))
```

## Machine information

Run on an AWS c3.8xlarge instance type, which has:
 * 60 GB RAM
 * 2 x 320 GB SSD drives configured with raid 0 and xfs
 * 4 physical Xeon E5-2680 CPUs - 32 vCPUs

# Results using LevelDB benchmark

# Code setup

Source code at:
https://github.com/wiredtiger/leveldb_wt/commit/97f6fff1d2b374d4d801a2c36546ce9d5fc6b4b2

With compression disabled for the WiredTiger version.

WiredTiger at:
https://github.com/wiredtiger/wiredtiger/commit/562892d2c5ed3c2e4679e1650411224324059f58

Berkeley DB at 6.0.21 release

## Load command

```
./db_bench_wiredtiger --use_lsm=0 --cache_size=10000000000 --benchmarks=fillseq --num=10000000 --value_size=100 --db=results --use_existing_db=0 --threads=1
```

## Read phase command

```
./db_bench_wiredtiger --use_lsm=0 --cache_size=10000000000 --benchmarks=readrandom --num=10000000 --reads=10000000 --value_size=100 --db=results --use_existing_db=1 --threads=8
```

With `threads` varying between 1 and 32.

# Results

This test executes 10 million reads in each of the threads. So the 32 thread version is doing 32 times as much work as the single threaded version.

| Thread count | WiredTiger us/op | LevelDB us/op |
| --- | --- |--- |
| 1 | 3.44 | 7.19 |
| 2 | 3.41 | 7.63 |
| 4 | 2.97 | 7.85 |
| 8 | 3.39 | 9.71 |
| 12 | 3.31 | 19.05 |
| 16 | 3.31 | 27.31 |
| 20 | 3.55 | 35.63 |
| 24 | 3.73 | 45.44 |
| 28 | 3.94 | 56.97 |
| 32 | 4.25 | 69.72 |

Here are those results in a chart:

[![Read scalability graph](attachments/read-scalability.png)](attachments/read-scalability.pdf)