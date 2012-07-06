This is a list of specific tests that we'll need, in no particular order. For our general plan of action see TestPlan.

* smoke-test the cursor.random method.

* add tests for bulk cursors

* add tests for duplicating cursors

* test that run-time configuration options can be configured at run-time, and that other can't (use the stats API to check the operation result)

* test that options can be turned off (use the stats API to check the operation result)

* test that snapshots are correct:
  1. for each file type
  2. create 10 snapshots, each with some small numbers of records
  3. exhaustively delete one or more snapshots, then test that each remaining snapshot contains the correct data
  4. test the snapshot group operations: snap-from, snap-top, snap-all, ensuring we drop the right set of snapshots and the remaining snapshots contain the correct data
* test that snapshot delete fails if there is an open cursor on the snapshot
  1. if a cursor is open on the snapshot itself, a delete of the snapshot should fail
  2. if a cursor is open on a snapshot, an attempt to take a snapshot of the same name should fail
* test file truncation
  1. grow a file from empty, delete all the items, take a snapshot and confirm the file size is minimal.
* test empty files
  1. create a file and then close it, make sure we can do standard operations on empty files (for example, dump, load, cursor-forward, cursor-backward, verify and salvage, anything else you can think of).
* cursor test
  1. create a table with N keys
  2. set the cursor on the first key, insert before the first key and confirm cursor iterates to the key
  3. set the cursor on the last key, insert after last key and confirm cursor iterates to the key
* test locking
  1. confirm that attempt to open a WT database from a different process will fail
  2. confirm that attempt to open a WT database from thread in same process will fail
* Test the 'exclusive' config flag for wiredtiger_open().
* WiredTiger.config file: you can now specify wiredtiger_open() configuration information in the WiredTiger.config file of the database home directory, needs testing.
* The existing test code only tests appending to column-stores, not "inserting" into the middle. (For example, create records 1 and 100, then fill in keys 2, 3 & 4. This is what the row-store tests do, I think, and it's worth doing in column-store as well. Specifically, the test/format tester does NOT test extending the file by writing a random record past the last current record, so we need to test setting the record in the application somewhere else.) I don't see any reason it won't work in the current test structure (the place where we sort the bit array would need to sort for column-stores as well, if "append" wasn't set, at least).
* wt salvage -F
  1. test salvage force flag
* Testing implicitly created records: when you create a record past the maximum current record in a fixed-length column-store file, any skipped records are implicitly created with a value of 0. Here is a list of possibly interesting tests:
  + Search should work for implicitly created records
  + Search-near should succeed for implicitly created records (that is, an exact match is certain unless you're past the end of the table)
  + Insert should fail for implicitly created records if the cursor isn't configured for "overwrite" (that is, the record is certain to exist unless you're past the end of the table)
  + Remove should succeed for implicitly created records (that is, the record is certain to exist unless you're past the end of the table)
  + Update should succeed for implicitly created records (that is, the record is certain to exist unless you're past the end of the table)

