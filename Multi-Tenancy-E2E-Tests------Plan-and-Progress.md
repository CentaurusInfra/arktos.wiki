
### cluster initialization
- [X] system tenant is created automatically. System tenant cannot be deleted.

### Kubectl commands 
All the tests should be done on
- System tenant
- a regular tenant with the tenant admin context specified
- a regular tenant scope with "--tenant" option by a system tenant user
- [X] get
- [X] create

### tenant controller
- [X] resources created automatically at tenant initialization

### controlles
- [X] deployment controller

### deleters
- [X] namespace deleter
- [X] tenant deleter

### access control
- [X] regular tenants can not visit resources like nodes

### CRD
- [ ] per-tenant CRD
- [ ] system forced CRD


