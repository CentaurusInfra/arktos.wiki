# Goal as of 9/30/2021
Meet 9/30/2021 release plan: 
https://github.com/CentaurusInfra/arktos/wiki/Computing-930-2021-Tracks
## Perf-tests
* scale-out: 25K/30K nodes (1TP, 1RP); 50K nodes (2TP, 2RP)
* scale-up: 10K nodes (1 apiserver)
# Perf/Scalability Test Plan：50K
## Main SLIS/SLOs
Status | SLI | SLO | 
----------| ------ | ---- |
Official | PodStartupLatency | 99th percentile per cluster <= 6s |
Official | SaturationPodStartupLatency | 99th percentile per cluster <= 10s? |
Official | SchedulingThroughput | 99th percentile per cluste >= 100? |
WIP | Latency of mutating API calls for single objects | 99th percentile per cluste <= 1s |
WIP | Latency of non-streaming read-only API calls | 99th percentile per cluste (a) <= 1s if scope=resource (b) <= 5s if scope=namespace (c) <= 30s if scope=cluster |
## Test Scenarios/Plan
### Scale-out: TP + RP
Node Num | Test Setup | Test Scope | Test Setup |  Cluster QPS/Latency pod QPS |  ETA |
----------| ------ | ---- | ---- | ---- | ---- |
500 | Kubemark Hollow-node | Density&Load | 1TP + 1RP | 100/5 | 9/22/2021
10K | Kubemark Hollow-node | Load Only? | 1TP + 1RP | 100/5 | 9/22/2021
25K | Kubemark Hollow-node | Density&Load? | 1TP + 1RP  | 150/25 | 9/24/2021
30K | Kubemark Hollow-node | Density | 1TP + 1RP  | 150/30 | 9/24/2021
50K | Kubemark Hollow-node | Density | 2TP + 2RP  | 150/25 | 9/28/2021

### Scale-up: 1apiserver
Node Num | Test Setup | Test Scope | ETA | 
----------| ------ | ---- | ---- |
500 | Kubemark Hollow-node | Density&Load | 9/22/2021
10K | Kubemark Hollow-node | Density&Load | 9/24/2021

## Test Results
https://github.com/CentaurusInfra/arktos/wiki/2021-930-Release-Tests-Results
 