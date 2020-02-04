**End-to-End Workflow**

Access control to the Kubernetes API is composed of the following three components:

1. Authentication
1. Authorization.
1. Admission.

Access control in Arktos will follow the above model. The following will discuss the changes that will happen to each of the three components to support multi-tenancy.

**Authentication**

Authentication verifies the identity of user via client certificates, bearer to kens, password, etc. Just like K8s, users are assumed to be managed by an outside, independent service. An admin distributing private keys, a user store like Keystone or Google Accounts, even a file with a list of usernames and passwords. In this regard, Kubernetes does not have objects which represent normal user accounts. Normal users cannot be added to a cluster through an API call.

Arktos will continue this model.

Yet the difference is that the user name will convey the tenant info. The user name will be in the format of [tenant_Id]:[local_user_name]. For instance, if there are a user “admin” under tenants tenant-org1 and tenant-org2, their user names will be tenant-rog1:admin and tenant-org2:admin respectively.

The format is consistent with the current user name conventions, which takes the form like “system:admin”.

This change means that each user must be under a given tenant, while a tenant can have multiple users. This is a bit different from the existing K8s.

Note that user is not an API object, which is the same as the existing k8s

There are three modes of authorization and work needs to be done to make them support multi-tenancy:

* Node Authorization: Multi-tenancy changes are necessary as the resources managed, such as pods/services/endpoints, are namespaced.

* ABAC: Multi-tenancy changes are needed as there is new attribute, “tenant”, need to be considered. However, as ABAC is in less active use of RBAC, this item will have a lower priority than RBAC.

* RBAC: The following multi-tenancy changes are needed:

  * Make changes to Role/RoleBinding so they can work with multi-tenancy namespaces.

  * Make changes to ClusterRole/ClusterRoleBinding so they can work with multi-tenancy namespaces, cluster-scope objects and also tenant-scope objects.

  * Create new API objects of TenantRole/TenantRoleBinding. A TenantRole can be used to grant the same permission as a Role. But it can also be used to grant access to.

     * Tenant-scope resources
     * Namespaced resources across multiple namespaces under the tenant

**Admission**

A lot of admission controllers have been defined in Kubernetes. Some of them are still experimental, while some others are already deprecated. The following admission controllers are identified as most critical in Arktos and multi-tenancy change will happen to them first.

* ServiceAccount

* ResourceQuota: Two levels of ResourceQuota control, tenant-scope and namespace-scope, will be supported on the existing namespace-scope objects. For example, on the quota of count/services, it needs to check a request does not violate the tenant- scope quota and the namespace- scope quota.

Besides, tenant-scope objects, which did not receive resourceQuota inspection, will be examined after the multi-tenancy change. The count of the tenant-scoped objects to be checked include the following (the list may grow as needed):

  * Namespace
  * PersistentVolume
* LimitRanger: As this admission controller is about the resource provisioning in a pod, we will make changes to make it support pods in a multi-tenancy K8s.

* NamespaceLifeCycle: Changes will be made to let the controller also check whether the tenant is in an active state.

Other than revising the existing admission controllers, a new admission controller will be created and enabled by default:

* RateLimiter: limit a tenant’s access rate to the apiserver.

**More discussion**

**When will the tenant object be created?**

In K8s, how the tenant is created is configurable, similar to the namespace behavior in K8s. It can be

1. created on the fly, namely a tenant is created when a POST request to create a resource under the tenant is received.
1. Or a tenant have to be created before any operation can be done.

It is decided by whether a related tenant lifecycle admission controller is enabled, which is configured in the API Server command line option. It is similar to how K8s control the way a namespace is created.

A special tenant, “system”, will be created automatically at cluster bootstrap.

**tenant Bootstrap and Cluster Bootstrap**

When a tenant is created, one user, [tenant_Id]:admin will be bound to the corresponding TenantRole which has admin privilege under the scope of the given tenant. The user can do anything under the tenant.

Note that it is assumed that the user account is maintained by an external service. Arktos is in charge of the binding of the user to the admin Role.

The “system” tenant is a special one, its user will be mapped to ClusterRoles, which are created at cluster bootstraps.

**cross-tenant access**

Based on the hard-multi-tenancy model, the resources of one tenant are invisible to another tenant. This is true for almost all the tenants. However, “system” could be regarded as a super-tenant, which has access to all the other tenants.

**no anonymous user**

K8s allows anonymous users to do anything in K8s. As Arktos is design for public platforms. Http requests with anonymous users will be simply rejected.

**Access Control of Other Components**

Components like scheduler/kubelet accesses API Server via Service Accounts created at cluster bootstrap. These components will continue to function in this way. These service accounts are assumed to be under the "system" tenant.# Discussion Topics
Kubernetes community seems to start to have some gauges to measure multi-tenancy from various angles, called project multi-tenant Bench Mark. Accordingly, we should evaluate our solution by these benchmark suggestions in a systematic way.

