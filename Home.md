Tachyon is a fault tolerant distributed ﬁle system enabling reliable file sharing at memory-speed across cluster frameworks, such as Spark and MapReduce. This is done by leveraging lineage information and using memory aggressively.

Tachyon caches working set files in memory, and enables different jobs/queries and frameworks to access cached files at memory speed. Thus, Tachyon avoids going to disk to load datasets that is frequently read. It has following main use cases:

* Different jobs/queries (Spark/Shark/StreamingSpark/Hadoop) accessing the same files will read it directly from memory, except the first time it is loaded from disk.
* If a job that read a file crashes, the restarted job does not need to read the file again from disk, but can read it at memory speed from Tachyon. 

### Master Branch [![Build Status](https://amplab.cs.berkeley.edu/jenkins/job/Tachyon-Hadoop1/badge/icon)](https://amplab.cs.berkeley.edu/jenkins/job/Tachyon-Hadoop1/)

## User Documentation

There is a small corpus of helpful documents on Tachyon. The [tachyon-users mailing list](https://groups.google.com/forum/?fromgroups#!forum/tachyon-users) is also very active and will be a helpful resource for beginners. We use [JIRA](https://spark-project.atlassian.net/browse/TACHYON) to track development / issues. You can either use the [mailing list](https://groups.google.com/forum/?fromgroups#!forum/tachyon-users) or [JIRA](https://spark-project.atlassian.net/browse/TACHYON) to report bugs.

[[Running Tachyon Locally]]: Get Tachyon up and running on a single node for a quick spin in ~ 5 mins.

[[Running Tachyon on a Cluster]]: Get Tachyon up and running on your own cluster.

[[Configuration-Settings]]: How to configure Tachyon.

[[Command-Line-Interface]]: Interact with Tachyon through command line.

## Downloads

[tachyon-0.2.1-bin.tar.gz](http://tachyon-project.org/downloads/tachyon-0.2.1-bin.tar.gz) — Tachyon 0.2.0 binary with Hadoop1/CDH3

[tachyon-0.2.0-bin.tar.gz](http://tachyon-project.org/downloads/tachyon-0.2.0-bin.tar.gz) — Tachyon 0.2.0 binary with Hadoop1/CDH3

## Release Documentation

[[Tachyon Release 0.1.0]] - Dec 21, 2012

[[Tachyon Release 0.2.0|Tachyon Release 0.2]] - Apr 10, 2013

[[Tachyon Release 0.2.1|Tachyon Release 0.2]] - Apr 26, 2013

## Developer Documentation

[[Building Tachyon from Source Code]]: How to build Tachyon from the scratch in ~ 5 mins.

[[Developer Guide]]: For people who are interested in contributing. We don't have much here yet, but plan to add more content soon.

## Acknowledgement
Tachyon is developed in the [UC Berkeley AMP Lab](http://amplab.cs.berkeley.edu). The research and development is supported in part by NSF CISE Expeditions award CCF-1139158, gifts from Amazon Web Services, Google, SAP,  Blue Goji, Cisco, Cloudera, Ericsson, General Electric, Hewlett Packard, Huawei, Intel, Microsoft, NetApp, Oracle, Quanta, Splunk, VMware and by DARPA (contract #FA8650-11-C-7136).

## Related Projects

[Spark](http://www.spark-project.org): A in-memory cluster computing framework that can run on Tachyon.

[Shark](http://shark.cs.berkeley.edu): A large-scale data warehouse system for Spark designed to be compatible with Apache Hive, can also run on Tachyon.