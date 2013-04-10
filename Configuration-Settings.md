Tachyon configuration parameters fall into four categories: Master/Worker/Common(Master and Worker)/User configurations. The environment configuration file responsible for setting system properties is under conf/tachyon-env.sh. A template is provided with the zip: conf/tachyon-env.sh.template.

## Common Configuration

The common configuration (CommonConf.java) contains constants which specify paths and the log appender name.
<table>
<tr>
<th> Property Name </th>
<th> Default </th>
<th> Represents </th>
</tr>
<tr>
<th> tachyon.home </th>
<th> Automatically set </th>
<th> The path to the Tachyon directory. </th>
</tr>
<tr>
<th> tachyon.underfs.address </th> 
<th> "tachyon.home" </th> 
<th> The path to the underlying file system. </th>
</tr>
<tr>
<th> tachyon.data.folder </th>
<th> "tachyon.underfs.address"/tachyon/data </th>
<th> The path to the data folder. </th>
</tr>
<th> tachyon.workers.folder </th>
<th> "tachyon.underfs.address"/tachyon/workers </th>
<th> The path to the workers folder. </th>
</tr>
<tr>
<th> tachyon.logger.type </th>
<th> Automatically set </th>
<th> The name of the appender to use (see conf/log4j.properties). Client generated logs will be shown in the console. </th>
</tr>
</table>
## Master Configuration

The master configuration (MasterConf.java) specifies information regarding the master node, such as address and port number.
<table>
<tr>
<th> Property Name </th>
<th> Default </th>
<th> Represents </th>
</tr>
<tr>
<th> tachyon.master.checkpoint.file </th>
<th> "tachyon.home"/data/tachyon_checkpoint.data </th>
<th> The path to the file which stores checkpointing data. </th>
</tr>
<tr>
<th> tachyon.master.log.file </th>
<th> "tachyon.home"/data/tachyon_log.data </th>
<th> The path to the file which stores the Master's recovery log. </th>
</tr>
<tr>
<th> tachyon.master.hostname </th>
<th> localhost </th>
<th> The hostname of Tachyon's internet address </th>
</tr>
<tr>
<th> tachyon.master.port </th>
<th> 19998 </th>
<th> The port Tachyon's master node runs on. </th>
</tr>
<tr>
<th> tachyon.master.web.port </th>
<th> 19999 </th>
<th> The port Tachyon's web interface runs on. </th>
</tr>
<tr>
<th> tachyon.master.whitelist </th>
<th> / </th>
<th> The list of prefixes of the paths which are cacheable, separated by semi-colons. / means all files can be cached. </th>
</tr>
<tr>
<th> tachyon.master.pinlist </th>
<th> </th>
<th> The list of files that will be cached if possible. The default does not give any file caching priority.</th>
</tr>
</table>

## Worker Configuration

The worker configuration specifies information regarding the worker nodes, such as address and port number.
<table>
<tr>
<th> Property Name </th>
<th> Default </th>
<th> Represents </th>
</tr>
<tr>
<th> tachyon.worker.port </th>
<th> 29998 </th>
<th> The port Tachyon's worker node runs on. </th>
</tr>
<tr>
<th> tachyon.worker.data.port </th>
<th> 29999 </th>
<th> The port Tachyon's worker's data server runs on. </th>
</tr>
<tr>
<th> tachyon.worker.data.folder </th>
<th> /mnt/ramdist </th>
<th> The path to the data folder for Tachyon's worker nodes. Note for macs the value should be "/Volumes/<name of folder>" </th>
</tr>
</table>

## User Configuration

The user configuration specifies values regarding file system access.

<table>
<tr>
<th> Property Name </th>
<th> Default </th>
<th> Represents </th>
</tr>
<tr>
<th> tachyon.user.failed.space.request.limits </th>
<th> 3 </th>
<th> The number of times to request space from the file system before aborting </th>
</tr>
<tr>
<th> tachyon.user.quota.unit.bytes </th>
<th> 8 MB </th>
<th> The minimum number of bytes that will be requested from a worker at a time </th>
</tr>
<tr>
<th> tachyon.user.file.buffer.bytes </th>
<th> 1 MB </th>
<th> The size of the file buffer to use for file system reads/writes. </th>
</tr>
<tr>
<th> tachyon.user.hdfs.address </th>
<th> </th>
<th> The path to the hadoop filesystem </th>
</tr>
</table>

```bash
# Path to the conf directory.
CONF_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"

export TACHYON_RAM_FOLDER=/Volumes/ramdisk
export TACHYON_MASTER_ADDRESS=localhost
export TACHYON_HDFS_ADDRESS=hdfs://localhost:8020
export TACHYON_WORKER_MEMORY_SIZE=512MB

# Set location of the log4j.properties file
# Address of HDFS set to hdfs://localhost:8020
# Worker size set to 512 MB 
# Set worker folder to /Volumes/ramdist/tachyonworker
# Set Master recovery log to <tachyon directory>/data/tachyon_log.data

export TACHYON_JAVA_OPTS="
  -Dlog4j.configuration=file:$CONF_DIR/log4j.properties
  -Dtachyon.hdfs.address=$TACHYON_HDFS_ADDRESS
  -Dtachyon.worker.memory.size=$TACHYON_WORKER_MEMORY_SIZE
  -Dtachyon.worker.data.folder=$TACHYON_RAM_FOLDER/tachyonworker/
  -Dtachyon.master.log.file=$TACHYON_HOME/data/tachyon_log.data
"
```