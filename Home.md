Tachyon enables high-throughput memory sharing between different jobs/queries and cloud computing frameworks, such as Spark and MapReduce. This is done by leveraging something that resembles the Spark RDD abstraction. Tachyon will cache datasets in memory, and enable different jobs/queries and frameworks to access cached datasets at memory speed. Thus, Tachyon avoids going to disk to load datasets that is frequently read. It has following main use cases:

* Different jobs/queries (Spark/Shark/StreamingSpark/Hadoop) accessing the same datasets will read it directly from memory, except the first time it is loaded from disk.
* If a job that read a dataset crashes, the restarted job does not need to read the dataset from disk, but can read it at memory speed from Tachyon. 

## User Documentation

There is a small corpus of helpful documents on Shark. The [tachyon-users mailing list](https://groups.google.com/forum/?fromgroups#!forum/tachyon-users) is also very active and will be a helpful resource for beginners. You can also use the [mailing list](https://groups.google.com/forum/?fromgroups#!forum/tachyon-users) to report bugs.

[[Building Tachyon from Source Code]]: How to build Tachyon from the scratch in ~ 5 mins.

[[Running Tachyon Locally]]: Get Tachyon up and running on a single node for a quick spin in ~ 5 mins.

[[Running Tachyon on EC2]]: Launch a Tachyon cluster on Amazon EC2 in ~ 10 mins, including examples on how to query data in S3.

[[Running Tachyon on a Cluster]]: Get Tachyon up and running on your own cluster.

## Release Documentation

[[Tachyon Release 0.1]] - Dec 21, 2012

## Developer Documentation
[[Developer Guide]]: For people who are interested in contributing. We don't have much here yet, but plan to add more content soon.

## Acknowledgement
Tachyon is developed in the [UC Berkeley AMP Lab](http://amplab.cs.berkeley.edu). The research and development is supported in part by NSF CISE Expeditions award CCF-1139158, gifts from Amazon Web Services, Google, SAP,  Blue Goji, Cisco, Cloudera, Ericsson, General Electric, Hewlett Packard, Huawei, Intel, Microsoft, NetApp, Oracle, Quanta, Splunk, VMware and by DARPA (contract #FA8650-11-C-7136).

## Related Projects

[Spark](http://www.spark-project.org): A in-memory cluster computing framework that can run on Tachyon.

[Shark](http://shark.cs.berkeley.edu): A large-scale data warehouse system for Spark designed to be compatible with Apache Hive, can also run on Tachyon.