# Goal as of 2/5/2021
Meet 2/5/2021 release plan: 
## E2E tests
* Multi-tenancy - Qian Chen
* Autoscaling - Vinay
* VM - Vinay
* ...
## Perf-tests
* scale-out: 10K nodes (1TP, 1RP); 20K nodes (2TP, 1RP)
* scale-up: 8K nodes (1 apiserver)
# E2E Test Plan
## Multi-tenancy
> ### Test Setup
> ### Test Request/Plan
## Autoscaling
> ### Test Setup
> ### Test Request/PLan
## VM
> ### Test Setup
> ### Test Request/PLan
## ...
# Perf/Scalability Test Plan：20K
## Main SLIS/SLOs
Status | SLI | SLO | 
----------| ------ | ---- |
Official | PodStartupLatency | 99th percentile per cluster-day1 <= 5s |
Official | SaturationPodStartupLatency | 99th percentile per cluster-day1 <= 5s |
Official | SchedulingThroughput | 99th percentile per cluster-day1 >= 20 |
WIP | Latency of mutating API calls for single objects | 99th percentile per cluster-day1 <= 1s |
WIP | Latency of non-streaming read-only API calls | 99th percentile per cluster-day1 (a) <= 1s if scope=resource (b) <= 5s if scope=namespace (c) <= 30s if scope=cluster |
## Test Scenarios/Plan
### Scale-out: TP + RP
Node Num | Test Setup | Test Scope | Test Setup |  ETA |
----------| ------ | ---- | ---- | ---- |
500 | Kubemark Hollow-node | Density&Load | 1TP + 1RP | 1/31/2021
10K | Kubemark Hollow-node | Density&Load | 2TP + 1RP  | 2/5/2021
10K | Kubemark Hollow-node | Density&Load | 1TP + 1RP  | 2/5/2021
20K | Kubemark Hollow-node | Density | 2TP + 1RP  | 2/5/2021

### Scale-up: 1apiserver
Node Num | Test Setup | Test Scope | ETA | 
----------| ------ | ---- | ---- |
500 | Kubemark Hollow-node | Density&Load | 1/31/2021
8K | Kubemark Hollow-node | Density&Load | 2/5/2021

## Test Results
### Scale-up
https://github.com/CentaurusInfra/arktos/wiki/020521-Release-Tests-Result---Scale-up
### Scale-out
 