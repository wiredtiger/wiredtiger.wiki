This page describes how to run MongoDB with WiredTiger as the backend.  This is done using the experimental RocksDB support in MongoDB together with the LevelDB API in WiredTiger built in RocksDB compatibility mode.

Here are the steps to get the pieces built:

1. check out WiredTiger from https://github.com/wiredtiger/wiredtiger
1. switch to the `leveldb-api` branch (until this code is merged into `develop` or a release).
1. choose an installation directory for WiredTiger.  I use
 
 ```
 WT_INSTALL=$(pwd)/LOCAL_INSTALL
 ```
 but anywhere is fine.

1. if building WiredTiger from a GitHub source tree:

 ```
 sh build_posix/reconf
 ```

1. build WiredTiger with RocksDB support:
 
 ```
 ./configure --enable-leveldb=rocksdb --with-builtins=snappy --prefix=$WT_INSTALL
 make install
 ```
 
 Note that this must currently be a shared build: a pure static build will not link cleanly against an unmodified MongoDB tree.
1. check out MongoDB from https://github.com/mongodb/mongo
1. build MongoDB with RocksDB support, linking against WiredTiger:
 
 ```
 scons -j 20 --release --rocksdb --cpppath=$WT_INSTALL/include/wiredtiger --libpath=$WT_INSTALL/lib/wiredtiger core
 ```
 
 You'll need `scons` from http://www.scons.org
1. create a data directory for MongoDB:
 
 ```
 DBDIR=$(pwd)/data/db
 rm -rf $DBDIR ; mkdir -p $DBDIR
 ```
1. start MongoDB:
 
 ```
 LD_LIBRARY_PATH=$WT_INSTALL/lib/wiredtiger ./mongod --dbpath=$DBDIR --storageEngine rocksExperiment
 ```