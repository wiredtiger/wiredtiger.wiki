This is a list of specific tests that we'll need, in no particular order. For our general plan of action see TestPlan.
For now, we'll mark them as TODO until the test is written, then with the test file they are in.

* snapshot: test/format doesn't test that snapshots are correct.  Can we add a test to the test suite where we snapshot objects and check back after additional operations, to be sure the content of the snapshot is correct?
* snapshot: test the snapshot-drop group operations: snap-from, snap-to, snap-all, ensure we drop the right set of snapshots, including any default snapshots that appear, test that creating a named snapshot drops any existing default snapshots.
* test file truncation: if pages are deleted from a file, the file should shrink.
* tiny files: create a file and then close it, make sure we can do standard operations on empty files (for example, dump, cursor-forward, cursor-backward, verify and salvage).
* cursor test: preexisting N keys. Insert before first key and iterate. Insert after last key and iterate. TODO
* "home" argument to wiredtiger_open() (sets the database directory) Done: test_config02.py
* WIREDTIGER_HOME environment variable (sets the database directory if the "home_environment" configuration string is set for wiredtiger_open(), or if the "home_environment_priv" configuration string is set for wiredtiger_open() and the process has appropriate privileges. Done: test_config02.py and test_priv01.py
* There's now code to check if a process is currently managing the WiredTiger database, or if another thread in the same process is currently managing the WiredTiger database, needs testing. TODO
* Test the 'exclusive' config flag for wiredtiger_open(). TODO
* WiredTiger.config file: you can now specify wiredtiger_open() configuration information in the WiredTiger.config file of the database home directory, needs testing. TODO
* The existing test code only tests appending to column-stores, not "inserting" into the middle. (For example, create records 1 and 100, then fill in keys 2, 3 & 4. This is what the row-store tests do, I think, and it's worth doing in column-store as well. Specifically, the test/format tester does NOT test extending the file by writing a random record past the last current record, so we need to test setting the record in the application somewhere else.) I don't see any reason it won't work in the current test structure (the place where we sort the bit array would need to sort for column-stores as well, if "append" wasn't set, at least). TODO
* Except as indicated below, 'wt' utility tests should be complete. They are in test_util\*.py, with an exception that stats tests are in test_stat\*.py. Done
* wt salvage -F TODO
* wt printlog TODO: in future version
* Testing implicitly created records: when you create a record past the maximum current record in a fixed-length column-store file, any skipped records are implicitly created with a value of 0. Here is a list of possibly interesting tests:

    \+ Search should work for implicitly created records

    \+ Search-near should succeed for implicitly created records (that is, an exact match is certain unless you're past the end of the table)

    \+ Insert should fail for implicitly created records if the cursor isn't configured for "overwrite" (that is, the record is certain to exist unless you're past the end of the table)

    \+ Remove should succeed for implicitly created records (that is, the record is certain to exist unless you're past the end of the table)

    \+ Update should succeed for implicitly created records (that is, the record is certain to exist unless you're past the end of the table)

* Test 'verbose' config option for wiredtiger_open. In python there are no callbacks, so we need to capture the output some other way.
