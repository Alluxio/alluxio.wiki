This guide describes how to get Tachyon running locally first, and how to run Spark on Tachyon with HDFS as permanent storage.

## Run Tachyon Standalone

The prerequisite for this part is that you have [Java](http://www.java.com/en/).

Download the binary distribution of Tachyon 0.1:

    $ wget https://...
    $ tar xvfz tachyon-0.1-bin.tgz

Suppose you untar the file into `tachyon-0.1/` folder. Now, you can start Tachyon:

    $ ./tachyon-0.1/bin/tachyon-start-local.sh

Note: since Tachyon needs to setup RAMfs, tachyon-start-local.sh will require users to input their root password.

To verify that Tachyon is running, you can visit http://localhost:9998, or see the log in the folder tachyon-0.1/logs. You can also run a simple program:

    $ ./tachyon-0.1/bin/runTest.sh BasicDataset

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

## Run Spark on Tachyon with HDFS

The prerequisite for this part is that you have [Java](http://www.java.com/en/), [Spark](http://spark-project.org/docs/latest/) (0.6 or later), and [Hadoop HDFS](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/) (version 1.0.4. You can use other Hadoop version by change pom.xml in Tachyon and recompile it.)

    $ cd tachyon-0.1/conf
    $ cp tachyon-env.sh.template tachyon-env.sh

Edit `tachyon-env.sh` file. Setup `TACHYON_HDFS_ADDRESS=hdfs://HDFS_HOSTNAME:HDFS_IP`. 

Edit Spark `conf/spark-env.sh`, add:

    export SPARK_CLASSPATH=tachyon-0.1/target/tachyon-1.0-SNAPSHOT-jar-with-dependencies.jar
    SPARK_JAVA_OPTS+=" -Dtachyon.hdfs.address=$TACHYON_HDFS_ADDRESS -Dspark.default.parallelism=1 "
    export SPARK_JAVA_OPTS

Add the following into into `Spark/conf/hdfs-site.xml`

    <property>
      <name>fs.tachyon.impl</name>
      <value>tachyon.hadoop.TachyonFileSystem</value>
    </property>

Put a file X into HDFS. Run Spark Shell:

    $ ./spark-shell
    $ val s = sc.textFile("tachyon://localhost:9999/X")
    $ s.count()

Take a look at `localhost:9998`, there should be a dataset info there.