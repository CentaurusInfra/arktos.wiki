This document tracks the milestones, tasks and ideas related to scale out Arktos.

# Tasks

## Milestone 1 (One tenant partition, One resource partition, API Gateway)

**API gateway:**

- [x] Setup a proxy to statically route requests: 1) for "nodes" and "nodeLeases", redirect to resource partition. 2) for everything else, redirect to tenant partition
- [x] Workaround: redirect some requests (for common system-level URLs) based on client IP 
- [ ] Switch to HAProxy if the watch issue of Nginx blocks or fails the scalability test

**Build&Test Scripts:**
- [x] Have simple scripts to launch a tenant partition, a resource partition and an API gateway.
  * For tenant partition, disable node controller and workload controller manager, add deployment and replicaSet controllers into controller manager (https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)
  * for resource partition, disable scheduler, workload controller manager and other controllers except node lifecycle controller 
- [x] Do we need nodeIPAM controller?  
- [x] Update Kubemark and perf test to work with the scale-out design.
- [x] The service token issue in NodeLifecycle controller?
- [x] A new branch for scale-out PoC
- [ ] Prometheus settings for multi API Servers
- [ ] Fix issues emerged during test runs
  - [ ] time out errors during pod deletion 
  - [ ] pod creation errors starting from 5K (maybe due to proxy?)
 
**Investigation:**
- [x] Why is there a huge latency delay -- (Added HTTP 1.1)
- [x] Intermittent timeout for watch requests on proxy
- [x] Manual e2e tests for key flows
- [x] scheduler: node informer using a new client 
- [x] kubelet: node and lease update using a new client

## Milestone 2 (Multiple tenant partitions, one resource partition)

- [x] Proxy configuration changes to support multiple tenant partitions 
- [x] HAProxy configuration
- [x] Cherry-pick kubemark & setup changes from m1 branch
- [ ] Kubelet changes 
  - [x] Use multiple kube clients to watch all tenant partitions
  - [x] Pods keep crashing and restarting
  - [x] Use the right kube client to update pod status 
  - [x] Use the right kube client to pod deletion
  - [x] Use the right kube client for PVs
  - [x] Fixing the multi-tenancy bugs in statefulSet controller 
  - [x] Bug fix: always uses the RP client to do all node status & lease update
  - [x] Bug fix: concurrent map access error. Verify it's the same issue on master branch, cherry-pick all recent improvements if it is.
  - [ ] How to handle resources in system space which can come from any tenant partition 
- [ ] Node controller changes
  - [x] Use multiple kube clients to watch pods/daemonSets
- [x] Kubemark component changes to support multiple clients
- [ ] Test setup & script changes 
  - [x] Dynamically configure proxy with TP/RP IPs
  - [x] Hollow nodes talk to multiple TPs
  - [x] Create two tenants on TP1 and TP2 in the test deployment script
  - [x] Change test to create workloads under a non-system tenant for density test
  - [x] Pods stuck in "terminating" status during test when test tries to delete pods
  - [ ] Change test to create workloads under a non-system tenant for load test
  - [ ] Two parallel perf-tests for different tenants, supporting system space requests
  - [ ] Verify if tests require system resource access
  - [ ] Update wiki for scale-out test setup
  
- [ ] Investigation
  - [ ] "endpoint not found" error in resource partition

## Future Milestones
- [ ] Kubectl: design support on static pod
- [ ] Kubectl: use the right client to send events to different tenant partitions and resource partitions
- [ ] TP API Server needs to get node objects for commands like "kubectl attach/log/.." 
- [ ] Update node controller to use a separate client for objects in tenant partition
- [ ] Improve Kubemark to simulate more than 20K nodes.
- [ ] Change Proxy (API Gateway) to use dynamic map lookup instead of static configuration.
- [ ] Reduce the number of watch connections on a tenant partition.
- [ ] One scheduler instance can't cache unlimited nodes. need optimizations like node preferences.
- [ ] Scheduler sampling to improve scheduling throughput.
- [ ] Reduce scheduling conflicts (still node preference?)
- [ ] Some controllers in tenant partitions also cache all nodes. Needs change as well.
- [ ] Current node controller caches all pods and statefulsets. 
- [ ] Try to avoid aggregated watch on API gateway
  -- does "node.podList" help?
- [ ] Do we still need to coordinate etcd revisions among partitions? Probably not. But need more detailed analysis and some changes.

## Links

[M2 Architecture Diagram](https://drive.google.com/file/d/1BoNIjPOdVZ3SShgBu5tDysXOYDoYJwRr/view)

[How to setup scale-out test](https://github.com/chenqianfzh/arktos/wiki/FYI:-Steps-to-Run-Non-System-Tenant-Perf-Test)