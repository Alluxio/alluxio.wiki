Tachyon has four configuration files which can be found under src/java/tachyon/conf. The environment configuration file responsible for setting system properties is under conf/tachyon-env.sh. A template is provided with the zip. Before starting Tachyon, make sure to properly modify the provided tachyon-env.sh.template file and save as tachyon-env.sh.

## Common Configuration

The common configuration (CommonConf.java) contains constants which specify paths and the log appender name.

**TACHYON_HOME**: The path to the Tachyon directory. It is set via the system property "tachyon.home". This property is directly set by the script that starts master or worker nodes via command line options (see bin/start-local.sh).

**UNDERFS_ADDRESS**: The path to the underlying file system. It is set via the system property "tachyon.underfs.address" and defaults to TACHYON_HOME.

**TACHYON_DATA_FOLDER**: The path to the data folder. The data folder will always be in the underlying file system folder. The default path is UNDERFS_ADDRESS/tachyon/data. This path can be modified by setting the system property "tachyon.data.folder".

**TACHYON_WORKERS_FOLDER**: The path to the workers folder. The workers folder will always be in the underlying file system folder. The default path is UNDERFS_ADDRESS/tachyon/workers. This path can be modified by setting the system property "tachyon.workers.folder".

**LOGGER_TYPE**: The name of the appender to use. Appenders are specified in conf/log4j.properties. The two types are worker loggers and master loggers. The logger type determines the file where the logging output will be recorded. The logger type is set by the system property "tachyon.logger.type" which is directly set by the script which starts a worker or master node (see bin/start-local.sh). The default value is an empty string, which will cause logs to be displayed in the console. This should only occur for client generated logs.

## Master Configuration

The master configuration (MasterConf.java) specifies information regarding the master node, such as address and port number.

**CHECKPOINT_FILE**: The path to the file which stores checkpointing data. This path is set by the system property "tachyon.master.checkpoint.file". The default value is TACHYON_HOME/data/tachyon_checkpoint.data.

**LOG_FILE**: The path to the file which stores the Master's recovery log. This path is set by the system property "tachyon.master.log.file". The default value is TACHYON_HOME/data/tachyon_log.data.

**HOSTNAME**: The hostname of Tachyon's internet address. It is set by the system property "tachyon.master.hostname". The default value is localhost.

**PORT**: The port Tachyon's master node runs on. It is set by the system property "tachyon.master.port". The default value is the default port which can be found in src/java/tachyon/Constants.java.

**WEB_PORT**: The port Tachyon's web interface runs on. It is set by the system property "tachyon.master.web.port". The default value is the default web port which can be found in Constants.java.

**WHITELIST**: The list of files which will be allowed to be cached. It is set by the system property "tachyon.master.whitelist" which will have the prefixes of the paths separated by semi-colons. The default value is "/" meaning all files can be cached.

**PINLIST**: The list of files that will be cached if possible. It is set by the system property "tachyon.master.pinlist" which will have the prefixes of the paths separated by semi-colons. The default value is null meaning no file has caching priority.

## User Configuration

The user configuration (UserConf.java) specifies values regarding file system access.

**FAILED_SPACE_REQUEST_LIMITS**: The number of times to request space allocation from the file system before aborting. It is set by the system property "tachyon.user.failed.space.request.limits". The default value is 3.

**QUOTA_UNIT_BYTES**: The minimum number of bytes that will be requested from a worker. It is set by the system property "tachyon.user.quota.unit.bytes". The default value is 8MB.

**FILE_BUFFER_BYTES**: The size of the file buffer. It is set by the system property "tachyon.user.file.buffer.bytes". The default value is 1MB.

**HDFS_ADDRESS**: The path to the hadoop filesystem. It is set by the system property "tachyon.user.hdfs.address". The default value is null.

## Worker Configuration

The worker configuration (WorkerConf.java) specifies information regarding the worker nodes, such as address and port number.

**MASTER_HOSTNAME**: The hostname of Tachyon's internet address. It is set by the system property "tachyon.master.hostname". The default value is localhost.

**MASTER_PORT**: The port Tachyon's master node runs on. It is set by the system property "tachyon.master.port". The default value is the default port which can be found in src/java/tachyon/Constants.java.

**PORT**: The port Tachyon's worker node runs on. It is set by the system property "tachyon.worker.port". The default value is the default port which can be found in Constants.java.

**DATA_PORT**: The data port for Tachyon's worker node. It is set by the system property "tachyon.worker.data.port". The default value is the default port which can be found in Constants.java.

**DATA_FOLDER**: The path to the data folder for Tachyon's worker nodes. It is set by the system property "tachyon.worker.data.folder". The default value is "/mnt/ramdisk". Note that for Mac operating systems, the value should be "/Volumes/<name of folder>".

