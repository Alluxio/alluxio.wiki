# Membership Module
Membership module is introduced as of 08/01/2023 targeting to replace worker-registration on master.
Membership module provides capability to either 
1) use a static file to provide a pre-set of worker list for a alluxio cluster
2) use etcd cluster as a distributed system membership coordinator

## Code structure
`MembershipManager` is the module interface for different implementation of membership management. There are currently 3 implementations:
1) **NOOP** - `NoOpMembershipManager`: fallback to the old way of using master for worker registration is still leveraged for regression/testing purpose.
2) **STATIC** - `StaticMembershipManager`: uses a static config file(default file is $ALLUXIO_HOME/conf/workers) to configure a list of workers hostnames to form the alluxio cluster, it doesn't provide membership capability as to track any new member joining / leaving, member liveliness. It's merely used as a simple quickstart deployment way to spin up a DORA alluxio cluster.
3) **ETCD** - `EtcdMembershipManager`: uses a pre-configured standalone etcd cluster to manage worker membership. On first startup, worker will register itself to etcd, and then keeping its liveness to etcd throughout its process lifetime. Through EtcdMembershipManager module, either client or worker could get informations about:
> a. What are the currently registered workers?

> b. What are the currently alive workers?

## Deployment
### NOOP
No need to configure anything, it will not leverage any MembershipManager module at all.

### STATIC
Use a static file, following the format of conf/workers (refer to : https://docs.alluxio.io/os/user/stable/en/deploy/Running-Alluxio-On-a-Cluster.html?q=conf%2Fworkers#basic-setup) , put hostnames of ALL workers on each new line. And configure the alluxio-site.properties with:
    
    alluxio.worker.membership.manager.type=STATIC
    alluxio.worker.static.config.file=<absolute_path_to_static_config_workerlist_file>
or just 
    
    alluxio.worker.membership.manager.type=STATIC

then conf/workers will be used. e.g. configure an alluxio cluster with 2 workers, conf/workers:

    # List of Worker started on each of the machines listed below.
    ec2-1-111-11-111.compute-1.amazonaws.com
    ec2-2-222-22-222.compute-2.amazonaws.com           


### ETCD




