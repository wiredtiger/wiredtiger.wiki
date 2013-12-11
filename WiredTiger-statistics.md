# Introduction

WiredTiger can generate statistics that can be useful to monitor database health, and help provide information to be used when performance tuning your WiredTiger application.

The following content describes a subset of the statistics features available in WiredTiger. For more complete information see the [statistics](http://source.wiredtiger.com/1.6.6/statistics.html) page in the WiredTiger documentation.

# Enabling Statistics

By default statistics are disabled in WiredTiger - this is because tracking statistics has a performance overhead. WiredTiger has two modes for tracking statistics `fast` and `all`. Fast statistics are those that don't incur a significant performance overhead, `all` statistics is a super-set of `fast`. The affect on performance of enabling statistics varies depending on the database and access characteristics. To enable statistics you should include either:

`statistics=[fast,clear]` or `statistics=[all,clear]` in the configuration string to `wiredtiger_open`.

Alternatively you can set the `WIREDTIGER_CONFIG` environment variable to include the relevant configuration string. Note that the environment variable is checked at `wiredtiger_open` time - changing the environment variable after WiredTiger is already running will not alter the behavior of WiredTiger.

# Accessing Statistics

WiredTiger provides two methods for accessing statistics. Either via the WiredTiger `WT_CURSOR` API, using a `statistics:` uri, or using built in statistics logging functionality. Enabling statistics logging causes WiredTiger to generate files containing statistics information in the WiredTiger database directory. To enable statistics logging include:

`statistics_log=(wait=30)` in the configuration string to `wiredtiger_open`.

The wait option configures how often the statistics are written to the log file in seconds. Gathering and writing statistics has some overhead - so this period should not be too small. The default location for statistics log files is in the WiredTiger database folder, in files named `WiredTigerStat.XX` where XX corresponds to the current hour - a new file is created for each hour. Statistics log file names are configurable.

# Visualizing Statistics

WiredTiger provides several scripts that generate visual representations of statistics based on statistics log files.

## Data Driven Documents (D3) Graph

[D3](http://d3js.org/) is a standard for generating interactive graphs in a HTML page. There is a python program in the WiredTiger source tree at `tools/wtstats.py` that can be used to generate a D3 html page based on WiredTiger statistics log(s). In order to use the Python script you need to have Python installed, you also need to have a recent version of the Python `nvd3` library. To install `nvd3` follow steps like:

```
$ git clone https://github.com/areski/python-nvd3.git
$ cd python-nvd3/
$ sudo python setup.py install
```

It is not sufficient to run `pip install python-nvd3` - the version provided by the library is too old.

Then you can generate a graph that contains your statistics by running:

```
$ cd ~/work/wiredtiger
$ python ./tools/wtstats.py <path/to/db/directory/WiredTigerStat.*>
$ ls wtstats.html
wtstats.html
```

You can open the generated HTML document in your browser, and see the generated statistics. The keys in the graph are clickable - double clicking on one of the keys will show only that statistic. Single clicking will enable/disable a particular statistic.

## Gnuplot graphs

WiredTiger provides a python application that plots relevant statistics on individual graphs using gnuplot. To generate this type of graphs run a command like:

```
$ cd ~/work/wiredtiger
$ python tools/statlog.py <path/to/db/directory/WiredTigerStat.*>
$ ls reports
raw             report.010.png  report.020.png  report.030.png  report.040.png
report.001.png  report.011.png  report.021.png  report.031.png  report.041.png
report.002.png  report.012.png  report.022.png  report.032.png  report.042.png
report.003.png  report.013.png  report.023.png  report.033.png  report.043.png
report.004.png  report.014.png  report.024.png  report.034.png  report.044.png
report.005.png  report.015.png  report.025.png  report.035.png  report.045.png
report.006.png  report.016.png  report.026.png  report.036.png  report.046.png
report.007.png  report.017.png  report.027.png  report.037.png  report.047.png
report.008.png  report.018.png  report.028.png  report.038.png
report.009.png  report.019.png  report.029.png  report.039.png
```

Each of the images contains a graph for the statistic over time.

# A complete example