This page list features/issues that will be addressed in Centaurus Arktos.

# Scalabity
## Features
### Scaleout Framework
* Create Tenant requests need to go through proxy and be properly redirected to correct TP API server [#1056](https://github.com/CentaurusInfra/arktos/issues/1056)
    * Is this part of Centaurus Summer Camp project?
* Daemonset handling in RP
* Dynamic add/delete TP/RP
* System partition pod handling

### Cluster size
* Scale out 
    * Overall cluster size >= 100K
    * Upper limit for 1TP/1RP cluster capacity
        * Verified 1TP/1RP QPS 20, 15K cluster passed density test (4/6/2021 pod start up latency p50 1.8s, p99 4.4s)
    * Variation of TP/RP combination
* Scale up
    * Cluster size >= 10K

### Throughput
* W/O pod start up latency loss (<5s), improve cluster throughput
    * Release v0.8 support 100 QPS (20 per TP) with pod start up latency < 6s

### Perf test tool
* Refactor cluster up script, make cluster start up parallel, reduce cluster up time [#1036](https://github.com/CentaurusInfra/arktos/issues/1036)
    * Start proxy at the end
    * TP/RP start concurrently
* Metrics platform migration
    * Complete migration from metrics server to Prometheus [PR #980](https://github.com/CentaurusInfra/arktos/pull/980)
    * Get correct API responsiveness data

## Issues
### Perf test tool
* perftest/cloudloader2 to support multiple TP/RP clusters in getting node resources [#1101](https://github.com/CentaurusInfra/arktos/issues/1101)
* Excessive pod start up latency in 50K density test [# 1102](https://github.com/CentaurusInfra/arktos/issues/1102)

### Unknown
* Binding error in large scale perf runs [#1089](https://github.com/CentaurusInfra/arktos/issues/1089)

### Scheduler backporting leftover
* Arktos needs migrate CSINodeInfo to GA [#1099](https://github.com/CentaurusInfra/arktos/issues/1099)

# Runtime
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

## Issues
* Pod Affinity check should use tenant-namespace-podName to compare pods. [#1100](https://github.com/CentaurusInfra/arktos/issues/1100)

# Network
## Features

## Issues

# Dev Tools/Script
### Issues
* Refactor arktos-up/scale-out script to share common code [#1098] (https://github.com/CentaurusInfra/arktos/issues/1098)
* hack/arktos-worker-up.sh does not get network plugin installed [#1067](https://github.com/CentaurusInfra/arktos/issues/1067)
