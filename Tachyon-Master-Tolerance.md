Tachyon uses Zookeeper to achieve master fault tolerance. It is also required to have a shared storage (such as HDFS) for writing logs and images.

In conf/tachyon-env.sh, these java options should be considered:


property name | example | represents
---|---|---
tachyon.usezookeeper| false | Whether or not Master processes should use Zookeeper.
tachyon.zookeeper.address|localhost:2181| The hostname and port Zookeeper is running on.
