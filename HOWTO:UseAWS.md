If you want a machine for testing or development and don’t have a
physical one available, WiredTiger has an AWS account that provides
access to virtual servers and storage.

How to Login
------------

The account is called
“[aws-test@wiredtiger.com](mailto:aws-test@wiredtiger.com)”, contact
Alex for the credentials (if you have access to Bengal the ssh keys and
console password can be found at `bengal:~alexg/aws/`). There is a set
of ssh keys that should be used to login.

Navigate to the [AWS Console](https://console.aws.amazon.com/) and
login.

Navigate to the EC2 management tab - this is where you can see running
instances and launch new instances.

It’s worth noting here that there are different availability zones in
AWS. The console allows you to see a single availability zone at a time.
The main reasons to choose different availability zones are: latency
with your connection, availability of particular machine types.

Choosing an instance type
-------------------------

There are many different types of machines available on AWS. Which one
you should choose depends on what you want to do. I recommend:

-   For benchmarks/performance tests. The High I/O instances are the
    best way to get good I/O performance. They have two attached SSD
    drives.
-   For general development/testing. The `m2.2xlarge` instances are
    good. They have local storage (which performs much better than EBS
    generally), and a good amount of processing power.

The full list of machine types is available
[here](http://aws.amazon.com/ec2/instance-types/)

I recommend choosing a machine with attached storage.

Launching a Machine
-------------------

Following is my recommendation, choose anything you prefer :)

From the AWS console EC2 tab:

-   Click the “Launch instance” button
-   Select continue to use the classic wizard
-   Select the standard 64-bit Amazon Linux AMI
-   Select the instance type you would like to launch (`m2.2xlarge`) and
    click continue
-   Leave the Advanced Instance configuration defaults
-   In Storage Device configuration, choose edit
-   Select the instance store tab and configure how you like
-   Assign a name to the machine if you would like - this can help
    finding it in the console
-   Choose the aws-wt ssh key
-   Use the default security group
-   Click launch and wait for the console to report the new machine in
    the “running” state

Connecting to a Launched Instance
---------------------------------

-   Click on an instance in the instances list and information about the instance will appear at the bottom of the screen, including its URL; the URL will be something like
    `ec2-XXX-XXX-XXX-XXX.compute-1.amazonaws.com`.
-   SSH to the instance. I use:
    `ssh -i ~/.ssh/aws-wt ec2-user@ec2-174-129-183-149.compute-1.amazonaws.com`. You'll need to adjust that depending on where you have the ssh keys installed and the URL of the machine you created. You may need to choose a different user (not `ec2-user@`)
    if the AMI you launched is not from Amazon.

-   You may find it convenient to edit your `~/.ssh/config` file to simplify the command line:

<!-- -->

    Host aws-test
        IdentityFile ~/.ssh/aws-wt
        User ec2-user
        HostName ec2-XXX-XXX-XXX-XXX.compute-1.amazonaws.com
        CheckHostIP no

Configuring a Machine for Development
-------------------------------------

The Amazon Linux AMI uses the Yum package manager. Steps to getting a
reasonable development environment:

### Basic development tools

    sudo yum -y update
    sudo yum -y install gcc46 gcc46-c++ ack aspell aspell-en.x86_64 bison bzip2-devel flex gdb git-all libtool-ltdl-devel make patch patchutils pcre-devel perl-devel python26 python26-devel python-setuptools
    sudo debuginfo-install glibc-2.12-1.80.42.amzn1.x86_64
    sudo easy_install unittest2

### Manual installs

There are a number of applications that WiredTiger developers need to
care about versions for (WiredTiger users don’t need to care so much)

    mkdir download && cd download
    wget http://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz
    wget http://ftp.gnu.org/gnu/automake/automake-1.12.2.tar.gz
    wget http://mirror.aarnet.edu.au/pub/gnu/libtool/libtool-2.4.2.tar.gz
    wget http://sourceforge.net/projects/swig/files/swig/swig-2.0.7/swig-2.0.7.tar.gz
    wget http://sourceforge.net/projects/doxygen/files/rel-1.8.2/doxygen-1.8.2.src.tar.gz
    wget http://download.oracle.com/berkeley-db/db-5.3.21.tar.gz
    tar zxvf autoconf-2.69.tar.gz && cd autoconf-2.69 && ./configure && make && sudo make install && cd ../
    tar zxvf automake-1.12.2.tar.gz && cd automake-1.12.2 && ./configure && make && sudo make install && cd ../
    tar zxvf libtool-2.4.2.tar.gz && cd libtool-2.4.2 && ./configure && make && sudo make install && cd ../
    tar zxvf swig-2.0.7.tar.gz && cd swig-2.0.7 && ./configure && make && sudo make install && cd ../
    tar zxvf doxygen-1.8.2.src.tar.gz && cd doxygen-1.8.2 && ./configure && make && sudo make install && cd ../
    tar zxvf db-5.3.21.tar.gz && cd db-5.3.21/build_unix && ../dist/configure && make && cd ../../

### Enable epel Yum repository

Needed to get Snappy and some other more ‘experimental’ packages.

    sudo sed -i 's/enabled=0/enabled=1/g' /etc/yum.repos.d/epel.repo
    sudo yum -y install snappy snappy-devel

### Setup hard disks

If using a High I/O instance, set it up with RAID 0. I followed the
instructions here:\
[http://www.rustyrazorblade.com/2012/07/setting-up-raid0-in-ubuntu-12-04-in-aws-high-io](http://www.rustyrazorblade.com/2012/07/setting-up-raid0-in-ubuntu-12-04-in-aws-high-io)/

Except for the mdadm command, I need to use:

    sudo mdadm --create /dev/md0 -l 0 -n 2 /dev/xvdf1 /dev/xvdg1

### WiredTiger build

    cd
    mkdir work && cd work
    git clone https://github.com/wiredtiger/wiredtiger.git
    cd wiredtiger
    git checkout develop
    sh build_posix/reconf
    cd build_posix
    # Link to the Berkeley DB build, so that test/format works.
    ln -s ~/download/db-5.3.21 db
    export warnings="-Wall -Wextra -Waddress -Waggregate-return -Wbad-function-cast -Wcast-align -Wdeclaration-after-statement -Wformat-security -Wformat-nonliteral -Wformat=2 -Winline -Wmissing-declarations -Wmissing-field-initializers -Wmissing-prototypes -Wnested-externs -Wpointer-arith -Wredundant-decls -Wshadow -Wunused -Wwrite-strings -Werror"
    env CPPFLAGS="-I/usr/local/include" LDFLAGS="-L/usr/local/lib" \
    CC="gcc" CFLAGS="$CFLAGS $warnings -fPIC -DWIREDTIGER_DEVEL -g" \
    ../configure -C --enable-silent-rules --enable-bzip2 --enable-snappy --enable-debug --enable-diagnostic --enable-python $CONF_EXTRA && make

Mapkeeper/YCSB dependencies
---------------------------

To run the Mapkeeper/YCSB benchmark
([https://github.com/wiredtiger/wiredtiger/wiki/YCSB-Mapkeeper-benchmark](https://github.com/wiredtiger/wiredtiger/wiki/YCSB-Mapkeeper-benchmark))
you need a number of other packages. The packages are discussed here:
([https://github.com/wiredtiger/mapkeeper/wiki/Getting-Started)](https://github.com/wiredtiger/mapkeeper/wiki/Getting-Started)),
the following instructions install newer versions.

    sudo yum -y install libevent
    cd ~/download
    wget http://superb-sea2.dl.sourceforge.net/project/boost/boost/1.52.0/boost_1_52_0.tar.gz
    tar xfvz boost_1_52_0.tar.gz
    cd boost_1_52_0
    ./bootstrap.sh --prefix=/usr/local
    sudo ./b2 install
    cd ~/download
    wget http://archive.apache.org/dist/thrift/0.9.0/thrift-0.9.0.tar.gz
    tar xfvz thrift-0.9.0.tar.gz
    cd thrift-0.9.0
    ./configure
    echo "WARNING: Check to ensure that C++ and TNonBlockingServer are being built"
    make && sudo make install
    cd ~/download
    wget http://www.apache.org/dyn/closer.cgi/maven/maven-3/3.0.4/source/apache-maven-3.0.4-src.tar.gz
    export M2_HOME=$HOME/apps/maven/apache-maven-3.0-SNAPSHOT
    echo 'export M2_HOME=$HOME/apps/maven/apache-maven-3.0-SNAPSHOT' >> ~/.bashrc
    ant

Build and install LevelDB. Two options:

    sudo yum -y install leveldb leveldb-devel

OR

    cd ~/download
    git clone https://code.google.com/p/leveldb/
    cd leveldb
    make && sudo make install

Install Percona MySQL:

    sudo echo "# Name: Percona RPM Repository
    # URL: http://www.percona.com/percona-lab.html
    [percona]
    name = CentOS $releasever - Percona
    baseurl=http://repo.percona.com/centos/$releasever/os/$basearch/
    enabled = 1
    gpgkey = file:///etc/pki/rpm-gpg/RPM-GPG-KEY-percona
    gpgcheck = 1" > /etc/yum.repos.d/Percona.repo
    sudo chmod 644 /etc/yum.repos.d/Percona.repo
    sudo yum -y install mysql mysql-devel cmake
    cd ~/download
    wget http://dev.mysql.com/get/Downloads/Connector-C/mysql-connector-c-6.0.2.tar.gz
    tar zxvf mysql-connector-c-6.0.2.tar.gz && cd mysql-connector-c-6.0.2
    cmake -G "Unix Makefiles" && make && sudo make install
    # Setup the MySQL server configuration file.
    sudo cp /usr/share/mysql/my-large.cnf /etc/my.cnf

Building on OpenSolaris, using [OmniOS](http://aws.amazon.com/ec2/instance-types/)
----------------------------------------------------------------------------------

Building on OmniOS requires some minor changes:

1. Search for OmniOS in "Community AMIs" (I'm currently using "OmniOS stable r151004"), and start an instance.
1. Use "root" instead of "ec2-user" as the login user name.
1. Install the packages:
```
pkg set-publisher -g http://pkg.omniti.com/omniti-ms/ ms.omniti.com
pkg install gcc46 gnu-tar linker object-file gnu-coreutils lint system/header
pkg install autoconf automake-111 libtool
```
1. Add `/opt/gcc-4.6.3/bin/` to PATH, in `~/.profile`.
1. Download the `develop` branch:
```
wget --no-check-certificate https://github.com/wiredtiger/wiredtiger/archive/develop.zip
unzip develop.zip
cd wiredtiger-develop
sh build_posix/reconf
./configure
make >& mklog
```