This document tracks the milestones, tasks and ideas related to scale out Arktos.

# Milestones

1. Prototype: 1 tenant partition, 1 resource partition, API Gateway
2. Future milestones

# Tasks


## Milestone 1

**API gateway:**
- [ ] Setup a proxy to statically route requests: 1) for "nodes" and "nodeLeases", redirect to resource partition. 2) for everything else, redirect to tenant partition

**Resource partition:**
- [ ] Update script to launch a resource partition with simplified controller manager, no scheduler
- [ ] Disable all other controllers in control manager except NodeLifecycle controller
- [ ] The service token issue in NodeLifecycle controller?

**Tenant partition:**

**Build&Test Scrips:**
- [ ] Have simple scripts to launch a tenant partition, a resource partition and an API gateway.
- [ ] Update Kubemark and perf test to work with the scale-out design.

# Future Milestones

- [ ] Reduce the number of watch connections on a tenant partition
- [ ] Try to avoid aggregations on API gateway
  -- does "node.podList" help?
- [ ] Do we still need to coordinate etcd revisions among partitions? Probably not. But need more detailed discussions. 
