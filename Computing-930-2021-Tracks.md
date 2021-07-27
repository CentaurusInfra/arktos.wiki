# Goals
1. Burst scheduling support
    - QPS 40 per 10K cluster
    - 1TP/1RP QPS >= 40
    - 50K cluster QPS 200: 5TP/5RP, 3TP/4RP possible < 200
1. Minimal management cost for 50K cluster
    - Number of TP <= 5, number of RP <= 5
1. Daemonset handling in RP
    - System tenant only
    - Multi-tenancy daemonset out of scope
1. System partition pod handling raw design

# Current status
## Release 0.8
1. 5TP/5RP 50K cluster 20 QPS, pod start up latency <= 6s (p99)

## Current Work in Progress (7/26)
1. Burst scheduling support
    1. 1TP/1PR 15K cluster 100 QPS - 7/8, pod start up latency > 5s, p99 > 20s
    1. API server performance: log, code analysis - Yunwen, YingH
        1. Kubelet container died - Yunwen
        1. Pod creation event diff in 1.18&arktos audit log - YingH (Parking)
            1. 1.18.5 behave the same as arktos in local cluster up
            1. 1.18.5 uses v1 for event in kube up, no audit log
            1. Arktos use v1beta1 for event in kube up (same as local cluster up)
        1. Fix user agent of event client - PR 1120 https://github.com/CentaurusInfra/arktos/pull/1120
            1. Has some issue with pod deletion - Hongwei is working on it
        1. Node controller has expensive list pods - PR adopted and tested - YingH
    1. API server 1.18 improvement - YingH, Yunwen
        1. Kubelet - big improvement on schedule_to_run - Yunwen
        1. Api server pod watch improvement related - YingH
    1. Scan all K8s performance improvment - Carl
        1. Current focus on watch improvement
    1. K8s 15K - 20K QPS100 density test for 1.18.5 & 1.21 - Hongwei
        1. Enable promethus for 1.18 & 1.21 test run
        1. Automatically collect profiling data for 1.18&1.21 (10-15 min per QPS 100)
        1. Change Arktos profiling collection to 10-15 min interval (reduce from 30 min)
    1. Preserve historical promethus data - Hongwei
1. Minimal management cost for 50K cluster
    1. Start cluster in parallel
        1. Start TP/RP in parallel - needs a lot of work, does not have significant improvement - on hold
1. Daemonset handling in RP
    1. Implementation - TBD
1. Allow new node join RP - manually set up full arktos scale out cluster - Carl
    1. Add new node into scale up cluster, update manual
    1. Add new node into scale out cluster, update manual
1. Security alert
    1. [Issue 1126](https://github.com/CentaurusInfra/arktos/issues/1126) - github dependabot alerts

## Completed Task
1. Burst scheduling support
    1. 1TP/1RP 10K cluster 100 QPS - 6/21, pod start up latency <= 3s (p99)
    1. 1TP/1RP 15K cluster 100 QPS - 6/22, pod start up latency > 5s, p99 > 21s
    1. 6/28 - v0.8 +  ETCD 3.4.3 + api server improvement on cache
    1. 6/29 - 6/28 + remove list partition lock [PR 1111](https://github.com/CentaurusInfra/arktos/pull/1111)
    1. 6/30 - 6/28 + api server endpoints handler field manager reduces etcd writes
    1. 1.18.5 15K cluster 100 QPS (1 API server, 1 ETCD) - 7/1, pod start up latency 1.41s, 2.17s, 5.25s
        1. Diff between pod_start_up and run_to_watch is whole seconds: 0s (9192), 1s(4961), 2s(449), 3s(211), 4s, 5s(34)
    1. 1.21 15K cluster 100 QPS - 7/15, pod start up latency 1.54s, 2.6s1, 5.65s
    1. 1.21 20K cluster 100 QPS - 7/16. Scheduler restarted multiple times due to leader election lost
    1. Set up Promethus for k8s 1.18.5 & 1.21 (7/12)
1. Minimal management cost for 50K cluster
    1. Start TP in parallel, start RP in parallel - Done 7/8 [PR 1113](https://github.com/CentaurusInfra/arktos/pull/1113)
1. Daemonset handling in RP
    1. Design - Hongwei (Done 7/6)

