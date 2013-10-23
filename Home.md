Tachyon is a fault tolerant distributed file system enabling reliable file sharing at memory-speed across cluster frameworks, such as Spark and MapReduce. It achieves high performance by leveraging lineage information and using memory aggressively. Tachyon caches working set files in memory, and enables different jobs/queries and frameworks to access cached files at memory speed. Thus, Tachyon avoids going to disk to load datasets that are frequently read.

On April 10th, 2013, we put out a soft release of [Tachyon 0.2.0 Alpha](https://github.com/amplab/tachyon/wiki/Tachyon-Release-0.2). The new version is more stable and also features performance improvements. It is, however, a soft release and we are working full time towards a full hard release that contains a stable version of the features that we expect will be core to Tachyon. Stay tuned.

[Releases and Downloads](https://github.com/amplab/tachyon/releases) | [User Documentation](wiki#user-documentation) | [Developer Documentation](wiki#developer-documentation) | [Acknowledgement](wiki#acknowledgement)

## Current Features

* **Java-like File API**: Tachyon's native API is similar to JAVA file, providing InputStream, OutputStream interface, and efficient support for memory mapped I/O. Using this API would get best performance from Tachyon

* **Compatibility**: Tachyon implements Hadoop FileSystem interface, therefore, Hadoop MapReduce and Spark can run with Tachyon without modification. However, close integration is required to fully take advantage of Tachyon and we are working towards that. End-to-end latency speedup depends on the workload and the framework, since various frameworks have different execution overhead.

* **Native support for raw tables**: Table data with hundreds or more columns is common in data warehouses. Tachyon provides native support for multi-columned data. The user can choose to only put hot columns in memory.

* **Pluggable underlayer file system**: Tachyon checkpoints in memory data into the underlayer file system. Tachyon has a generic interface to make plugging an underlayer file system easy. It currently supports HDFS, and single node local file system.

* **Web UI**: Users can browse the file system easily through web UI. Under debug mode, administrators can view detailed information of each file, including locations, checkpoint path, etc.

* **Command line interaction**: Users can use ./bin/tachyon tfs to interact with Tachyon, e.g. copy data in and out of the file system.

## User Documentation

[[Running Tachyon Locally]]: Get Tachyon up and running on a single node for a quick spin in ~ 5 mins.

[[Running Tachyon on a Cluster]]: Get Tachyon up and running on your own cluster.

[[Running Spark on Tachyon]]: Get Spark running on Tachyon

[[Running Shark on Tachyon]]: Get Shark running on Tachyon

[[Running Hadoop MapReduce on Tachyon]]: Get Hadoop MapReduce running on Tachyon

[[Configuration-Settings]]: How to configure Tachyon.

[[Command-Line-Interface]]: Interact with Tachyon through command line.

[Tachyon Developer Preview presentation](https://docs.google.com/viewer?url=http%3A%2F%2Ffiles.meetup.com%2F3138542%2FTachyon_2013-05-09_Spark_Meetup.pdf) at Spark User Meetup (May, 2013)

## Downloads

[tachyon-0.2.1-bin.tar.gz](http://tachyon-project.org/downloads/tachyon-0.2.1-bin.tar.gz) — Tachyon 0.2.0 binary with Hadoop1/CDH3

[tachyon-0.2.0-bin.tar.gz](http://tachyon-project.org/downloads/tachyon-0.2.0-bin.tar.gz) — Tachyon 0.2.0 binary with Hadoop1/CDH3

## Release Documentation

[[Tachyon Release 0.2.1|Tachyon-Release-Notes#tachyon-021-release-april-26-2013]] - Apr 26, 2013

[[Tachyon Release 0.2.0|Tachyon-Release-Notes#tachyon-020-release-april-10-2013]] - Apr 10, 2013

[[Tachyon Release 0.1.0|Tachyon-Release-Notes#tachyon-010-release-dec-22-2012]] - Dec 21, 2012

## Developer Documentation

[[Startup Tasks for New Contributors]]: For people who are interested in contributing.

[[Building Tachyon Master Branch]]

## Support or Contact

You are welcome to join our [mailing list](https://groups.google.com/forum/?fromgroups#!forum/tachyon-users) to discuss questions and make suggestions. We use [JIRA](https://spark-project.atlassian.net/browse/TACHYON) to track development / issues. If you are interested in trying out Tachyon in your cluster, please contact [Haoyuan](mailto:haoyuan@cs.berkeley.edu).

## Acknowledgement

Tachyon is developed in the UC Berkeley AMP Lab. The research and development is supported in part by NSF CISE Expeditions award CCF-1139158 and DARPA XData Award FA8750-12-2-0331, and gifts from Amazon Web Services, Google, SAP, Blue Goji, Cisco, Clearstory Data, Cloudera, Ericsson, Facebook, General Electric, Hortonworks, Huawei, Intel, Microsoft, NetApp, Oracle, Quanta, Samsung, Splunk, VMware and Yahoo!.

## Related Projects

[Berkeley Data Analysis Stack (BDAS)](https://amplab.cs.berkeley.edu/bdas/) from AMPLab at Berkeley