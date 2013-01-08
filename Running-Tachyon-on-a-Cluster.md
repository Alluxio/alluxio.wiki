To run a Tachyon on a cluster, download Tachyon into a machine:

    $ wget https://github.com/downloads/amplab/tachyon/tachyon.tar.gz
    $ tar xvfz tachyon.tar.gz

Edit `tachyon-env.sh` file. Setup `TACHYON_HDFS_ADDRESS=hdfs://HDFS_HOSTNAME:HDFS_PORT`. 

Edit `slaves` file, add slaves' hostnames into it. Sync the configuration to all nodes.

Suppose you untar the file into `tachyon-0.1/` folder. Now, you can start Tachyon:

    $ ./tachyon-0.1/bin/tachyon-start.sh

Note: since Tachyon needs to setup RAMfs, tachyon-start.sh will require users to input their root password.

To verify that Tachyon is running, you can visit http://localhost:9998, or see the log in the folder tachyon-0.1/logs.

#Run with Spark

Edit Spark `/root/spark/conf/spark-env.sh`, add:

    export SPARK_CLASSPATH=/root/tachyon/target/tachyon-1.0-SNAPSHOT-jar-with-dependencies.jar
    SPARK_JAVA_OPTS+=" -Dtachyon.hdfs.address=hdfs://HDFS_HOSTNAME:HDFS_PORT -Dspark.default.parallelism=1 "
    export SPARK_JAVA_OPTS

Edit Spark's `hdfs-site.xml`, add:

    <property>
      <name>fs.tachyon.impl</name>
      <value>tachyon.hadoop.TachyonFileSystem</value>
      <description></description>
    </property>

Sync Spark's new configuration to all nodes:

    $ cd /root/spark/conf
    $ /root/mesos-ec2/copy-dir .

Put a file X into HDFS. Run Spark Shell:

    $ ./spark-shell
    $ val s = sc.textFile("tachyon://tachyon_master_host:9999/X")
    $ s.count()

Take a look at `MasterMachineHostName:9998`, there should be a dataset info there. The Tachyon will load `hdfs://HDFS_HOSTNAME:HDFS_PORT/X` into the system.