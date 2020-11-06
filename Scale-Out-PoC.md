This document tracks the milestones, tasks and ideas related to scale out Arktos.

# Milestones

1. Prototype: 1 tenant partition, 1 resource partition, API Gateway
2. Future milestones

# Tasks


## Milestone 1

**API gateway:**

- [x] Setup a proxy to statically route requests: 1) for "nodes" and "nodeLeases", redirect to resource partition. 2) for everything else, redirect to tenant partition
- [ ] Workaround: redirect some requests (for common system-level URLs) based on client IP 

**Build&Test Scripts:**
- [x] Have simple scripts to launch a tenant partition, a resource partition and an API gateway.
  * For tenant partition, disable node controller and workload controller manager, add deployment and replicaSet controllers into controller manager (https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)
  * for resource partition, disable scheduler, workload controller manager and other controllers except node lifecycle controller 
- [x] Do we need nodeIPAM controller?  
- [ ] Update Kubemark and perf test to work with the scale-out design.
- [x] The service token issue in NodeLifecycle controller?
- [x] A new branch for scale-out PoC

**Investigation:**
- [ ] Why is there a huge latency delay
- [x] scheduler: node informer using a new client 
- [x] kubelet: node and lease update using a new client

## Milestone 2 (More partitions)

- [ ] Support multiple tenant partitons

## Future Milestones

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
