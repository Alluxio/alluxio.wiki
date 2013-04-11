## Tachyon 0.2.0 Release

Release date: April 10, 2013

The new version brings better API, new features, performance improvements, enhenced UI, and stability to Tachyon. See the documentation on the Github wiki to get started: https://github.com/amplab/tachyon/wiki

Major changes are documented below:

### JAVA File API:
* Tachyon has a API similar to JAVA file.
* Efficient support for no extra copy memory mapped IO.
* Provide InputStream, OutputStream API.

### Native support for raw table:
* Table data with hundreds or more columns is common in data warehouse. Tachyon provides native support for multi-columns data.
* The user can choose to put only often queried columns in memory.

### Pluggable underlayer file system:
* Tachyon checkpoint in memory data into underlayer file system. The system has a generic interface to make it pluggable. 
* Now, it supports HDFS, and single node local file system.

### Enhanced UI:
* The new web UI is more user friendly. 
* User can browser the file system easily. 
* With debug mode, admins can also view detailed information of each file, including locations, checkpoint path etc.

### Command line interaction
* User can use ./bin/tachyon tfs to interact with the file system.
* It is simple to copy data in and out of the file system.

### Simpler Deployment
* We have significantly simplified the deployment process.
* For example, [[Running Tachyon Locally]] contains a guide to launch Tachyon 0.2.0 locally in ~ 5 mins.

### Credits

Shark 0.2 was the work of a large set of new contributors from Berkeley and outside.
* Ram Sriharsha from Yahoo contributed a patch for the Shark Thrift server.
* Harvey Feng contributed the Hive 0.9 upgrade and improved map join implementation.
* Antonio Lupher contributed the map side aggregation tuning implementation.
* Denny Britz contributed support for ADD FILE and UDF/UDAF dynamic class loading.
* Patrick Wendell contributed the revamped documentation and extensive testing.
* Paul Ruan helped with testing. 