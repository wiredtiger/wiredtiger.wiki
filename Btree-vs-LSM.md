# Introduction

The benchmarks on this page aim to demonstrate the strengths and weaknesses of [Log Structured Merge](http://en.wikipedia.org/wiki/Log-structured_merge-tree) trees and [Btree](http://en.wikipedia.org/wiki/B%2B_tree) table types. WiredTiger supports both LSM and Btree based tables.

# Benchmark Overview

The benchmark creates a database by sequentially inserting 100 million key/value pairs with 100 byte value size. Generating around 10GB of data.

The benchmark runs a single thread doing inserts, and a set of threads that will concurrently run point queries. The following graphs run each workload phase for 10 minutes.

The variables between runs are:
* Whether or not the number of updates per second limited
* The number of threads doing queries

# Results

![Pretty pictures](https://github.com/wiredtiger/wiredtiger/wiki/attachments/LSM_btree_Throughput.png)

# Analysis

# Details