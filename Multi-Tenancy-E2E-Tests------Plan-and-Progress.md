
### cluster basic functioning tests
- [X] kube-dns and virtlet are running
- [ ] kubectl commands

     **Done**: create, run, delete, cp, exec, apply, scale, patch, create job, label, autoscale, diff, cluster-info, expose

### tenant initialization & deleter tests 
- [X] system tenant is created automatically. System tenant cannot be deleted.
- [X] resources (namespaces, service accounts, clusterroles, clsuterrolebindings) created automatically at tenant initialization  
- [X] multi-tenancy namespace deleter
- [X] tenant deleter

### multi-tenancy Kubectl commands 
All the tests should be done on
- System tenant
- a regular tenant with the tenant admin context specified
- a regular tenant scope with "--tenant" option by a system tenant user


     **Done**: create, run, delete, cp, exec, apply, scale, patch, create job, label, autoscale, diff, cluster-info, expose




### controllers
- [X] deployment controller

### access control
- [ ] regular tenants can not visit resources like nodes

### CRD
- [ ] per-tenant CRD
- [ ] system forced CRD

### Protection on fixed bugs

