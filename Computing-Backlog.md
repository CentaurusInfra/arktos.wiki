This page list features/issues that will be addressed in Centaurus Arktos.

# Scalabity
## Features
### Scaleout Framework
* Create Tenant requests need to go through proxy and be properly redirected to correct TP API server [#1056](https://github.com/CentaurusInfra/arktos/issues/1056)
    * ClickToCloud
* Daemonset handling in RP - 930 system tenant only, multi-tenancy daemonset out of scope
* Dynamic add/delete TP/RP - post 2021
* System partition pod handling - design 930

### Cluster size
* Scale out 
    * Overall cluster size >= 100K - post 930
    * Upper limit for 1TP/1RP cluster capacity 930
        * Verified 1TP/1RP QPS 20, 15K cluster passed density test (4/6/2021 pod start up latency p50 1.8s, p99 4.4s)
    * Minimum TP/RP combination for 50K nodes 930
* Scale up - post 930
    * Cluster size >= 10K

### Throughput 930
* W/O pod start up latency loss (<5s), improve cluster throughput
    * Release v0.8 support 100 QPS (20 per TP) with pod start up latency < 6s

### Perf test tool
* Refactor cluster up script, make cluster start up parallel, reduce cluster up time [#1036](https://github.com/CentaurusInfra/arktos/issues/1036)
    * Start proxy at the end
    * TP/RP start concurrently (TBD)
* Metrics platform migration - post 930
    * Complete migration from metrics server to Prometheus [PR #980](https://github.com/CentaurusInfra/arktos/pull/980)
    * Get correct API responsiveness data

## Issues
### Perf test tool
* perftest/cloudloader2 to support multiple TP/RP clusters in getting node resources [#1101](https://github.com/CentaurusInfra/arktos/issues/1101)
* Excessive pod start up latency in 50K density test [# 1102](https://github.com/CentaurusInfra/arktos/issues/1102)

### Unknown
* Binding error in large scale perf runs [#1089](https://github.com/CentaurusInfra/arktos/issues/1089)

### Scheduler backporting leftover (TBD)
* Arktos needs migrate CSINodeInfo to GA [#1099](https://github.com/CentaurusInfra/arktos/issues/1099)

# Runtime - post 930
## Features
* Baremetal provision
* Container encapsulate VM - refactor
* Secure Container virtualization
    * gvisor
    * Microsoft 2019 DX
    * Kata 
* Check [VM and Resource Utilization Roadmap#Post 730-2020](https://github.com/CentaurusInfra/arktos/wiki/VM-and-Resource-Utilization-Roadmap)

## Issues

# Multi Tenancy
## Features
* Support multi-tenancy network

## Issues
* Pod Affinity check should use tenant-namespace-podName to compare pods. [#1100](https://github.com/CentaurusInfra/arktos/issues/1100) (TBD)

# Network
## Features
* Mizar integration
* Alcor integration (TBD)

# Dev Tools/Script
### Issues
* Refactor arktos-up/scale-out script to share common code [#1098] (https://github.com/CentaurusInfra/arktos/issues/1098)
* hack/arktos-worker-up.sh does not get network plugin installed [#1067](https://github.com/CentaurusInfra/arktos/issues/1067)
