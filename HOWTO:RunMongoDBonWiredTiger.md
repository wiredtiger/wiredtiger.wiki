This page describes how to run MongoDB with WiredTiger as the backend.  This is done using the experimental RocksDB support in MongoDB together with the LevelDB API in WiredTiger built in RocksDB compatibility mode.

Here are the steps to get the pieces built:

1. check out WiredTiger from https://github.com/wiredtiger/wiredtiger
1. switch to the `no-txn-reset-cursors` branch.
1. choose an installation directory for WiredTiger.  I use
 
 ```
 WT_INSTALL=$(pwd)/LOCAL_INSTALL
 ```
 but anywhere is fine.

1. if building WiredTiger from a GitHub source tree:

 ```
 sh build_posix/reconf
 ```

1. build WiredTiger:
 
 ```
 ./configure --with-builtins=snappy,zlib --prefix=$WT_INSTALL
 make install
 ```
 
 Note that this must currently be a shared build: a pure static build will not link cleanly against an unmodified MongoDB tree.
1. check out MongoDB from https://github.com/wiredtiger/mongo
1. build MongoDB with WiredTiger support, linking against WiredTiger:
 
 ```
 scons -j 20 --release --wiredtiger --cpppath=$WT_INSTALL/include --libpath=$WT_INSTALL/lib core
 ```
 
 You'll need `scons` from http://www.scons.org
1. create a data directory for MongoDB:
 
 ```
 DBDIR=$(pwd)/data/db
 rm -rf $DBDIR ; mkdir -p $DBDIR
 ```
1. start MongoDB:
 
 ```
 LD_LIBRARY_PATH=$WT_INSTALL/lib ./mongod --dbpath=$DBDIR --storageEngine wiredtiger
 ```

## Running the MongoDB test suite

You first have to `scons all` in the MongoDB tree -- `core` is not sufficient.

You will also need the Python interface to MongoDB, `pymongo`, which can be installed with `yum install pymongo` on Fedora or `easy_install pymongo` on EC2 instances.

Run the test suite:

```
LD_LIBRARY_PATH=$WT_INSTALL/lib ./buildscripts/smoke.py --smoke-db-prefix=`pwd` --storageEngine=wiredtiger --continue-on-failure jsCore
```

As of 8/8/14, this results in:

```
2014-08-08T16:58:44.546+1000 I          [conn109] Invariant failure false src/mongo/db/storage/rocks/rocks_record_store.cpp 136
...
56 tests succeeded
691 tests didn't get run
The following tests failed (with exit code):
/home/mjc/wt/src/mongo/jstests/core/bench_test3.js	253
/home/mjc/wt/src/mongo/jstests/core/batch_write_command_delete.js	253
/home/mjc/wt/src/mongo/jstests/core/apitest_dbcollection.js	253
/home/mjc/wt/src/mongo/jstests/core/capped_convertToCapped1.js	-1
/home/mjc/wt/src/mongo/jstests/core/batch_write_command_update.js	253
/home/mjc/wt/src/mongo/jstests/core/bulk_api_ordered.js	253
/home/mjc/wt/src/mongo/jstests/core/batch_write_command_insert.js	253
/home/mjc/wt/src/mongo/jstests/core/auth_copydb.js	253
/home/mjc/wt/src/mongo/jstests/core/bulk_api_unordered.js	253
/home/mjc/wt/src/mongo/jstests/core/capped8.js	253
/home/mjc/wt/src/mongo/jstests/core/capped6.js	253
/home/mjc/wt/src/mongo/jstests/core/capped.js	253
/home/mjc/wt/src/mongo/jstests/core/bulk_legacy_enforce_gle.js	253
/home/mjc/wt/src/mongo/jstests/core/auth1.js	253
```

## Incremental builds

I found MongoDB's scons build sufficiently slow that it interfered with my productivity, so I replicated the important parts with Makefiles.  This one goes in the top-level directory:

```
WTDIR=${WT_INSTALL}/LOCAL_INSTALL

CMD=scons --wiredtiger -j 20 --cpppath=${WTDIR}/include --libpath=${WTDIR}/lib

all:
	${CMD} core

release:
	${CMD} --release core

clean:
	${CMD} -c
```

This one goes in `src/mongo/db/storage/wiredtiger/Makefile`:

```
TOP=../../../../..
OBJDIR=${TOP}/build/linux2/normal/mongo/db/storage/wiredtiger

SOURCES=wiredtiger_collection_catalog_entry.cpp wiredtiger_database_catalog_entry.cpp wiredtiger_engine.cpp wiredtiger_index.cpp wiredtiger_init.cpp wiredtiger_record_store.cpp wiredtiger_recovery_unit.cpp
OBJS=${SOURCES:%.cpp=${OBJDIR}/%.o}

fast: ${OBJS}

all clean:
	${MAKE} -C ${TOP} $@ 2>&1 | sed 's,src/mongo/db/storage/wiredtiger/,,g'

${OBJDIR}/%.o : %.cpp
	g++ -o $@ -c -Wnon-virtual-dtor -Woverloaded-virtual -std=c++11 -fPIC -fno-strict-aliasing -ggdb -pthread -Wall -Wsign-compare -Wno-unknown-pragmas -Winvalid-pch -pipe -Werror -O3 -Wno-unused-local-typedefs -Wno-unused-function -Wno-deprecated-declarations -Wno-unused-but-set-variable -fno-builtin-memcmp -DBOOST_ALL_NO_LIB -D_SCONS -DMONGO_EXPOSE_MACROS -DSUPPORT_UTF8 -DMONGO_OPTIMIZED_BUILD -D_FILE_OFFSET_BITS=64 -DMONGO_HAVE___THREAD -DMONGO_HAVE_CXX11_ATOMICS -DMONGO_HAVE_HEADER_UNISTD_H -DMONGO_HAVE_POSIX_MONOTONIC_CLOCK -DMONGO_HAVE_EXECINFO_BACKTRACE -I${WT_INSTALL}/include -I${TOP}/src/third_party/boost -I${TOP}/src/third_party/s2 -I${TOP}/src/third_party/pcre-8.30 -I${TOP}/build/linux2/normal -I${TOP}/src $<
```

Then you can run plain `make` from the `wiredtiger` directory to just do an incremental build, or run `make all` to build everything, and error messages should make sense to your editor.