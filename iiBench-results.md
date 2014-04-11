# Introduction

This page contains results comparing WiredTiger to InnoDB using the [Indexed Insertion](http://www.tokutek.com/products/iibench/) benchmark developed by TokuTek.

The benchmark uses the WiredTiger storage engine plugin for MySQL. This allows the benchmark code used to compare WiredTiger and InnoDB to be identical.

# Benchmark overview

The Indexed Insertion Benchmark (iiBench) uses a single table with three secondary indexes defined. The benchmark uses five threads:
* One thread doing inserts into the primary table.
* Four threads executing queries: one thread for the primary table and one thread per secondary index.
* Each query retrieves 1000 entries (i.e is of the form ```SELECT X FROM TABLE_OR_INDEX WHERE X LIMIT 1000```).

# Results

WiredTiger maintained 4x the insert rate of InnoDB and 17x the query rate of InnoDB.

| Engine | Total Run Time (seconds) | Average Inserts Per Second | Average Queries Per Second |
|---|---|---|---|
| WiredTiger | 25,492 | 19,613 | 2,018 |
| InnoDB | 98,061 | 5,098 | 115 |

Following are graphs comparing the insert and query throughput for WiredTiger and InnoDB.

![Pretty Pictures](attachments/iiBench_insert.png)
![Pretty Pictures](attachments/iiBench_query.png)

The raw data that was used to produce the above graphs is included at the end of this page.

## Notes

### Cache Sizing

This benchmark is designed to test out-of-cache performance for both WiredTiger and InnoDB. The cache size used is 4GB (the default in the WiredTiger MySQL storage engine). The data size is much larger than the configured cache size. The graphs insert rate graph above shows a point at which the cache becomes full after approximately 50 million inserts for WiredTiger and 25 million inserts for InnoDB.
 
### WiredTiger Bloom Filter Size

WiredTiger is configured to use LSM tables for the secondary indexes. LSM tables have bloom filters configured to help with search performance. This benchmark uses the default bloom filter configuration for the WiredTiger MySQL storage engine plugin, which has 24 bits per entry. Bloom filters are helpful to query performance as long as they fit into cache. If the database is configured with 500 million items, we end up with 500 million * 24 (bits per entry) * 3 (number of indexes) bits (4GB) worth of bloom filter (assuming no overhead). Given the size of bloom filters generated, a 4GB cache is as small as is reasonable for a 500 million item test.

# Setup

## Hardware

* 4 x Intel(R) Xeon(R) CPU X5650  @ 2.67GHz (24 cores)
* 140 GB RAM
* 400GB Intel S3700 SSD

## Software

MySQL compiled from source. Version 5.6.14. Configured with release optimizations.

WiredTiger Develop branch at: 6153aac98e250c94daf5a50f0f7ad9acd263e976

Configured with `./configure --enable-zlib`

A prototype MySQL storage engine implementation for WiredTiger was used. If you are interested in reproducing these results, contact us at info@wiredtiger.com and we'll be happy to share the source code.

With one additional change:

```
--- a/ha_wiredtiger.cc
+++ b/ha_wiredtiger.cc
@@ -303,6 +303,7 @@ static int wiredtiger_init_func(void *p)
      * threaded, so we won't end up group committing.
     */
     "log=(enabled=true),transaction_sync=dsync,checkpoint=(wait=100)"
+    ",mmap=false"
     ",extensions=[libwiredtiger_snappy.so,libwiredtiger_zlib.so]";
   if (wiredtiger_connection_config != NULL) {
     conn_config.append(",");
```
## Configuration settings

WiredTiger uses:
 * Logging enabled
 * transaction_sync set to dsync
 * Checkpoints every 100 seconds
 * A btree for the primary index
 * LSM trees for each of the secondary indexes
 * 512 byte allocation_size
 * 50MB memory_page_max
 * zlib compression for the primary index
 * 32kb leaf_page_max for primary index
 * 8kb leaf_page_max for secondary indexes
 * 24 bloom bits and 12 bloom hashes for secondary indexes
 * LSM chunk size of 50MB for secondary indexes
 * 3 merge threads for LSM trees

InnoDB configuration settings are captured in the MySQL configuration file included below.

## Commands

In order to reproduce run:

```
$ echo "CREATE DATABASE iibench;" | ./bin/mysql --port=4242 -u root -S tmpdata/mysql.sock
$ python ./iibench.py --db_name=iibench --db_user=root --db_socket=/home/alexg/work/mysql/mysql-5.6.14/mysql-install/tmpdata/mysql.sock --engine=WIREDTIGER --setup
$ python ./iibench.py --db_name=iibench --db_user=root --db_socket=/home/alexg/work/mysql/mysql-5.6.14/mysql-install/tmpdata/mysql.sock --engine=WIREDTIGER --max_rows=500000000
```

Using a clean MySQL database. Varying `--engine=` between `WIREDTIGER` and `INNODB`.

For WiredTiger the server is started with the following configuration file:
```
[mysqld]
basedir = /home/wiredtiger/work/mysql/mysql-5.6.14/mysql-install
datadir = /ssd1/scratch/wiredtiger/mysql_data
#datadir = /home/wiredtiger/work/mysql/mysql-5.6.14/mysql-install/tmpdata
plugin_dir = /home/wiredtiger/work/mysql/mysql-5.6.14/mysql-install/lib/plugin
port = 4242
socket = mysql.sock
pid-file=/ssd1/scratch/wiredtiger/mysql_data/mysql.pid
```

For InnoDB the server is started with the following configuration file:
```
[mysqld]
basedir = /home/wiredtiger/work/mysql/mysql-5.6.14/mysql-install
datadir = /ssd1/scratch/wiredtiger/mysql_data
#datadir = /home/wiredtiger/work/mysql/mysql-5.6.14/mysql-install/tmpdata
plugin_dir = /home/wiredtiger/work/mysql/mysql-5.6.14/mysql-install/lib/plugin
port = 4242
socket = mysql.sock
pid-file=/ssd1/scratch/wiredtiger/mysql_data/mysql.pid

innodb_buffer_pool_size = 4GB
innodb_log_file_size=1900M
innodb_flush_log_at_trx_commit=1
innodb_doublewrite=1
innodb_thread_concurrency=0
innodb_max_dirty_pages_pct=80
innodb_file_per_table
innodb_file_format=barracuda
innodb_io_capacity=2000
innodb_checksum_algorithm=CRC32

innodb_flush_neighbors=1
innodb_flush_method=O_DIRECT
innodb_write_io_threads=32
```

# Raw results

Following are the raw results that correspond to the above graphs:

| rows | WiredTiger seconds | WiredTiger inserts per second | WiredTiger queries per second | InnoDB seconds | InnoDB inserts per second | InnoDB queries per second |
|---|---|---|---|---|---|---|
| 1000000 | 22.9 | 43725.8 | 9031.6 | 27.8 | 35975.5 | 575.0 |
| 2000000 | 24.3 | 41223.3 | 5293.9 | 29.5 | 33901.7 | 725.5 |
