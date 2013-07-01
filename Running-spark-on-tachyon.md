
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