
### cluster initialization
- [X] system tenant is created automatically. System tenant cannot be deleted.

### Kubectl commands 
All the tests should be done on
- System tenant
- a regular tenant with the tenant admin context specified
- a regular tenant scope with "--tenant" option by a system tenant user
- [X] get
- [X] create
- [X] run
- [X] delete
- [X] cp
- [X] exec
- [X] apply
- [X] scale
- [X] patch
- [X] create job
- [X] label
- [X] autoscale
- [X] diff
- [X] cluster-info
- [X] expose

### tenant controller
- [X] resources (namespaces, service accounts, clusterroles, clsuterrolebindings) created automatically at tenant initialization  

### controllers
- [X] deployment controller

### deleters
- [X] namespace deleter
- [X] tenant deleter

### access control
- [ ] regular tenants can not visit resources like nodes

### CRD
- [ ] per-tenant CRD
- [ ] system forced CRD

### Protection on fixed bugs

