# Architecture

Etcd served as distributed system coordinator in alluxio Architecture, currently it provides the membership module to manage alluxio Dora cluster worker membership.

Topology of deployment:

            Etcd managing one Alluxio cluster                   Etcd managing multiple Alluxio clusters
                --------------                                         --------------        
               | Etcd cluster |                                       | Etcd cluster |
                --------------                                         --------------
               /       |       \                                     /                \
          ------------------------------                 ------------------------     -----------------------
         |     Alluxio Dora cluster 1   |               | Alluxio Dora cluster 1 |   | Alluxio Dora cluster 2 |
         | Worker | Worker | Worker |...|               | worker | worker ...    |   | worker | worker ...    |
          ------------------------------                 ------------------------     ------------------------

# Registration

## Initial cluster, Deploy and Spinup
* [StartEtcd] make sure etcd up and running..

* [StartWorkers], start 100 workers 

each worker will join the membership, it will first register itself to the path on etcd in the format of: 
    
    /DHT/<cluster_name>/AUTHORIZED/<worker_id>  
    // the cluster_name could be configured thru: alluxio.cluster.name` otherwise "DefaultAlluxioCluster" is used.
    // the worker_id is a auto-generated unique identifier of each worker
    // the value stored in this path is the worker info such as network addresses/port etc.

Note that this path is a permanent key-value pair registered on etcd. It's an idempotent operation at time of the starting up the worker process.
* [StartServiceDiscovery]

After registration, worker will do service registry on etcd for service discovery to report its liveliness.
It will create an ephemeral key path which binds an etcd lease with a fixed TTL (currently hard-coded to 2sec), and doing keep-alive calls to keep renewing the lease to report its liveliness. If the worker process crash or there's network partition happening on this worker, this path will be deleted by etcd after TTL passed.

    /ServiceDiscovery/<cluster_name>/<worker_id>

Either client or worker, when requesting etcd with prefix of "/ServiceDiscovery/<cluster_name>/" will get a list of living workers, comparing against the registered worker, we can get a list of failed workers.

## Bootstrapping a new worker

Simply start the worker with the configured the etcd endpoints, it will follow the steps of Registration and StartingServicediscovery registry, and automatically join the cluster membership. 

## Decommissioning

Currently unsupported.


_The details about deploying etcd backed alluxio cluster, check this wiki: https://github.com/Alluxio/alluxio/wiki/Membership-Module_

