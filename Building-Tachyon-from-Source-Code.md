This guide describes how to compile Tachyon from the beginning.

The only prerequisite for this guide is that you have [Java](http://www.java.com/en/), [Apache Maven](http://maven.apache.org/) and [thrift 0.7](http://thrift.apache.org/) installed.

Clone the release-0.2 branch from Github, and package:

    $ git clone git://github.com/amplab/tachyon.git
    $ cd tachyon
    $ git checkout v0.2.0
    $ mvn package

The Maven build system fetches its dependencies, compiles, runs system's unit tests, and package the system. If this is the first time you are building the project, it can take a while to download all the dependencies. Subsequent builds, however, will be much faster.

Once it is built, you can start the Tachyon:

    $ ./bin/start-local.sh

Note: since Tachyon needs to setup RAMfs, start-tachyon-local.sh will require users to input their root password for Linux based users (Mac users do not need it).

To verify that Tachyon is running, you can visit http://localhost:9999, or see the log in the folder tachyon/logs. You can also run a simple program:

    $ ./bin/run-tests.sh Basic WRITE_CACHE

You should be able to see the following results:

    2013-04-07 13:18:55,225 INFO   (TachyonClient.java:connect) - Trying to connect master @ localhost/127.0.0.1:9998
    2013-04-07 13:18:55,261 INFO   (MasterClient.java:getUserId) - User registered at the master localhost/127.0.0.1:9998 got UserId 1
    2013-04-07 13:18:55,262 INFO   (TachyonClient.java:connect) - Trying to get local worker host : haoyuan-ThinkPad-T420s
    2013-04-07 13:18:55,273 INFO   (TachyonClient.java:connect) - Connecting local worker @ haoyuan-ThinkPad-T420s/127.0.1.1:10000
    2013-04-07 13:18:55,314 INFO   (CommonUtils.java:printTimeTakenMs) - createFile with fileId 2 took 90 ms.
    2013-04-07 13:18:55,332 INFO   (TachyonClient.java:createAndGetUserTempFolder) - Folder /mnt/ramdisk/users/1 was created!
    2013-04-07 13:18:55,336 INFO   (TachyonFile.java:open) - File /mnt/ramdisk/users/1/2 was created!
    2013-04-07 13:18:55,337 INFO   (BasicUserOperationTest.java:writeFile) - Writing data...
    2013-04-07 13:18:55,337 INFO   (CommonUtils.java:printByteBuffer) - 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 
    2013-04-07 13:18:55,369 INFO   (BasicUserOperationTest.java:readFile) - Reading data...
    2013-04-07 13:18:55,385 INFO   (CommonUtils.java:printByteBuffer) - 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19

You can also stop the system by using:

    $ ./bin/stop.sh