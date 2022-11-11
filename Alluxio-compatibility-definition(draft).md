We provide compatibility with old version alluxio service and client within a big version(`Alluxio-BIG_VERSION-SMALL_VERSION-TINY_VERSION`), so that we can support user `rolling upgrade` clients, workers and masters through `multiply thread` in the same period.

Concretely, we should keep the old behavior work with the original configuration under the following situation.

- Rolling upgrade Clients: NewClient1, OldClient2, NewMasters, NewWorker1, NewWorker2.
<img width="492" alt="image" src="https://user-images.githubusercontent.com/17329931/201265413-a4dad935-0af0-4d25-9aee-8dd5d767f469.png">

- Rolling upgrade Workers: NewClient1, OldClient2, NewWorker1, OldWorker2, NewMasters.
<img width="519" alt="image" src="https://user-images.githubusercontent.com/17329931/201265559-048629ac-6ad6-45de-a529-f71522372f5a.png">

- Rolling upgrade Masters: NewClient1, OldClient2, NewWorker1, OldWorker2, NewMaster1, OldMaster2, OldMaster3

  - First, we will transfer leadership from Master1 to Other Masters, let's say Master2, then upgrade master1 to NewMaster1.
<img width="509" alt="image" src="https://user-images.githubusercontent.com/17329931/201265789-bf1c9d09-a381-4395-bee4-fedc3db4c009.png">

  - Second, we transfer leadership from Master2 to NewMaster1, if NewMaster1 didn't run as good as expected, just transfer leadership back to the OldMaster2 at once.
<img width="533" alt="image" src="https://user-images.githubusercontent.com/17329931/201266875-3b5e55d2-1826-483e-9ac1-f117b2a1ab5c.png">

  - Finally, after we observe NewMaster1 for a certain time and we can brave enough to upgrade all masters to New Version.

<img width="511" alt="image" src="https://user-images.githubusercontent.com/17329931/201267095-91e24b8c-d2ae-4533-95a6-61dc70a0ae4e.png">



Same with job service.