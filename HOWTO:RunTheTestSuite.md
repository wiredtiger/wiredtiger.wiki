## Basic testing (non-parallel)

Running the test suite requires python 2.6 or better.  After configuring and building the wiredtiger tree, these steps will run the entire test suite:
```
$ cd build_posix
$ python ../test/suite/run.py
```
This may take a half an hour on a laptop.  By default, 'verboseness' is set at 1, giving a single '.' of output per test.  To get more verbose output, add ``-v 2``, for example:
```
$ python ../test/suite/run.py -v 2
```
Other options are available, use ``--help``.

## Parallel testing

### Motivation

These installation steps are needed to the test suite using the
``--parallel`` option.  With this, you can run the test suite with:
```
$ cd build_posix
$ python ../test/suite/run.py -v 2 --parallel 4
```
to have 4 processes running tests.  Parallel testing will be available after the WT 2.0 release.

### Easy_install 

You will need to have easy_install for the remaining setup steps.  If you have multiple versions of python on your system, you will need to use the easy_install that is matched to the python you intend to use.

If you don't have a current version of easy_install, download setuptools from: 

    https://pypi.python.org/pypi/setuptools (see bottom of page)

and follow instructions in README.txt .  Take note where easy_install is placed, it may not be a well-known /bin directory (on OSX, for a python installed in /opt/local/bin/python2, it installs easy_install as: /opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/easy_install .

### Installation steps:

To run the test suite using the --parallel option, you will need to have several python packages installed, list below.  We've indicated the versions we've tested:

- extras-0.0.3 , available from <https://pypi.python.org/pypi/extras/>  
- testtools-0.9.34 , available from <https://pypi.python.org/pypi/testtools>  
- python-subunit-0.0.16 , available from <https://pypi.python.org/pypi/python-subunit>  
- concurrencytest-0.1.2 , available from <https://pypi.python.org/pypi/concurrencytest>  

Once downloaded and unzipped (or untar-ed), run easy_install using the directory name of each downloaded directory.

    easy_install .../extras-0.0.3
    easy_install .../testtools-0.9.34
    easy_install .../python-subunit-0.0.16
    easy_install .../concurrencytest-0.1.2

Depending on how your easy_install is set up, you may have to run the above easy_install commands as 'root'.

### Trying it out
```
$ cd build_posix
$ python ../test/suite/run.py -v 2 --parallel 4
```
Change the parallel argument as appropriate for your system.  The best number may be best determined experimentally.