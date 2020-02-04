# Existing code adoption
## Endpoints consolidation
# New features
## Multiple API servers support (IP)
**Allow create multiple client configurations, create clientset for each configuration (IP)**
**Consolidate watch data (IP)**
**API server data partition test**
**Experience support for scalability - user can set up multiple api servers & controller managers from different VMs**
## Support dynamic data partition (TBD)
What it mean? - Clients can automatically adopt api server changes w/o restart. It includes data partition changes, new api server join, api server replacement, etc.
## ETCD partitioning (TBD)
Performance test (by Sonya) recently 1/28/2020 shows API server might not be the immediate bottleneck (ETCD stopped for various reasons before we see API servers having problem)