This guide describes how to compile Tachyon from the beginning.

The only prerequisite for this guide is that you have [Java](http://www.java.com/en/), [Apache Maven](http://maven.apache.org/) and [thrift 0.7](http://thrift.apache.org/) installed.

Clone the release-0.2 branch from Github, and compile:

    $ git clone git://github.com/amplab/tachyon.git
    $ cd tachyon
    $ git checkout v0.2.0
    $ mvn package

The Maven build system fetches its dependencies. If this is the first time you are building the project, it can take a while to download all the dependencies. Subsequent builds, however, will be much faster.

Once it is built, you can start the Tachyon:

    $ ./tachyon/bin/start-tachyon-local.sh

Note: since Tachyon needs to setup RAMfs, start-tachyon-local.sh will require users to input their root password.

To verify that Tachyon is running, you can visit http://localhost:9998, or see the log in the folder tachyon/logs. You can also run a simple program:

    $ ./tachyon/bin/runTest.sh Basic

You should be able to see following results:

    10 [main] INFO tachyon.client.TachyonClient - Trying to connect master @ localhost/127.0.0.1:9999
    32 [main] INFO tachyon.MasterClient - User registered at the master localhost/127.0.0.1:9999 got UserId 1
    33 [main] INFO tachyon.client.TachyonClient - Trying to get local worker host : localhost
    56 [main] INFO tachyon.client.TachyonClient - Trying to connect local worker @ localhost/127.0.1.1:10000
    123 [main] INFO tachyon.examples.BasicUserOperationTest - createDataset with datasetId 1 took 113 ms.
    146 [main] INFO tachyon.client.TachyonClient - Folder /mnt/ramdisk/tachyonworker/users/1 was created!
    149 [main] INFO tachyon.client.Partition - File /mnt/ramdisk/tachyonworker/users/1/1-3 is there!
    152 [main] INFO tachyon.examples.BasicUserOperationTest - Done write buf init: java.nio.HeapByteBuffer[pos=0 lim=80 cap=80]
    152 [main] INFO tachyon.examples.BasicUserOperationTest - 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 
    152 [main] INFO tachyon.examples.BasicUserOperationTest - Done write buf
    202 [main] INFO tachyon.examples.BasicUserOperationTest - Done write buf close partition
    206 [main] INFO tachyon.examples.BasicUserOperationTest - Trying to read data...
    225 [main] INFO tachyon.examples.BasicUserOperationTest - Read data: java.nio.DirectByteBufferR[pos=0 lim=80 cap=80]
    225 [main] INFO tachyon.examples.BasicUserOperationTest - 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 