To run a Tachyon on a cluster, download Tachyon into a machine:

    $ wget http://tachyon-project.org/downloads/tachyon-0.2.0-bin.tar.gz
    $ tar xvfz tachyon-0.2.0-bin.tar.gz

Edit `tachyon-env.sh` file. Setup `TACHYON_HDFS_ADDRESS=hdfs://HDFS_HOSTNAME:HDFS_PORT`, and corresponding tachyon.master.hostname

Edit `slaves` file, add slaves' hostnames into it. Sync the configuration to all nodes.

Now, you can start Tachyon:

    $ cd tachyon
    $ ./bin/format.sh
    $ ./bin/start.sh

To verify that Tachyon is running, you can visit http://tachyon.master.hostname:19999, or see the log in the folder tachyon/logs.

#Run with Spark

Edit Spark `/root/spark/conf/spark-env.sh`, add:

    export SPARK_CLASSPATH+=/pathToTachyon/tachyon/target/tachyon-0.2.0.jar
    SPARK_JAVA_OPTS+=" -Dspark.default.parallelism=1 "
    export SPARK_JAVA_OPTS

Edit Spark's `hdfs-site.xml`, add:

    <property>
      <name>fs.tachyon.impl</name>
      <value>tachyon.hadoop.TachyonFileSystem</value>
      <description></description>
    </property>

Put a file X into HDFS. Run Spark Shell:

    $ ./spark-shell
    $ val s = sc.textFile("tachyon://tachyon_master_host:19998/X")
    $ s.count()

Take a look at `MasterMachineHostName:9998`, there should be a dataset info there. The Tachyon will load `hdfs://HDFS_HOSTNAME:HDFS_PORT/X` into the system.