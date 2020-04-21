# Overall Roadmap

This section lists a brief overview of the release theme of each milestone, and the key features delivered by the milestone. The details of each milestone and the execution status are listed in the next section.  

| Milestone   |      Release Theme      |  Key Features |
|----------|-------------|------|
| 130 | initial features |tenant object; tenant field; tenant space; 
| 330 | core features |short path; access control; tenant controller
| 430 | network design | more controllers 
| 530 | |
| 630 | |
| Beyond June| | 

# Milestone Details and Execution Status

# 01/30/2020 Milestone

* Add an additional layer in API resource url: "/tenants/{tenant}/resources"
* Support short path for tenant space resources in endpoint handler.
* Add a new API object "tenant" in system space.
* Add a new API object "network" which can be in any space.
* Admission controller to block certain tenant resources: node, daemonSet.
* Admission controller: support space-level quota. 
* Add tenantName in ObjectMeta type.
* Modify bearer authenticator to extract tenant information.
* Modify RBAC authorizer to check cross-tenant access, and skip clusterRoles not in the tenant scope.
* API Discovery: return different resource G/V/K for different tenants as they may have installed different CRDs.
* API Discovery: do not return prohibited resources like nodes or daemonSets for non-system tenants.
* API Access: validate if the specified resources G/V/K is available a given tenant.

### Scheduler
* Use tenant.ALL to list/watch all resources.
* Use tenant-specific path to update a specific resource.
* (P2) Scheduling fairness: to avoid one tenant starve all other tenants.

### Controllers
* A new tenant controller to watch tenant objects, and perform initialization and cleanup work.
* For all controllers: use tenant.ALL to list/watch all resources.
* For all controllers: compare tenancy when do resource correlation.
* For all controllers: use tenant-specific path to update a specific resource.
* (P2) For all controllers: tenancy fairness.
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
* Parse the target space from Kube-config file and uses it in all API calls if a space is not explicitly specified as API parameters.


## Execution Plan

A complete multi-tenancy support requires a lot of work. Starting from the basics, we plan to divide the work into different milestones and steps.  

### Milestone I: Basic Multi-Tenancy

This milestone can be further split several phases. 

**Step I: API Server Changes**
  
*     Define the new resource type of Tenant and expose this resource in APIServer.
*     Add the Tenant info to the ObjectMeta of resources.
*     Update the key path of the resources in etcd to include tenant info. 
*     Generate self-links with tenant info included.
*     Install new multi-tenancy aware APIs.
*     Tenant resource url resolution and access control.
    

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

*     Tenant-level Resource quota support.
*     Tenant-level rate limiting
*     Tenant-level usage metrics/statistics