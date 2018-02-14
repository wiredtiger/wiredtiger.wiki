## Prepare your workload

Modify your benchmark, so that it produces the desired behavior with as little running time as possible. The longer the benchmark runs the more data it will produce, and the more difficult it will be for you to go over all this data. 

In our running example with the evict-btree-stress-multi workload, we separate the database creation phase from the work phase. We first create the database with operating tracking disabled. Then we enable operation tracking and run the work phase. So operation tracking logs are generated during the work phase. We also reduce the work phase to 30 seconds, to make sure that the volume of information is manageable.

## Enable operation tracking
To enable operation tracking, you need to add the following option to your connection configuration string. 

    operation_tracking=(enabled=true,path=.)

For example, if you are running `wtperf`, you would add it to the `conn_config` string:

    ./wtperf –c conn_config=”operation_tracking=(enabled=true,path=.)”

The “path” argument determines where the log files, produced by operation tracking, will be stored. Now you can run your workload.

## Becoming familiar with the operation tracking log files.

After the run is complete, the path directory will have a bunch of files of the following format:

    optrack.00000<pid>.000000000<sid>

and the file

    optrack-map.00000<pid>

where `pid` is the process ID, `sid` is the session ID. 

The first kind of files is the actual log files. The second kind is the map file. Log files are generated in the binary format, because this is a lot more efficient than writing strings, and the map file is needed to decode them. 

## Processing the log files.

Now the binary log files need to be converted into the text format. To do that use the script `wt_optrack_decode.py` in the WiredTiger tree. We will refer to the path to your WiredTiger tree as WT. Suppose that the process ID that generated the operation tracking files is 25660. Then you’d run the decode script like so:

    % WT/tools/optrack/wt_optrack_decode.py -m optrack-map.0000025660 optrack.0000025660.00000000*

As the script runs you will see lots of output on the screen reporting the progress through the parsing process. One kind of output you might see is something like this:

    TSC_NSEC ratio parsed: 2.8000

This refers to the clock cycles to nanoseconds ratio encoded into the log files. In the example above, we had 2.8 ticks per nanosecond, suggesting that the workload was run on a 2.8 GHz processor. This ratio is used later to convert the timestamps, which are recorded in clock cycles for efficiency, to nanoseconds.

In the end, you should see lots of output files whose names look like the optrack log files, but with the suffixes `–internal.txt` and `–external.txt`. The “internal” files are the log files for WT internal sessions (such as eviction threads). The “external” files are for the sessions created by the client application.

Now that the files have been decoded, it’s time to visualize the data. This can be done using the script find-latency-spikes.py located in the `tools/optrack` directory of the WiredTiger tree. To process your text files from our example, you would run this script like so:

    % WT/tools/optrack/find-latency-spikes.py optrack.0000025660.00000000*.txt

As the script runs, you will probably see messages similar to this one:

    Processing file optrack.0000025660.0000000026-external.txt
    Your data may have errors. Check the file .optrack.0000025660.0000000026-external.txt.log for details.

This means that as the script was processing the log file, it found some inconsistencies, for example there was a function entry timestamp, but no corresponding function exit, or vice versa. Sometimes these errors are benign. For example, the log file will never have an exit timestamp from a session-closing function, because operation tracking is torn down as the session closes. In other cases, an error may indicate that there is a mistake in how the operation-tracking macros were inserted. For example, the programmer may have forgotten to insert a macro where there is an early return from a function. Examining the log file mentioned in the error message will give you more details on the error. 

The data processing script will not fail or exit if it encounters these error messages, it will proceed despite them, attempting to visualize the portion of the log that did not contain the errors. The function timestamps implicated in the errors will simply be dropped. 

At the very end of the processing, you will see messages like this:

    Normalizing data...
    Generating timeline charts... 99% complete  
    Generating outlier histograms... 100% complete  

This is how you know the processing has completed. The script takes a while to run, but it is parallelizable, so that is something that can be done in the future to speed it up.
