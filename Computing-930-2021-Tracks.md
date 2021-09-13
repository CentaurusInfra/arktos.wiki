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

## Current Work in Progress (9/13)
1. Burst scheduling support & minimal management cost for 50K cluster
    1. 1TP/1RP maximal nodes
        1. 1TP/1RP 25K cluster 100 QPS - 8/26, pod start up latency p50 1.8s, p90 2.7s, p99 5.0s (reduced list/watch pods in perf test)
        1. 1TP/1RP 25K cluster 100 QPS - 9/1, pod start up latency p50 1.8s, p90 2.7s, p99 4.9s (using event receiving time as watch time in perf test)
        1. 1TP/1RP 25K cluster 100 QPS - 9/8, pod start up latency p50 1.8s, p90 2.6s, p99 4.5s (index pod by label selector in perf test)
    1. 2TP/2RP 50K node
        1. 100*2 QPS - 8/17 (Could be incorrect as misconfiguration caused watchers number are much less than usually)
            1. TP1: p50 1.87s, p90 2.74s, p99 6.59s
            1. TP2: p50 1.87s, p90 2.73s, p99 6.29s
        1. 100*2 QPS - 9/2
            1. TP1: p50 1.87s, p90 2.90s, p99 9.14s
            1. TP2: p50 1.87s, p90 2.84s, p99 8.27s
        1. 100*2 QPS - 9/9
            1. TP1: p50 1.83s, p90 2.81s, p99 9.89s
            1. TP2: p50 1.85s, p90 2.80s, p99 9.01s
    1. 50K cluster tp99 improvement thoughts
        1. API server watcher indexer (increased # of watchers seems reduce tp 99 performance) - YingH - no need
        1. API server field selector indexer (kubelet uses fieldSelector as node name) - YingH - no need
        1. Reduce # of secret watcher - Yunwen
        1. Increase pod cache size - YingH [PR 1175](https://github.com/CentaurusInfra/arktos/pull/1175)
        1. Send fake bookmark event to client to reduce size of initEvents - YingH [PR 1179](https://github.com/CentaurusInfra/arktos/pull/1179)
1. Allow new node join RP - manually set up full arktos scale out cluster - Carl
    1. Add new node into scale up cluster, update manual - DONE
    1. Add new node into scale out cluster, update manual - TBD
1. Service support in arktos - Hongwei/Carl
    1. Implemented components, need to enable & verify (WIP)
        1. kubernetes service entries: have to be network specific, instead of kubernetes global (done)
        1. kube-dns (in kube-system namespace) service entries: have to be network specific; each network should have its own deployment (done)
        1. Make flannel working in arktos
            1. Scale up (done)
            1. Scale out (WIP)
        1. Start dns pods in arktos
            1. Scale up (done)
            1. Scale out (WIP)
        1. Arktos network controller: whenever a teannt is created, the default network object should be created automatically, plus its kubernetes and kube-dns service entry; for flat type network, it should also take care of kube-dns deployment.
    1. kubelet: when initializing pod sandbox, should provision /etc/resolv.conf with proper kube-dns_{network} service IP
    1. Make Kube proxy aware multi-tenancy
    1. Simple on/off feature gate(s)
    1. Containerize network controller
    1. Data entry in Prometheus (and solve previous 404 issue)
1. Security alert (TBD)
    1. [Issue 1126](https://github.com/CentaurusInfra/arktos/issues/1126) - github dependabot alerts
        1. github.com/gorilla/websocket to v1.4.1: code/PR ready: https://github.com/CentaurusInfra/arktos/pull/1127 - (DONE - Sonya)
        2. containerd to v1.4.8: As dependency, k8s.io/utils upgrade is necessary; tracked by issue https://github.com/CentaurusInfra/arktos/issues/924 
        3. runc to v1.0.0-rc95: As dependency, k8s.io/utils upgrade is necessary; tracked by issue https://github.com/CentaurusInfra/arktos/issues/924
1. Scalability improvement thoughts
    1. Reduce perf test duration
        1. Increase QPS for latency pod creation - perhaps in cluster loader (saturation 20->100, latency 5->25?)
    1. Fine tuning
        1. Evaluate all list requests from clients that go to ETCD directly (on demand)

## Completed Task
1. Burst scheduling support
    1. 1TP/1RP 10K cluster 100 QPS - 6/21, pod start up latency <= 3s (p99)
    1. 1TP/1PR 15K cluster 100 QPS - 7/26, pod start up latency p50 1.8s, p90 2.6s, p99 4.2s
    1. 1TP/1PR 20K cluster 100 QPS - 7/29, pod start up latency p50 1.8s, p90 2.7s, p99 5.5s
    1. 1TP/1RP 25K cluster 100 QPS - 8/26, pod start up latency p50 1.8s, p90 2.7s, p99 5.0s
    1. 1.18.5 15K cluster 100 QPS (1 API server, 1 ETCD) - 7/1, pod start up latency 1.41s, 2.17s, 5.25s
        1. Diff between pod_start_up and run_to_watch is whole seconds: 0s (9192), 1s(4961), 2s(449), 3s(211), 4s, 5s(34)
    1. 1.21 15K cluster 100 QPS - 7/15, pod start up latency 1.54s, 2.6s1, 5.65s
    1. 1.21 20K cluster 100 QPS - 7/16. Scheduler restarted multiple times due to leader election lost
    1. 1.21 20K cluster 100 QPS - 7/22. p50 1.7s, p90 3.3s, p99 9.3s, saturation latency bad (p50 926s)
    1. Set up Promethus for k8s 1.18.5 & 1.21 (7/12)
    1. Identify 1.18 perf improvement changes
        1. Node controller has expensive list pods, switched to watch [PR 1129](https://github.com/CentaurusInfra/arktos/pull/1129), [PR 1151](https://github.com/CentaurusInfra/arktos/pull/1151) ([Issue 77733](https://github.com/kubernetes/kubernetes/issues/77733)) 
        1. Reduce cachesize for event in apiserver (https://github.com/kubernetes/kubernetes/pull/96117)
    1. Arktos perf change
        1. Reduce kubelet getting node [PR 835](https://github.com/CentaurusInfra/arktos/pull/835)
        1. Increased watch timeout from 5min mean to 30 min mean (reverted - watch cannot be longer than 10 min)
        1. Reduce list pods from perf test [PR 1163](https://github.com/CentaurusInfra/arktos/pull/1163)
        1. Add indexer to perf test [PR 1169](https://github.com/CentaurusInfra/arktos/pull/1169)
1. Bug fix
    1. Fix user agent of event client - PR 1120 https://github.com/CentaurusInfra/arktos/pull/1120
1. Minimal management cost for 50K cluster
    1. Start TP in parallel, start RP in parallel - Done 7/8 [PR 1113](https://github.com/CentaurusInfra/arktos/pull/1113)
1. Daemonset handling in RP
    1. Design - Hongwei (Done 7/6)
1. Reduce perf test duration
    1. Skip garbage collection step - (Done 8/23)

## Parking Tasks
1. Promethus support for k8s perf test
    1. Automatically preserve historical promethus data
    1. Periodically pulling profiling data automatically
1. API server performance: log, code analysis
    1. Kubelet container died - Yunwen
    1. Pod creation event diff in 1.18&arktos audit log - YingH (Parking)
        1. 1.18.5 behave the same as arktos in local cluster up
        1. 1.18.5 uses v1 for event in kube up, no audit log
        1. Arktos use v1beta1 for event in kube up (same as local cluster up)
1. Scan all K8s performance improvment - Carl - still necessary?
    1. Current focus on watch improvement
1. Daemonset handling
    1. Implementation - TBD
1. Scalability improvement thoughts
    1. Utilization of audit log (post 930)
        1. Enable apiserver audit in local dev env
        1. Auto scan audit log, summarize all request type, resources, duration, etc. (Look for existing tools)
    1. Enable api server request latency (post 930)
        1. Migrate to scalability metrics framework [PR 980](https://github.com/CentaurusInfra/arktos/pull/980)
    1. Start cluster in parallel
        1. Start TP/RP in parallel - needs a lot of work, does not have significant improvement

