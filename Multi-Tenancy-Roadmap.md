# Roadmap

This section lists a brief overview of the release theme of each milestone, and the key features delivered by the milestone. 

The details of each milestone and the execution status are listed in the next section.  

| Milestone   |      Release Theme      |  Key Features |
|----------|-------------|------|
| 130 | bootstrap |tenant object; tenant field; tenant space; 
| 330 | access control & API compatibility |short path; access control; tenant controller
| 430 | CRD, network(1)|
| 530 | controllers(1), network(1)|
| 630 | controllers(2), network(2)|
| Post 630| P2 Items | Performance Isolation, tenant fairness, etc

# Details

## Milestone 01/30/2020

#### Resource Management 
- [x] Add a new API object "tenant" in system space.
- [x] Add tenantName in ObjectMeta type.
- [x] Update the key path of the resources in etcd to include tenant info. 
- [x] Generate self-links with tenant info included.
- [x] Tenant resource url resolution and access control.

#### Controllers 
- [x] Tenancy-aware scheduler
- [x] Tenancy-aware replicaSet controller
- [x] Tenancy-aware deployment controller


## Milestone 03/30/2020

#### Resource Management 
- [x] Support short path for tenant space resources in endpoint handler.
- [x] Update certificate authenticator.
- [x] Update token authenticator.
- [x] Update RBAC authorizer.
- [x] Add tenant context in kube-config.

#### Controllers
- [x] Add tenant controller

## Milestone 04/30/2020

#### Controllers 
- [x] tenancy-aware job controller

## Milestone 05/30/2020

#### Controllers 
- [x] tenancy-aware job controller

#### Network 

* Add a new API object "network" which can be in any space.
* Admission controller to block certain tenant resources: node, daemonSet.
* Admission controller: support space-level quota. 
* API Discovery: return different resource G/V/K for different tenants as they may have installed different CRDs.
* API Discovery: do not return prohibited resources like nodes or daemonSets for non-system tenants.
* API Access: validate if the specified resources G/V/K is available a given tenant.

### Controllers

* A new flat network controller.
* Modify the current network controller to VPC network controller.

### Kubelet
* Support Kata to provide container runtime isolation.
* Set pod DNS based on the network the pod is attached to. 

### Kube-proxy
* Replaced by VPC LBs. (**TBD: require more details**)

### Kubectl
* Support CRUDW of the new API resource: api/v1/tenants.

For existing resources, whether they are in system space or tenant spaces, client-go will read the target space information from kube-config file and transparently put it into URL path. So far no changes related to this are foreseen in Kubectl. 

### Client-go

* Support the tenant parameter for API calls: tenant.XXX, tenant.ALL.


**Step II: Client-Go Changes**

   This phase will Update client-go code generators to support multi-tenancy.  The new generators should add the field of tenant in the resource objects, send out multi-tenancy-aware API requests to API server, and make use of the tenant info in the response correctly. 
    
   The changes will be done to the following generator:
   
*       client-gen
*       lister-gen
*       informer-gen 

**Step III: Changes in Other Related Components**  

   1.	Multi-tenancy aware kubectl. The kubectl will be
      *	Able to create/delete/update tenants.
      *	Support operation targeted at a specific tenant or across multiple tenants.
      
   2.	Update other control plane components the control plane code for make the control plane work with multiple tenants. These components include but not limited to:
      * controller
      * scheduler
      * kubelet
      
   3. Add a new controller to monitor the lifecycle of tenants. 


### Phase 2: Performance and Usage Isolation ###

* Tenant-level Resource quota support.
* Tenant-level rate limiting
* Tenant-level usage metrics/statistics