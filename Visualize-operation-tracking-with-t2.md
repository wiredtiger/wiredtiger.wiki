This [operation tracking tutorial](WiredTiger-operation-tracking) provides a general overview of operation tracking and describes ways to visualize the data in fine detail. Here we explain how to convert the operation tracking logs to a format that can be visualized using t2.

## Enable operation tracking.

To enable operation tracking, you need to add the following option to your connection configuration string. 

    operation_tracking=(enabled=true,path=.)

For example, if you are running `wtperf`, you would add it to the `conn_config` string:

    ./wtperf –c conn_config=”operation_tracking=(enabled=true,path=.)”

The “path” argument determines where the log files, produced by operation tracking, will be stored. Now you can run your workload. 

## Run your workload.

Now run your workload. You should see a bunch of files with names that look like:

    optrack.00000<pid>.000000000<sid>

and the file

    optrack-map.00000<pid>

where `pid` is the process ID, `sid` is the session ID. 

These are binary log files. 

## Convert the binary files to text.

Use the script `wt_optrack_decode.py` in the WiredTiger tree. We will refer to the path to your WiredTiger tree as WT. Suppose that the process ID that generated the operation tracking files is 25660. Then you’d run the decode script like so:

    % WT/tools/optrack/wt_optrack_decode.py -m optrack-map.0000025660 optrack.0000025660.00000000*

The output will be eponymous files with the .txt extension.

## Convert text files to the CSV format for t2.

Next, convert the text files to the CSV format that's understood by t2:

    % WT/tools/optrack/optrack_to_t2.py optrack.0000025660.00000000*.txt

The output will be the CSV files that can be viewed in t2.

For example, here is the t2 visualization of the operation log for a ticket where we debugged slow read performance on a large LSM tree. 

![Perf output visualized with t2](https://github.com/wiredtiger/wiredtiger/wiki/images/optrack-t2-slow-lsm-worker-thread.png)

We can see that the worker thread spends most of its time waiting in the eviction worker. At the same time, below we can see that an internal thread is constantly walking the tree. 


![Perf output visualized with t2](https://github.com/wiredtiger/wiredtiger/wiki/images/optrack-t2-slow-lsm-internal-thread.png)

From that and from other statistics we deduced that eviction is struggling to find pages that are eligible for eviction.
