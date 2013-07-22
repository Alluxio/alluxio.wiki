To run a Tachyon on a cluster, download Tachyon into a machine:

    $ wget http://tachyon-project.org/downloads/tachyon-0.2.1-bin.tar.gz
    $ tar xvfz tachyon-0.2.1-bin.tar.gz

Edit `tachyon-env.sh` file. Setup `TACHYON_HDFS_ADDRESS=hdfs://HDFS_HOSTNAME:HDFS_PORT` (or `TACHYON_UNDERFS_ADDRESS=hdfs://HDFS_HOSTNAME:HDFS_PORT` after 0.3.0), and corresponding tachyon.master.hostname

Edit `slaves` file, add slaves' hostnames into it. Sync the configuration to all nodes.

Now, you can start Tachyon:

    $ cd tachyon
    $ ./bin/format.sh
    $ ./bin/start.sh

To verify that Tachyon is running, you can visit http://tachyon.master.hostname:19999, or see the log in the folder tachyon/logs, or run a sample program:

    $ ./bin/run-all-tests.sh