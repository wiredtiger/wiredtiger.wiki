Most of the product testing is done in python or with standalone programs.  However, there are _junit_ modules that test several java-specific parts of the product.  To run them, follow these steps.

1. Download ``hamcrest-core-1.3.jar`` and ``junit-4.11.jar``, obtained from following download links from http://junit.org/ .  The remainder of these instructions assumes these jar files are placed in ``$HOME/wt/lib/jar``, but they can be anywhere by changing pathnames appropriately.

1. You'll need to set and export CLASSPATH before configuring and building wiredtiger, for example:
```
$ cd build_posix/
$ export CLASSPATH="$HOME/wt/lib/jar/hamcrest-core-1.3.jar:$HOME/wt/lib/jar/junit-4.11.jar:."
$ ../configure --enable-java --enable-debug ...
$ make all
$ make -C lang/java AllJunitTests
```
1. Create the test script and run it via:
```
$ build_posix/
$ make -C lang/java AllJunitTests
$ cd ./lang/java
$ ./AllJunitTests)
```
When it works you can expect this output:
```
JUnit version 4.11
.....................
Time: 0.121

OK (21 tests)
```