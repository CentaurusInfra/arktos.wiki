# Goal as of 1/31/2021
Meet 1/31/2021 release plan: 
## E2E tests
* Multi-tenancy
* Autoscaling
* Network
* ... need check which components are ready for e2e tests
## Perf-tests
* scale-out: 10K nodes (1 TP, 1 RP)
* scale-up: 10K nodes (1 apiserver)
# E2E Test Plan
## Multi-tenancy
> ### Test Setup
> ### Test Request/Plan
## Autoscaling
> ### Test Setup
> ### Test Request/PLan
## Network
> ### Test Setup
> ### Test Request/PLan
## ...
# Perf/Scalability Test Plan：10K
## Main SLIS/SLOs
Status | SLI | SLO | 
----------| ------ | ---- |
Official | PodStartupLatency | 99th percentile per cluster-day1 <= 5s |
Official | SaturationPodStartupLatency | 99th percentile per cluster-day1 <= 5s |
Official | SchedulingThroughput | 99th percentile per cluster-day1 >= 20 |
WIP | Latency of mutating API calls for single objects | 99th percentile per cluster-day1 <= 1s |
WIP | Latency of non-streaming read-only API calls | 99th percentile per cluster-day1 (a) <= 1s if scope=resource (b) <= 5s if scope=namespace (c) <= 30s if scope=cluster |
## Test Scenarios/Plan
### Scale-out: 1TP + 1RP
Node Num | Test Setup | Test Scope | ETA | 
----------| ------ | ---- | ---- |
500 | Kubemark Hollow-node | Density&Load | 1/31/2021
10K | Kubemark Hollow-node | Density&Load | 2/5/2021

### Scale-up: 1apiserver
Node Num | Test Setup | Test Scope | ETA | 
----------| ------ | ---- | ---- |
500 | Kubemark Hollow-node | Density&Load | 1/31/2021
10K | Kubemark Hollow-node | Density&Load | 2/5/2021

## Test Results
 