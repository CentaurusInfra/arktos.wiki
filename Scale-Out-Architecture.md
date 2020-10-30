This document tracks the milestones, tasks and ideas related to scale-out architecture.

# Milestones

1. Prototype: 1 tenant partition, 1 resource partition, API Gateway
2. Future milestones

# Tasks


## Milestone 1

**For API gateway:**
- [ ] Setup a proxy to statically route requests:
     ** For "nodes" and "nodeLeases", redirect to resource partition
     ** For everything else, redirect to tenant partition

**For resource partition:**

- [ ] Update script to launch a resource partition with simplified controller manager, no scheduler
- [ ] Disable all other controllers in control manager except NodeLifecycle controller
- [ ] Solve the service token issue in NodeLifecycle controller

**For tenant partition:**

# Future Milestone

- [ ] Reduce the number of watch connections on a tenant partition
