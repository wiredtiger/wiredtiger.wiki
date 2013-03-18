# What is this page?

We are currently working on implementing a Storage Engine plugin for Drizzle (a MySQL fork) using WiredTiger. This page records some details and information about the status of the project.

# How to download, build, test and start using Drizzle with WiredTiger

The WiredTiger plugin is part of a drizzle fork, the code is available here:
`https://code.launchpad.net/~wiredtiger/drizzle/wiredtiger`

Steps required to get a working Drizzle WiredTiger storage engine are:
* Get a copy of WiredTiger and build it (contact WiredTiger support if you need help with this)
* Clone the WiredTiger Drizzle using `bzr branch lp:~wiredtiger/drizzle/wiredtiger`
* Configure and build the Drizzle tree: `http://docs.drizzle.org/installing/from_source.html`
* Ensure that wiredtiger was found and configured. The configure output should contain something like:
> checking wiredtiger.h usability... yes
> checking for wiredtiger.h... yes
* Build drizzle `make`
* Run the WiredTiger storage engine test suite:
`cd tests && ./test-run.pl --suite=wiredtiger`

Once you have a working build, you can choose to use WiredTiger to store tables using the standard SQL syntax:

`CREATE TABLE xx(xxxxxx) ENGINE=WIREDTIGER;`

# Goals of this work

* See whether it was feasible to use WiredTiger as a MySQL storage engine (achieved).
* Be able to generate some benchmark results that allow us to compare WiredTiger to InnoDB as a MySQL storage engine. Use those numbers to better characterize usage patterns where WiredTiger excels.

# Current status

## Things that have been implemented

* Create tables
* Drop tables
* Insert records into tables
* Create indexes
* Implement transactions
* Support NULL items in tables
* Query tables using indexes or not
* Support auto-increment keys

## Things that have not yet been implemented

* Store BLOBs, or some other data types e.g DATETIME
* Support statement level transactions (i.e sub or child transactions)
* Support indexes with NULL keys
* Implement a number of functions that help MySQL optimise queries
