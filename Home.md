* [Threads configuration](https://github.com/xmrig/xmrig/wiki/Threads)
* [Build instructions](https://github.com/xmrig/xmrig/wiki/Build)

### CentOS 6 Build
For GCC 5.3.1:

    sudo yum install centos-release-scl cmake3
    sudo yum install devtoolset-4-gcc devtoolset-4-gcc-c++
    sudo source /opt/rh/devtoolset-4/enable  or (scl enable devtoolset-4 bash)
    cmake3 . -DCMAKE_BUILD_TYPE=Release
    make

For GCC 6.x:

    sudo yum install centos-release-scl cmake3
    sudo yum install devtoolset-6-gcc devtoolset-6-gcc-c++
    sudo source /opt/rh/devtoolset-6/enable  or (scl enable devtoolset-6 bash)
    cmake3 . -DCMAKE_BUILD_TYPE=Release
    make 

Note:大陸的Yum源通常沒有cmake3，你需要自己便宜安裝。
