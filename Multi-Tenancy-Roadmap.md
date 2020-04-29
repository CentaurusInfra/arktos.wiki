# Roadmap

This section lists a brief overview of the release theme of each milestone, and the key features delivered by the milestone. 

The details of each milestone and the execution status are listed in the next section.  

| Milestone   |      Theme      |  Key Features |
|----------|-------------|------|
| 130 | bootstrap |tenant object; tenant field; tenant space; 
| 330 | access control & API compatibility (virtualization) |short path; access control; tenant controller
| 430 | CRD, network(1), controllers(1)| CRD isolation, job/volume/statefulSet controller
| 530 | controllers(2), network(2)| services
| 630 | network(3) | network controllers
| Post 630| P2 Features | tenant-level rate limiting, cross-tenant access, etc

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
- [x] Tenancy-level API resource discovery

#### Controllers
- [x] Add tenant controller

## Milestone 04/30/2020

#### Resource Management 
- [ ] CRD Isolation among tenants
- [ ] Default tenant role binding

#### Controllers 
- [x] Tenancy-aware job controller
- [ ] Tenancy-aware volume (pv/pvc) controller
- [ ] Tenancy-aware scheduler & kubelet for volume control

#### Network 
- [ ] New API object "network"

## Milestone 05/30/2020

#### Resource Management
- [ ] Multi-tenancy CRD resource discovery
- [ ] CRD integration tests

#### Controllers 
- [ ] Remaining controllers for multi-tenancy: statefulset, daemonset, resource quota, service, gc, replication

#### Network
- [ ] Service/Endpoints design proposal 
- [ ] tenant controller to bootstrap default network
- [ ] Flat network type: network controller adaption
- [ ] Flat network type: CNI adaption

## Milestone 06/30/2020
- [ ] Integration test for multi-tenancy (auth, storage & various controllers)

#### Resource Management
- [ ] Tenant-level Resource quota
- [ ] Admission controller to block certain tenant resources: node, daemonSet

#### Network
- [ ] Service/endpoints controller
- [ ] Kubernetes service & its endpoints
- [ ] DNS service & deployment
- [ ] Flat network: kube-proxy adaption

## Post 06/30/2020

- [ ] Tenant-level rate limiting
- [ ] Tenant-level usage metrics/statistics
- [ ] Cross-tenant access