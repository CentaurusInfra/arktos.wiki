## Goal as of 8/30/2020 ##

Cover the multi-tenancy features checked in as of 7/30/2020 with e2e tests.


### System Tenant Basic Functioning Tests
- [X] kube-dns and virtlet are running
- [ ] kubectl commands

     **Done**: create, get, describe, run, delete, cp, exec, apply, scale, patch, create job, label, autoscale, diff, cluster-info, expose

### Tenant Initialization & Deleter tests 
- [X] system tenant is created automatically. System tenant cannot be deleted.
- [X] resources (namespaces, service accounts, clusterroles, clsuterrolebindings) created automatically at tenant initialization  
- [X] multi-tenancy namespace deleter
- [X] tenant deleter

### Multi-tenancy Kubectl Commands 
All the tests should be done by
- a regular tenant with the tenant admin context specified
- a system tenant user with "--tenant" option 

Tests for verbs:
- [x] create
- [x] get
- [x] config (together verification of setup_client.sh)
- [x] describe
- [x] run
- [x] delete
- [x] cp
- [x] exec
- [x] apply
- [x] scale
- [x] patch
- [x] create job
- [x] label
- [x] autoscale
- [x] diff
- [x] cluster-info
- [x] expose
- [ ] annotate
- [ ] port-forward
- [ ] set
- [ ] edit
- [ ] rollout
- [ ] history
- [ ] taint
- [ ] logs
- [ ] attach
- [ ] replace
- [ ] wait
- [ ] api-resources
- [ ] api-versions


### Multi-Tenancy Controllers
- [X] deployment controller
- [X] replicaset controller
- [X] serviceaccount controller
- [X] token controller
- [X] endpoints controller
- [ ] job controller
- [ ] cronjob controller
- [ ] daemonset controller
- [ ] per-tenant resource quota controller
- [ ] service controller
- [ ] statefulset controller
- [ ] persistentvolume controller
- [ ] NodeLifeCycle controller

### Access Control
- [ ] regular tenants can not visit resources like nodes

### CRD
- [ ] per-tenant CRD
- [ ] system forced CRD

### Protection on fixed bugs

