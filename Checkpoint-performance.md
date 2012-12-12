# What is this page

We have noticed that throughput is adversely affected when a checkpoint is running. This page is here to first define the issue with the current code, and to track progress as we improve performance.

# Measurement setup

We are using the WiredTiger wtperf benchmark program to generate results. The program is included in WiredTiger release packages (and on Git). The source code is at bench/wtperf/wtperf.c

I'm using an AWS High I/O instance type to do measurements. Specifications as follows:
* 60.5 GiB of memory
* 35 EC2 Compute Units (16 virtual cores*)
* 2 SSD-based volumes each with 1024 GB of instance storage
* 64-bit platform
* I/O Performance: Very High (10 Gigabit Ethernet)
* Storage I/O Performance: Very High**
* API name: hi1.4xlarge

The two SSD drives are configured with RAID0 and XFS.

Benchmark configuration:
* Using a WiredTiger btree table database type (uri is "table:test").
* Starting with 50 million string key/value pairs. Keys are 10 bytes, values are 100 bytes.
* The load phase is not measured or reported in the results. Each run is started with the same initial database.
* 1 GB cache size
* leaf_page_max=4kb,internal_page_max=64kb,allocation_size=4kb
* wtperf command line common to all runs: "-M -R 1 -U 1 -l 60 -t 1 -v 1 -h /mnt/fast/alexg/WT_HOME -u table:test -e -r 900". An explanation:
  - M: Medium configuration (50 million, 1 GB cache)
  - R: Number of reader threads
  - U: Number of update threads
  - l: Interval at which to log statistics
  - t: Interval at which to log throughput
  - v: Verbosity level
  - e: Use existing database (don't run populate phase)
  - r: Runtime in seconds

# Initial measurements

[![](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/ckpt_perf/checkpoint_throughput.png)](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/ckpt_perf/checkpoint_throughput.pdf)

[![](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/ckpt_perf/checkpoint_throughput_dirty.png)](https://raw.github.com/wiki/wiredtiger/wiredtiger/attachments/ckpt_perf/checkpoint_throughput_dirty.pdf)