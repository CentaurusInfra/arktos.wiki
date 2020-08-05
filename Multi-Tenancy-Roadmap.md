# Roadmap

This section lists a brief overview of the release theme of each milestone, and the key features delivered by the milestone. 

The details of each milestone and the execution status are listed in the next section.  

| Milestone   |      Theme & Key Features |
|----------|-------------------|
| 130 | Initial features (tenant object & tenant space) 
| 330 | Cluster Virtualization & Access Control
| 430 | Multi-tenancy controllers and CRD isolation
| 530 | Multi-tenancy networking & Multi-tenancy controllers
| 630 | Multi-tenancy networking
| Post 630| P2 Features (tenant-level rate limiting, cross-tenant access, etc)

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
- [x] Support Kata to provide OS kernel isolation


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
- [x] CRD Isolation among tenants

#### Controllers 
- [x] Tenancy-aware job controller
- [x] Tenancy-aware volume (pv/pvc) controller
- [x] Tenancy-aware scheduler & kubelet for volume control

#### Network 
- [x] New API object "network"

## Milestone 05/30/2020

#### Resource Management
- [x] Multi-tenancy CRD resource discovery
- [x] Default tenant role binding
- [x] Support tenant.All

#### Controllers 
- [x] Tenancy-aware statefulSet controller
- [x] Tenancy-aware daemonset controller
- [x] Tenancy-aware service controller
- [x] Tenancy-aware cronjob controller

#### Network
- [x] Endpoints design proposal 
- [x] Tenant controller to bootstrap default network

## Milestone 06/30/2020

- [x] Bug Bash
- [x] Stabilization Improvement

#### Resource Management
- [x] Check tenant existence during request processing 
- [x] Tenant controller: tenant deletion
- [x] Tenancy-aware resource quota controller
- [x] "--tenant" command-line option for patch and other verbs in Kubectl

#### Network
- [x] containerd changes to pass tenant & extra CNI arguments
- [x] virtlet changes to pass tenant & extra CNI arguments
- [ ] Mizar network provider can be deployed
  - [x] runtime changes for CNI integration
  - [x] Kubelet changes to wait on readiness
  - [ ] API Server changes for service IP
  - [ ] DNS changes

## 7/30/2020

- [ ] Support more verbs in Kubectl 
- [ ] E2E test for kubectl
- [ ] Define the expected behavior: node (virtual node?), daemonSet, Local PV/PV provisioner for tenant users, system CRDs(like rook) in tenant spaces


#### Network

- [x] service IPAM: external provider
- [x] service IPAM: default provider (Arktos API Server)
- [x] Endpoint of "kubernetes" read-only sharing across all tenant
- [ ] DNS alias of per-network service for "Kubernetes" and "Kube-DNS"
- [ ] Per-network DNS pod auto deployment
- [ ] Integration with Mizar network provider

## Post 07/30/2020

- [ ] Refactoring: Set objectMeta.tenant for all objects (not urgent)
- [ ] Tenant-level Resource quota
- [ ] Cross-tenant access
- [ ] Remaining controllers for multi-tenancy
- [ ] Tenant-level rate limiting
- [ ] Tenant-level usage metrics/statistics
- [ ] flat network: kube-proxy to support multi-tenancy
- [ ] Flat network: multi-tenancy kube-proxy
- [ ] Flat network: policy-based network isolation
- [ ] Arktos network operator deployment
