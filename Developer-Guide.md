A list of tasks that everyone should do before contributing to Shark.

1. [[Running Tachyon Locally]]

2. [[Running Tachyon on a Cluster]] (Optional)

3. Read [[Configuration-Settings]] (Optional) and play [[Command-Line-Interface]] (Optional)

4. Read and understand [an example](https://github.com/amplab/tachyon/blob/master/src/main/java/tachyon/examples/BasicOperations.java).

5. [[Building Tachyon Master Branch]]. Run `mvn test` and make sure all tests pass.

6. Fork the repository, write/add unit tests/java doc for one or two files in the following list, and then submit a pull request.

***

    `src/main/java/tachyon/Worker.java`

    `src/main/java/tachyon/WorkerClient.java`

    `src/main/java/tachyon/CommonUtils.java`

    `src/main/java/tachyon/MasterInfo.java`

    `src/main/java/tachyon/Pair.java`

    `src/main/java/tachyon/UserInfo.java`

    `src/main/java/tachyon/PrefixList.java`

    `src/main/java/tachyon/DataServerMessage.java`

    `src/main/java/tachyon/DataServer.java`

    `src/main/java/tachyon/WorkerStorage.java`

    `src/main/java/tachyon/InodeFolder.java`

    `src/main/java/tachyon/Users.java`

    `src/main/java/tachyon/MasterWorkerInfo.java`
***

### The request will be reviewed. After being merged, you become a Tachyon contributor!