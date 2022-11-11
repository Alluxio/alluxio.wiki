We provide compatibility with old version alluxio service and client within a big version(Alluxio-BIG_VERSION-SMALL_VERSION-TINY_VERSION), so that we can support user `rolling upgrade clients`, workers and masters.

Concretely, we should keep the old behavior work with the original configuration under the following situation.

- Rolling upgrade Clients: NewClient1, OldClient2, NewMasters, OldWorker1, NewWorker2.
- Rolling upgrade Workers: NewWorker1, OldWorker2, NewMasters/OldMasters.
- Rolling upgrade Masters: OldClient,OldWorkers,NewMaster1/OldMaster2/OldMaster3

Same with job service.