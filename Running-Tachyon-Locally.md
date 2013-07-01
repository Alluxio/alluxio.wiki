This guide describes:

* Run Tachyon Standalone
* Set HDFS under Tachyon
* Run Spark on Tachyon
* Run MapReduce on Tachyon

## Run Tachyon Standalone

The prerequisite for this part is that you have [Java](https://github.com/amplab/tachyon/wiki/Java-setup/).

Download the binary distribution of Tachyon 0.2.1:

    $ wget http://tachyon-project.org/downloads/tachyon-0.2.1-bin.tar.gz
    $ tar xvfz tachyon-0.2.1-bin.tar.gz

Then, you can format Tachyon FileSystem and start it:

    $ cd tachyon
    $ ./bin/format.sh
    $ ./bin/start-local.sh

Note: since Tachyon needs to setup RAMfs, start-local.sh requires users to input their root password for Linux based users (Mac users do not need it).
Mac users will need to create a folder /mnt/ramdisk and set its permissions.

    $ sudo mkdir mnt /mnt/ramdisk
    $ sudo chmod a+w /mnt/ramdisk

To verify that Tachyon is running, you can visit [http://localhost:19999](http://localhost:19999), or see the log in the folder `tachyon/logs`. You can also run a sample program:

    $ ./bin/run-tests.sh Basic WRITE_CACHE

Or another sample program:

    $ ./bin/run-all-tests.sh

For the first sample program, you should be able to see following results:

    2013-04-10 20:35:06,190 INFO   (TachyonClient.java:connect) - Trying to connect master @ localhost/127.0.0.1:19998
    2013-04-10 20:35:06,223 INFO   (MasterClient.java:getUserId) - User registered at the master localhost/127.0.0.1:19998 got UserId 1
    2013-04-10 20:35:06,224 INFO   (TachyonClient.java:connect) - Trying to get local worker host : haoyuan-ThinkPad-T420s
    2013-04-10 20:35:06,235 INFO   (TachyonClient.java:connect) - Connecting local worker @ haoyuan-ThinkPad-T420s/127.0.1.1:29998
    2013-04-10 20:35:06,291 INFO   (CommonUtils.java:printTimeTakenMs) - createFile with fileId 2 took 101 ms.
    2013-04-10 20:35:06,291 INFO   (BasicOperations.java:writeFile) - Writing data...
    2013-04-10 20:35:06,292 INFO   (CommonUtils.java:printByteBuffer) - 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 
    2013-04-10 20:35:06,307 INFO   (TachyonClient.java:createAndGetUserTempFolder) - Folder /mnt/ramdisk/users/1 was created!
    2013-04-10 20:35:06,309 INFO   (OutStream.java:<init>) - File /mnt/ramdisk/users/1/2 was created!
    2013-04-10 20:35:06,340 INFO   (BasicOperations.java:readFile) - Reading data...
    2013-04-10 20:35:06,360 INFO   (CommonUtils.java:printByteBuffer) - 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 

## Set HDFS under Tachyon

The additional prerequisite for this part is [Hadoop HDFS](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/) (version 1.0.4. You can use other Hadoop version by change pom.xml in Tachyon and recompile it.)

    $ cd tachyon/conf
    $ cp tachyon-env.sh.template tachyon-env.sh

Edit `tachyon-env.sh` file. Setup `TACHYON_HDFS_ADDRESS=hdfs://HDFS_HOSTNAME:HDFS_IP`. 

## Run Spark on Tachyon and HDFS

The additional prerequisite for this part is [Spark](http://spark-project.org/docs/latest/) (0.6 or later).

Edit Spark `spark/conf/spark-env.sh`, add:

    export SPARK_CLASSPATH+=/pathToTachyon/tachyon/target/tachyon-0.2.1-jar-with-dependencies.jar
    SPARK_JAVA_OPTS+=" -Dspark.default.parallelism=1 "
    export SPARK_JAVA_OPTS

Add the following into into `spark/conf/core-site.xml`

    <property>
      <name>fs.tachyon.impl</name>
      <value>tachyon.hadoop.TachyonFileSystem</value>
    </property>

Put a file X into HDFS. Run Spark Shell:

    $ ./spark-shell
    $ val s = sc.textFile("tachyon://localhost:19998/X")
    $ s.count()

Take a look at [http://localhost:19999](http://localhost:19999), there should be a dataset info there.

## [[Running Hadoop MapReduce on Tachyon|Running Hadoop MapReduce on Tachyon]]