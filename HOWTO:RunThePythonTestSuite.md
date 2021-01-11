Running the test suite requires python 3.0+.

**Note:**
Currently, wiredtiger must not only be built, but the ``make install`` step must be run in order for python to locate the most up to date version of _wiredtiger.so (the SWIG wrapper library).  After any local modifications to the wiredtiger sources, the tree must be built and installed.

After configuring, building and installing wiredtiger, these steps will run the entire test suite:
```
$ cd build_posix
$ env LD_LIBRARY_PATH=.libs python ../test/suite/run.py
```
This may take a half an hour on a laptop.  By default, 'verboseness' is set at 1, giving a single '.' of output per test.  To get more verbose output, add ``-v 2``, for example:
```
$ env LD_LIBRARY_PATH=.libs python ../test/suite/run.py -v 2
```
Other options are available, use ``--help``.

The test suite can also be run in parallel via the ``--parallel`` option (available after the WT 2.0 release).  For example:
```
$ cd build_posix
$ env LD_LIBRARY_PATH=.libs python ../test/suite/run.py -v 2 --parallel 4
```
The ``--parallel`` option (which can also be used as ``-j``) indicates the number of processes used.  Change the parallel argument as appropriate for your system.  The best number may be best determined experimentally.