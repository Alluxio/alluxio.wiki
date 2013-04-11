Release date: Dec 22, 2012

Tachyon v0.1.0 enables high-throughput memory sharing between different jobs/queries and cloud computing frameworks, such as Spark and MapReduce. This is done by leveraging something that resembles the Spark RDD abstraction. Tachyon will cache datasets in memory, and enable different jobs/queries and frameworks to access cached datasets at memory speed. Thus, Tachyon avoids going to disk to load datasets that is frequently read. It has following main use cases:
* Different jobs/queries (Spark/Shark/StreamingSpark/Hadoop) accessing the same datasets will read it directly from memory, except the first time it is loaded from disk.
* If a job that read a dataset crashes, the restarted job does not need to read the dataset from disk, but can read it at memory speed from Tachyon. 

Based on current data, for certain workloads, the system can improve Spark job 7x, as well as MapReduce performance by 10x.