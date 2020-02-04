This document lists the features that we've done, and what's remaining for each feature area. A blank feature area means we haven't started it yet.

Detailed design doc located https://github.com/futurewei-cloud/arktos/blob/master/docs/design-proposals/controller/scaleout-framework/ControllerFramework.md

# Support multiple controller mangers to serve same controller workloads

Supporting features

* Support list/watch based on field range (DONE - 2019/09)
* Add/generate HashKey to all workloads (DONE - 2019/08)
* CRUD of ControllerInstance entity in etcd (DONE - 2019/10)
* Controller framework that support auto register, update and health report (DONE - 2019/10)
* Migrate replicaset controller to new controller framework and run in parallel (DONE - 2019/08)
* Workload informer filter range reset (controller framework built-in) (DONE - 2019/12)
* Support list/watch on OwnerReference hashkey range (DONE - 2019/12)
* Working with multiple api server (Design - 2019/12)
* Deployment controller (to make sure multiple controller instance with same informer works together fine) (IP - 2019/12)
* Support list by range (TBD)

# Performance Test
* Test replicaset scale out latency/throughput (IP)
# Multiple controller instance type working together
* Volume controller (to make sure controllers that do not rely on list/watch will have expected scalability)
* Evaluate individual controller key per controller vs same controller key per controller manager (with ReplicaSet/Deployment/Volume controller implementation and performance test)

# Controller workload auto adjust
# Working with multiple api server (Design - 2019/12/31)
* Setup multiple api servers in Arktos (ideally with arktos-up.sh. OK with partially manually steps but need manual)
* Test GET requests with single key to all api servers, making sure understand whether it get data from cache or ETCD directly.
* Test POST/PATCH/DELETE requests with single key to all api servers, check two senarios: 1. update to latest revision; 2 update to non latest revision