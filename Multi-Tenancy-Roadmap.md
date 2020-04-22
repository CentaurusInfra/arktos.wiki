# Roadmap

This section lists a brief overview of the release theme of each milestone, and the key features delivered by the milestone. 

The details of each milestone and the execution status are listed in the next section.  

| Milestone   |      Release Theme      |  Key Features |
|----------|-------------|------|
| 130 | bootstrap |tenant object; tenant field; tenant space; 
| 330 | access control & API compatibility |short path; access control; tenant controller
| 430 | CRD, network(1), controllers(1)|
| 530 | controllers(2), network(2)|
| 630 | network(3), stabilization |
| Post 630| P2 Items | Performance Isolation, tenant fairness, etc

# Details

## Milestone 01/30/2020

#### Resource Management 
- [x] New API object "tenant" in system space
- [x] TenantName in ObjectMeta type.
- [x] Key path of the resources in etcd with tenant 
- [x] Self-links with tenant info included
- [x] Tenant resource url resolution and access control
- [x] Client-go changes to support tenancy

#### Controllers 
- [x] Tenancy-aware scheduler
- [x] Tenancy-aware replicaSet controller
- [x] Tenancy-aware deployment controller

#### Runtime 
- [ ] Support Kata to provide OS kernel isolation


## Milestone 03/30/2020

#### Resource Management 
- [x] Short path for tenant space resources in endpoint handler
- [x] Tenancy-aware certificate authenticator
- [x] Tenancy-aware  token authenticator
- [x] Tenancy-aware  RBAC authorizer
- [x] Tenant context in kube-config
- [x] tenancy-level API resource discovery

#### Controllers
- [x] Add tenant controller

## Milestone 04/30/2020

#### Resource Management 
- [x] Tenancy-aware CRD

#### Controllers 
- [x] tenancy-aware job controller
- [ ] tenancy-aware statefulSet controller

#### Network 
- [ ] New API object "network"

## Milestone 05/30/2020

#### Controllers 
- [ ] tenancy-aware XX controller

#### Network

- [ ] Flat network controller.
- [ ] Modify the current network controller to VPC network controller
- [ ] Set pod DNS based on the network the pod is attached to 

## Milestone 06/30/2020

- [ ]  Tenant-level Resource quota
- [ ]  Admission controller to block certain tenant resources: node, daemonSet

## Post 06/30/2020

- [ ] Tenant-level rate limiting
- [ ] Tenant-level usage metrics/statistics
- [ ]  cross-tenant access