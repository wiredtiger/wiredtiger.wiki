WT_RWLOCKS are used to lock certain data structures, notably WT_DHANDLEs.

The locks use an algorithm described in "http://locklessinc.com/articles/locks/". That linked article describes several different algorithms, WT uses the last one (which overall performs the best for what we care about).  It is prefixed with a comment that starts "Sticking to semi-portable C code, we can still do a little better."

Here's the data structure in WT_RWLOCK (annotated with some extra comments):

	struct {
		uint16_t writers;    /* now serving */
		uint16_t readers;
		uint16_t users;      /* next number available */
		uint16_t pad;
	} s;

To explain the algorithm for exclusive (write) locks, think of a 'take a number' ticket at a deli counter.  Looking at the data structure, 'users' shows the next number available, and 'writers' is the "now serving" number. To lock, you 'take a number' and then wait for it.  More precisely, you atomically get the last value of 'users' and increment it.  Then you wait for 'writers' to equal the number you have.  In order to unlock, you increment writers.

Now, let's consider shared (read) locks.  Readers also atomically get the 'next number' available (and increment).  Instead of waiting for 'writers' (now serving) to be that number, they wait for 'readers' (kind of a shadow "now serving") to equal it.  When they've gotten that, and before wt_readlock() returns, readers is bumped.

This has the effect of queueing everyone in the order they arrive.  With this sequence:

    reader_lock  (thread 0)   # gets in immediately  (takes #0)
                              # (thread 0 has lock)         (W/R/U) = (0/1/1) 
    reader_lock  (thread 1)   # gets in immediately  (takes #1 - that equals R)
                              # (thread 0,1 have lock)      (W/R/U) = (0/2/2) 
    writer_lock  (thread 2)   # waits                (takes #2 - not matches W)
                              # (thread 0,1 have lock)      (W/R/U) = (0/2/3) 
    reader_lock  (thread 3)   # waits (!)            (takes #3 - not matches R)
                              # (thread 0,1 have lock)      (W/R/U) = (0/2/4) 
    reader_unlock (thread 0)  # release by incrementing W
                              # (thread 1 has lock)         (W/R/U) = (1/2/4) 
    reader_unlock (thread 1)  # release by incrementing W
                              # (thread 2 now gets lock)    (W/R/U) = (2/2/4)
    writer_unlock (thread 2)  # release by incrementing W,R
                              # (thread 3 now gets lock, incrs R) (W/R/U) = (3/4/4)
    writer_unlock (thread 3)  # release by incrementing W
                              # (thread 3 now gets lock)    (W/R/U) = (4/4/4)

When thread 3 waits at the fourth step above, you might imagine a different algorithm allows this thread in -- this algorithm does not do that.

Some thing to note about the relationship between the variables:

    users - readers == how many people are waiting

    readers - writers == how many readers currently have the lock

If writers, readers, users never overflowed, we could always assert the following:

    writers <= readers
 
and:

    readers <= users

However, writers, readers, users are all 16 bit, so they roll over every 64K, so those relationships are not always true.  The important thing is that all of these fields are always advancing (by one) and writers never 'surpasses' readers, and readers never 'surpasses' users.