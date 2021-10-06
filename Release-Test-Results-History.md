# 2021 930 Release

## [Scale-up]Common Test Setup
- build branch: master - https://github.com/CentaurusInfra/arktos
- 1 Apiserver
- 1 ETCD instance
- WCM disabled
- Perf-test tool: https://github.com/CentaurusInfra/arktos/tree/master/perf-tests/clusterloader2
- Leader-election disabled
- Insecure-port enabled
- apiserver pprof debug enabled
- Prometheus debug enabled
- Env: 
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=150 --kube-api-burst=300" KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000" KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true 
export KUBEMARK_NUM_NODES=1000 NUM_NODES=12 SCALEOUT_CLUSTER=false RUN_PREFIX=up-rel930-092021-1k
export MASTER_DISK_SIZE=500GB MASTER_ROOT_DISK_SIZE=500GB KUBE_GCE_ZONE=us-central1-b MASTER_SIZE=n1-highmem-32 NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=500GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false ETCD_QUOTA_BACKEND_BYTES=8589934592 SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=200 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true TEST_CLUSTER_LOG_LEVEL=--v=2 HOLLOW_KUBELET_TEST_LOG_LEVEL=--v=2 GCE_REGION=us-central1-b
```
- Cmd: 
```
RUN_PREFIX=up-rel930-092021-1k  PERF_LOG_DIR=/home/sonyali/logs/perf-test/gce-1000/arktos/${RUN_PREFIX} nohup perf-tests/clusterloader2/run-e2e.sh --nodes=1000 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark --report-dir=${PERF_LOG_DIR} --testconfig=testing/load/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml > ${PERF_LOG_DIR}/perf-run.log  2>&1  &
```

## [Scale-out]Common Test Setup
- build branch: master - https://github.com/CentaurusInfra/arktos
- 1 proxy
- multi RP masters
- multi TP masters
- WCM disabled
- Perf-test tool: https://github.com/CentaurusInfra/arktos/tree/master/perf-tests/clusterloader2
- Leader-election disabled
- Insecure-port enabled
- apiserver pprof debug enabled
- Prometheus debug enabled
- Env example: 
```
export KUBEMARK_NUM_NODES=15000 NUM_NODES=310 SCALEOUT_TP_COUNT=2 SCALEOUT_RP_COUNT=2 RUN_PREFIX=poc930-041621-2x2x15k

export MASTER_DISK_SIZE=1000GB MASTER_ROOT_DISK_SIZE=1000GB KUBE_GCE_ZONE=us-central1-b MASTER_SIZE=n1-highmem-96 NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=1000GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false ETCD_QUOTA_BACKEND_BYTES=8589934592 SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=200 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true TEST_CLUSTER_LOG_LEVEL=--v=2 HOLLOW_KUBELET_TEST_LOG_LEVEL=--v=2 SCALEOUT_CLUSTER=true 
```

- Perf Cmd: 
```
SCALEOUT_TEST_TENANT=arktos RUN_PREFIX=poc930-041621-2x2x15k PERF_LOG_DIR=/home/sonyali/logs/perf-test/gce-15000/arktos/${RUN_PREFIX}/${SCALEOUT_TEST_TENANT} nohup perf-tests/clusterloader2/run-e2e.sh --nodes=15000 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-proxy --report-dir=${PERF_LOG_DIR} --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml > ${PERF_LOG_DIR}/perf-run.log  2>&1  &

SCALEOUT_TEST_TENANT=zeta RUN_PREFIX=poc930-041621-2x2x15k PERF_LOG_DIR=/home/sonyali/logs/perf-test/gce-15000/arktos/${RUN_PREFIX}/${SCALEOUT_TEST_TENANT}  nohup perf-tests/clusterloader2/run-e2e.sh --nodes=15000 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-proxy --report-dir=${PERF_LOG_DIR} --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml > ${PERF_LOG_DIR}/perf-run.log  2>&1  &
```

### Scale-out: TP + RP
Node Num | Test Setup | Test Scope | Test Setup |  Cluster QPS/Latency pod QPS |  Run Status | Run Date  | Log Address
----------| ------ | ---- | ---- | ---- | ---- | ---- | ---- |
500 | Kubemark Hollow-node | Density&Load | 1TP + 1RP | 100/5 | Done | 9/20/2021 | sonyadev4: /home/sonyali/logs/perf-test/gce-500/arktos/rel930-092021-1x1x500
1K | Kubemark Hollow-node | Load Only | 1TP + 1RP | 100/5 | Done | 9/20/2021 | sonyadev4: /home/sonyali/logs/perf-test/gce-1000/arktos/rel930-092021-1x1x1k
25K | Kubemark Hollow-node | Density | 1TP + 1RP  | 120/30 | Done | 9/29/2021 |sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/rel930-092921-1x1x25k
25K | Kubemark Hollow-node | Density | 1TP + 1RP  | 120/5 | TBD |  |
50K | Kubemark Hollow-node | Density | 2TP + 2RP  | 100/25 | Done | 9/30/2021 | sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/rel930-093021-2x2x25k 

### Scale-up: 1apiserver
Node Num | Test Setup | Test Scope |   Run Status | Run Date  | Log Address 
----------| ------ | ---- | ---- | ---- | ---- |
1K | Kubemark Hollow-node | Load/Density |  Done | 9/20/2021 | sonyadev4: /home/sonyali/logs/perf-test/gce-1000/arktos/up-rel930-092021-1k

## 09/20/2021 [Scale-out][Master] 1TPx1RPx500 qps 100
- Build and commit information:  https://github.com/CentaurusInfra/arktos 
```
1c72316c4ec (HEAD, upstream/master) Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
ac9d025672d Update Etcd to 3.4.3 (#1188)
58acf5437be PR 96117 - Disable watchcache for events 1.18 (#1184)
fabe3bbf0ea Send fake bookmark event to client to reduce size of initEvents (#1183)
64e96aa9bfa (sindica/master) Reduce kubelet getting node (#835)
fb51e0eed57 Set user agent for clients when talking to api servers in the partition - fix scale out client identity (#1125)
2e83ef8b6cd Add constants to skip deleting latency pods or satuationn pods (#1159)
1561a2722b2 add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
3bf7b03f3af (origin/master, origin/HEAD) bump github.com/gorilla/websocket  to v1.4.2 to fix integer overflow vulnerability (#1127)
e270ec985d9 Use watch instead of list pods in node controller (#1129)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150”
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/experiments/disable_pvs.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-500/arktos/rel930-092021-1x1x500

- **Density** Test Result: Test finished with Status: Success


PodStartupLatency: 
```
"data": {
        "Perc50": 1796.763189,
        "Perc90": 2519.554664,
        "Perc99": 2936.530601
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1991.451085,
        "Perc90": 2918.247925,
        "Perc99": 3811.302478
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 149.8,
  "perc90": 150,
  "perc99": 200,
  "max": 200
}
```

- **Load** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1916.588401,
        "Perc90": 2614.076602,
        "Perc99": 3165.835419
      },
      "unit": "ms",
```



## 09/20/2021 [Scale-up][Master] 1k qps 100
- Build and commit information:  https://github.com/CentaurusInfra/arktos 
```
1c72316c4ec (HEAD, upstream/master) Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
ac9d025672d Update Etcd to 3.4.3 (#1188)
58acf5437be PR 96117 - Disable watchcache for events 1.18 (#1184)
fabe3bbf0ea Send fake bookmark event to client to reduce size of initEvents (#1183)
64e96aa9bfa (sindica/master) Reduce kubelet getting node (#835)
fb51e0eed57 Set user agent for clients when talking to api servers in the partition - fix scale out client identity (#1125)
2e83ef8b6cd Add constants to skip deleting latency pods or satuationn pods (#1159)
1561a2722b2 add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
3bf7b03f3af (origin/master, origin/HEAD) bump github.com/gorilla/websocket  to v1.4.2 to fix integer overflow vulnerability (#1127)
e270ec985d9 Use watch instead of list pods in node controller (#1129)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150”
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/experiments/disable_pvs.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-1000/arktos/up-rel930-092021-1k

- **Density** Test Result: Test finished with Status: Success


PodStartupLatency: 
```
"data": {
        "Perc50": 1746.712945,
        "Perc90": 2460.305625,
        "Perc99": 2866.544242
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1879.837238,
        "Perc90": 2681.480384,
        "Perc99": 3445.401847
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 149.8,
  "perc90": 151.6,
  "perc99": 199.6,
  "max": 199.6
}
```
- **Load** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 2017.372876,
        "Perc90": 2844.70221,
        "Perc99": 3746.805639
      },
      "unit": "ms",
```


## 09/20/2021 [Scale-out][Master] 1TPx1RPx1k qps 100
- Build and commit information:  https://github.com/CentaurusInfra/arktos 
```
1c72316c4ec (HEAD, upstream/master) Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
ac9d025672d Update Etcd to 3.4.3 (#1188)
58acf5437be PR 96117 - Disable watchcache for events 1.18 (#1184)
fabe3bbf0ea Send fake bookmark event to client to reduce size of initEvents (#1183)
64e96aa9bfa (sindica/master) Reduce kubelet getting node (#835)
fb51e0eed57 Set user agent for clients when talking to api servers in the partition - fix scale out client identity (#1125)
2e83ef8b6cd Add constants to skip deleting latency pods or satuationn pods (#1159)
1561a2722b2 add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
3bf7b03f3af (origin/master, origin/HEAD) bump github.com/gorilla/websocket  to v1.4.2 to fix integer overflow vulnerability (#1127)
e270ec985d9 Use watch instead of list pods in node controller (#1129)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150”
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/experiments/disable_pvs.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-1000/arktos/rel930-092021-1x1x1k

- **Load** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1907.033333,
        "Perc90": 2617.332192,
        "Perc99": 3329.851975
      },
      "unit": "ms",
```




## 09/21/2021 [Scale-out][Master] 1TPx1RPx30k qps 120/30
- Build and commit information:  https://github.com/CentaurusInfra/arktos 
```
3327b72797e (HEAD -> rel20210930-perf-0921) override tuningsets qps for 25k and 30k nodes
01fc7f2ff3e (upstream/master) Update apiserver for large-scale cluster: target-ram-mb, max_request_inflight,max_mutating_request_inflight (#1185)
1c72316c4ec Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
ac9d025672d Update Etcd to 3.4.3 (#1188)
58acf5437be PR 96117 - Disable watchcache for events 1.18 (#1184)
fabe3bbf0ea Send fake bookmark event to client to reduce size of initEvents (#1183)
64e96aa9bfa (sindica/master) Reduce kubelet getting node (#835)
fb51e0eed57 Set user agent for clients when talking to api servers in the partition - fix scale out client identity (#1125)
2e83ef8b6cd Add constants to skip deleting latency pods or satuationn pods (#1159)
1561a2722b2 add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
3bf7b03f3af (origin/master, origin/HEAD) bump github.com/gorilla/websocket  to v1.4.2 to fix integer overflow vulnerability (#1127)
e270ec985d9 Use watch instead of list pods in node controller (#1129)
b303fda3e88 (issue-1126) Updated README.md
1437e379d7d Updated README.md
459fc85571a (arktos-perf/master) Fix a bug that event client was created with wrong user agent (#1120)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=120 --kube-api-burst=200" 
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/density/30k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/ logs/perf-test/gce-30k/arktos/rel930-092121-1x1x30k

- **Density** Test Result: Test finished with Status: Fail
```
E0921 20:14:22.240119   16673 clusterloader.go:220]   Test: testing/density/config.yaml

E0921 20:14:22.240124   16673 clusterloader.go:221]   Status: Fail

E0921 20:14:22.240129   16673 clusterloader.go:223]   Errors: [namespace 7ygz6l-testns object latency-deployment-24 creation error: the server is currently unable to handle the request

namespace 7ygz6l-testns object latency-deployment-31 creation error: the server is currently unable to handle the request 
```

PodStartupLatency: 
```
"data": {
        "Perc50": 213582.848197,
        "Perc90": 1232935.677379,
        "Perc99": 1373512.405907
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2049.810256,
        "Perc90": 5748.047782,
        "Perc99": 10077.930794
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 126.2,
  "perc90": 176,
  "perc99": 213,
  "max": 330
}
```



## 09/22/2021 [Scale-out][Master] 1TPx1RPx500 qps 100/5
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/tree/rel20210930-perf-0922 
```
98a04d332c9 (HEAD -> rel20210930-perf-0922, arktos-perf/rel20210930-perf-0922) fix pod_startup_letancy unused "strings" error
685d90975fe make update
36545fb2492 porting community perftest PR 1855 Add channel for events to PodStartupLatency
ca08a7449fb community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
ac3834ffac1 Add label name indexer to pod (#1169) * Add label name indexer to pod * Add label group indexer to pod * Add namespace to LabelName indexer. Label group does not need it. * Remove excessive klog.
4dad0f0d17a Reduce perf test list all pods from API server cache
c11f4f3d99d (upstream/master) scale-up.sh: able to install flannel cni plugin (#1191)
ac410eacbae (sindica/master) scale-up.sh enables network service support by default (#1190)
8998a61c981 This PR is to fix both issue #1180 and issue #1140 after consolidating with PR1176 (#1181)
50f7a1f6f32 override tuningsets qps for 25k and 30k nodes (#1193)
01fc7f2ff3e Update apiserver for large-scale cluster: target-ram-mb, max_request_inflight,max_mutating_request_inflight (#1185)
1c72316c4ec Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
ac9d025672d Update Etcd to 3.4.3 (#1188)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150”
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/experiments/disable_pvs.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-500/arktos/rel930-092221-1x1x500

- **Density** Test Result: Test finished with Status: Success


PodStartupLatency: 
```
"data": {
        "Perc50": 1742.573995,
        "Perc90": 2538.55223,
        "Perc99": 2852.663696
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1899.762792,
        "Perc90": 2722.588321,
        "Perc99": 3542.395359
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 99.8,
  "perc90": 100.2,
  "perc99": 123.2,
  "max": 123.2
}
```


## 09/23/2021 [Scale-out][Master] 1TPx1RPx30k qps 120/30
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/tree/rel20210930-perf-0922 
```
98a04d332c9 (HEAD -> rel20210930-perf-0922, arktos-perf/rel20210930-perf-0922) fix pod_startup_letancy unused "strings" error
685d90975fe make update
36545fb2492 porting community perftest PR 1855 Add channel for events to PodStartupLatency
ca08a7449fb community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
ac3834ffac1 Add label name indexer to pod (#1169) * Add label name indexer to pod * Add label group indexer to pod * Add namespace to LabelName indexer. Label group does not need it. * Remove excessive klog.
4dad0f0d17a Reduce perf test list all pods from API server cache
c11f4f3d99d (upstream/master) scale-up.sh: able to install flannel cni plugin (#1191)
ac410eacbae (sindica/master) scale-up.sh enables network service support by default (#1190)
8998a61c981 This PR is to fix both issue #1180 and issue #1140 after consolidating with PR1176 (#1181)
50f7a1f6f32 override tuningsets qps for 25k and 30k nodes (#1193)
01fc7f2ff3e Update apiserver for large-scale cluster: target-ram-mb, max_request_inflight,max_mutating_request_inflight (#1185)
1c72316c4ec Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
ac9d025672d Update Etcd to 3.4.3 (#1188)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=120 --kube-api-burst=200"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/density/30k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-30k/arktos/rel930-092321-1x1x30k

- **Density** Test Result: Test finished with Status: Fail
```

```

PodStartupLatency: 
```
"data": {
        "Perc50": 1821.18677,
        "Perc90": 2705.852053,
        "Perc99": 6533.546393
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2005.007709,
        "Perc90": 5068.307921,
        "Perc99": 9758.550924
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 130.2,
  "perc90": 174.6,
  "perc99": 213,
  "max": 273.8
}
```



## 09/24/2021 [Scale-out][Master] 1TPx1RPx25k qps 100/25
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/tree/rel20210930-perf-0922 
```
98a04d332c9 (HEAD -> rel20210930-perf-0922, arktos-perf/rel20210930-perf-0922) fix pod_startup_letancy unused "strings" error
685d90975fe make update
36545fb2492 porting community perftest PR 1855 Add channel for events to PodStartupLatency
ca08a7449fb community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
ac3834ffac1 Add label name indexer to pod (#1169) * Add label name indexer to pod * Add label group indexer to pod * Add namespace to LabelName indexer. Label group does not need it. * Remove excessive klog.
4dad0f0d17a Reduce perf test list all pods from API server cache
c11f4f3d99d (upstream/master) scale-up.sh: able to install flannel cni plugin (#1191)
ac410eacbae (sindica/master) scale-up.sh enables network service support by default (#1190)
8998a61c981 This PR is to fix both issue #1180 and issue #1140 after consolidating with PR1176 (#1181)
50f7a1f6f32 override tuningsets qps for 25k and 30k nodes (#1193)
01fc7f2ff3e Update apiserver for large-scale cluster: target-ram-mb, max_request_inflight,max_mutating_request_inflight (#1185)
1c72316c4ec Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
ac9d025672d Update Etcd to 3.4.3 (#1188)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/rel930-092421-1x1x25k

- **Density** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1805.750648,
        "Perc90": 2636.656984,
        "Perc99": 5409.89151
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1885.344195,
        "Perc90": 2947.220337,
        "Perc99": 7390.580549
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 108,
  "perc90": 129.2,
  "perc99": 201.2,
  "max": 254
}
```



## 09/24/2021 [Scale-out][Master] 2TPx2RPx25k qps 100/25
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/tree/rel20210930-perf-0922 
```
98a04d332c9 (HEAD -> rel20210930-perf-0922, arktos-perf/rel20210930-perf-0922) fix pod_startup_letancy unused "strings" error
685d90975fe make update
36545fb2492 porting community perftest PR 1855 Add channel for events to PodStartupLatency
ca08a7449fb community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
ac3834ffac1 Add label name indexer to pod (#1169) * Add label name indexer to pod * Add label group indexer to pod * Add namespace to LabelName indexer. Label group does not need it. * Remove excessive klog.
4dad0f0d17a Reduce perf test list all pods from API server cache
c11f4f3d99d (upstream/master) scale-up.sh: able to install flannel cni plugin (#1191)
ac410eacbae (sindica/master) scale-up.sh enables network service support by default (#1190)
8998a61c981 This PR is to fix both issue #1180 and issue #1140 after consolidating with PR1176 (#1181)
50f7a1f6f32 override tuningsets qps for 25k and 30k nodes (#1193)
01fc7f2ff3e Update apiserver for large-scale cluster: target-ram-mb, max_request_inflight,max_mutating_request_inflight (#1185)
1c72316c4ec Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
ac9d025672d Update Etcd to 3.4.3 (#1188)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/rel930-092421-2x2x25k

- **[tenant: arktos]** **Density** Test Result: Test finished with Status: Fail
```
E0925 01:16:59.726305   30540 clusterloader.go:221]   Status: Fail
E0925 01:16:59.726309   30540 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 7.330996568s expected: 6s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1823.249553,
        "Perc90": 2714.698314,
        "Perc99": 7330.996568
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2143.369185,
        "Perc90": 6338.418495,
        "Perc99": 9932.634617
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 109.2,
  "perc90": 152.8,
  "perc99": 174.2,
  "max": 213.8
}
```

- **[tenant: zeta]** **Density** Test Result: Test finished with Status: Fail
```
E0925 01:17:10.084820   22277 clusterloader.go:221]   Status: Fail
E0925 01:17:10.084825   22277 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 6.721076779s expected: 6s]
```
PodStartupLatency: 
```
"data": {
        "Perc50": 1825.484868,
        "Perc90": 2706.022757,
        "Perc99": 6721.076779
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2087.623312,
        "Perc90": 5746.690191,
        "Perc99": 9416.5884
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 106.8,
  "perc90": 146,
  "perc99": 160.4,
  "max": 188
}
```



## 09/28/2021 [Scale-out][Master] 5TPx5RPx10k qps 40/10
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/tree/rel20210930-perf-0928 
```
e4e6704c5f2 (HEAD -> rel20210930-perf-0928, arktos-perf/rel20210930-perf-0928) override tuningsets qps for 10k nodes
cc31e3185ab add 5 minutes delay before cleanup resources
98a04d332c9 (arktos-perf/rel20210930-perf-0922, rel20210930-perf-0922) fix pod_startup_letancy unused "strings" error
685d90975fe make update
36545fb2492 porting community perftest PR 1855 Add channel for events to PodStartupLatency
ca08a7449fb community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
ac3834ffac1 Add label name indexer to pod (#1169) * Add label name indexer to pod * Add label group indexer to pod * Add namespace to LabelName indexer. Label group does not need it. * Remove excessive klog.
4dad0f0d17a Reduce perf test list all pods from API server cache
c11f4f3d99d (upstream/master) scale-up.sh: able to install flannel cni plugin (#1191)
ac410eacbae (sindica/master) scale-up.sh enables network service support by default (#1190)
8998a61c981 This PR is to fix both issue #1180 and issue #1140 after consolidating with PR1176 (#1181)
50f7a1f6f32 override tuningsets qps for 25k and 30k nodes (#1193)
01fc7f2ff3e Update apiserver for large-scale cluster: target-ram-mb, max_request_inflight,max_mutating_request_inflight (#1185)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=20000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/density/10k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/rel930-092821-5x5x10k

- **[tenant: arktos]** **Density** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1783.545844,
        "Perc90": 2575.56015,
        "Perc99": 3706.2158
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1831.457888,
        "Perc90": 2656.820495,
        "Perc99": 4764.407715
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 40.8,
  "perc90": 42,
  "perc99": 62,
  "max": 87.4
}
```

- **[tenant: henry]** **Density** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1779.164613,
        "Perc90": 2561.70658,
        "Perc99": 3561.550662
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1821.950129,
        "Perc90": 2625.102818,
        "Perc99": 4322.774619
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 40.8,
  "perc90": 42,
  "perc99": 60.2,
  "max": 79.8
}
```

- **[tenant: monkey]** **Density** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1787.89895,
        "Perc90": 2593.766248,
        "Perc99": 3598.147676
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1828.158322,
        "Perc90": 2629.762158,
        "Perc99": 4328.23072
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 40.8,
  "perc90": 41.8,
  "perc99": 58,
  "max": 81.6
}

```

- **[tenant: rocket]** **Density** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
 "data": {
        "Perc50": 1773.25844,
        "Perc90": 2574.628331,
        "Perc99": 3689.011339
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1827.429133,
        "Perc90": 2632.549855,
        "Perc99": 4391.774741
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 40.8,
  "perc90": 42.2,
  "perc99": 60.2,
  "max": 77.8
}

```

- **[tenant: zeta]** **Density** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1774.708555,
        "Perc90": 2570.66565,
        "Perc99": 3644.615424
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1818.634157,
        "Perc90": 2633.540978,
        "Perc99": 4581.189088
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 40.8,
  "perc90": 42,
  "perc99": 58.2,
  "max": 92.6
}
```




## 09/29/2021 [Scale-out][Master] 1TPx1RPx25k qps 100/25
- Build and commit information:  https://github.com/CentaurusInfra/arktos 
```
f1dc34945ea (HEAD, upstream/master) use available resolv.conf for ubuntu 16.04; fall back the dns upstream to 8.8.8.8 if not specified (#1203)
bb5f56407c3 arktos-up-scale-out-poc.sh to start 2x2 scale-out cluster with service support enabled (#1199)
514015dd625 Perf test reduce listpods (#1187)
af9c041c4b0 bug fix: provide resolv.conf if the default is unavailable (#1197)
3ef8cfd5726 Issue#1189: changes in arktos-up-scale-out-poc.sh for automation of local dev 1X1 scale-out setup (#1198)
c11f4f3d99d scale-up.sh: able to install flannel cni plugin (#1191)
ac410eacbae (sindica/master) scale-up.sh enables network service support by default (#1190)
8998a61c981 This PR is to fix both issue #1180 and issue #1140 after consolidating with PR1176 (#1181)
50f7a1f6f32 override tuningsets qps for 25k and 30k nodes (#1193)
01fc7f2ff3e Update apiserver for large-scale cluster: target-ram-mb, max_request_inflight,max_mutating_request_inflight (#1185)
1c72316c4ec Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/density/25k_nodes/override.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/rel930-092921-1x1x25k

- **Density** Test Result: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1798.732186,
        "Perc90": 2626.513414,
        "Perc99": 4963.087193
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1887.041742,
        "Perc90": 2996.558798,
        "Perc99": 7354.826877
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 106.8,
  "perc90": 122.4,
  "perc99": 199.2,
  "max": 264.4
}
```


## 09/30/2021 [Scale-out][Master] 2TPx2RPx25k qps 100/25
- Build and commit information:  https://github.com/CentaurusInfra/arktos 
```
f1dc34945ea (HEAD, upstream/master) use available resolv.conf for ubuntu 16.04; fall back the dns upstream to 8.8.8.8 if not specified (#1203)
bb5f56407c3 arktos-up-scale-out-poc.sh to start 2x2 scale-out cluster with service support enabled (#1199)
514015dd625 Perf test reduce listpods (#1187)
af9c041c4b0 bug fix: provide resolv.conf if the default is unavailable (#1197)
3ef8cfd5726 Issue#1189: changes in arktos-up-scale-out-poc.sh for automation of local dev 1X1 scale-out setup (#1198)
c11f4f3d99d scale-up.sh: able to install flannel cni plugin (#1191)
ac410eacbae (sindica/master) scale-up.sh enables network service support by default (#1190)
8998a61c981 This PR is to fix both issue #1180 and issue #1140 after consolidating with PR1176 (#1181)
50f7a1f6f32 override tuningsets qps for 25k and 30k nodes (#1193)
01fc7f2ff3e Update apiserver for large-scale cluster: target-ram-mb, max_request_inflight,max_mutating_request_inflight (#1185)
1c72316c4ec Pick up 930 fix in role for node-impam-controller (#1186)
7cbde9ee88e arktos-network-controller introduces arg to make names of resources it creates not fully hardcoded (#1177)
b30b32f77a4 adds deployment network admission controller to enforce network label in deployment spec (#1174)
c3528796abc scale-out: kube-proxy connects to multiple TPs and arranges service/endpoint in tenant aware way  (#1172)
d34f1579605 porting changes from community issue 77733 (#1151) (#1173)
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: Deamonset is disabled by default
```
--testoverrides=./testing/density/25k_nodes/override.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/rel930-093021-2x2x25k

- **[tenant: arktos]** **Density** Test Result: Test finished with Status: Fail
```
E0930 22:32:20.731547   28074 clusterloader.go:221]   Status: Fail
E0930 22:32:20.731552   28074 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 7.325572936s expected: 6s]
```
PodStartupLatency: 
```
"data": {
        "Perc50": 1824.048533,
        "Perc90": 2733.712071,
        "Perc99": 7325.572936
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2071.647635,
        "Perc90": 5937.29161,
        "Perc99": 9757.794723
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 108,
  "perc90": 151.6,
  "perc99": 179.2,
  "max": 288
}
```

- **[tenant: zeta]** **Density** Test Result: Test finished with Status: Fail
```
E0930 22:31:50.818228   29576 clusterloader.go:221]   Status: Fail
E0930 22:31:50.818232   29576 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 7.057538988s expected: 6s]
```
PodStartupLatency: 
```
"data": {
        "Perc50": 1830.721796,
        "Perc90": 2775.881224,
        "Perc99": 7057.538988
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2038.965187,
        "Perc90": 5644.087255,
        "Perc99": 9487.229077
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 107.4,
  "perc90": 150.6,
  "perc99": 175.8,
  "max": 199.4
}
```
