The additional prerequisite for this part is [Spark](http://spark-project.org/docs/latest/) (0.6 or later). We also assume that the user is running on Tachyon 0.2.1 or later and have set up Tachyon and Hadoop in accordance to these guides [[Local Mode|Running Tachyon Locally]] or [[Cluster Mode|Running Tachyon on a Cluster]].

Edit Spark `spark/conf/spark-env.sh`, add:

    export SPARK_CLASSPATH=/pathToTachyon/tachyon/target/tachyon-0.2.1-jar-with-dependencies.jar
    SPARK_JAVA_OPTS+=" -Dspark.default.parallelism=1 "
    export SPARK_JAVA_OPTS

Create a new file `spark/conf/core-site.xml` Add the following to it (for Tachyon 0.2.1 or before)

    <configuration>
      <property>
        <name>fs.tachyon.impl</name>
        <value>tachyon.hadoop.TachyonFileSystem</value>
      </property>
    </configuration>

(for Tachyon 0.3.0-SNAPSHOT or after)

    <configuration>
      <property>
        <name>fs.tachyon.impl</name>
        <value>tachyon.hadoop.TFS</value>
      </property>
    </configuration>

Put a file X into HDFS. Run Spark Shell:

    $ ./spark-shell
    $ val s = sc.textFile("tachyon://localhost:19998/X")
    $ s.count()
    $ s.saveAsTextFile("tachyon://localhost:19998/Y")

Take a look at [http://localhost:19999](http://localhost:19999), there should be a dataset info there.