# 2021 930 Release V0.9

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


# 2021 430 Release V0.8
## [Scale-up]Common Test Setup (specify specific test change below )
- build branch: master - https://github.com/CentaurusInfra/arktos
- 1 Apiserver
- 1 ETCD instance
- WCM disabled
- Perf-test tool: https://github.com/CentaurusInfra/arktos/tree/master/perf-tests/clusterloader2
- Leader-election disabled
- Insecure-port enabled
- apiserver pprof debug enabled
- Prometheus debug enabled
- Env: export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB KUBE_GCE_ZONE=us-west2-b MASTER_SIZE=n1-standard-32 NODE_SIZE=n1-standard-16 NUM_NODES=6 NODE_DISK_SIZE=200GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true ETCD_QUOTA_BACKEND_BYTES=8589934592 TEST_CLUSTER_LOG_LEVEL=--v=2 ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false SHARE_PARTITIONSERVER=false  LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBEMARK_NUM_NODES=500 KUBE_GCE_INSTANCE_PREFIX=release43021-500-scaleup KUBE_GCE_NETWORK=release43021-500-scaleup
- Cmd: 
GOPATH=$HOME/go nohup ./perf-tests/clusterloader2/run-e2e.sh --nodes=500 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark --report-dir=/home/sonyali/logs/perf-test/gce-500/arktos/release43021-500-scaleup --testconfig=testing/density/config.yaml --testconfig=testing/load/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml


## [Scale-out]Common Test Setup (specify specific test change below )
- build branch: master - https://github.com/CentaurusInfra/arktos
- 1 proxy
- 1 RP master
- multi TP masters
- WCM disabled
- Perf-test tool: https://github.com/CentaurusInfra/arktos/tree/master/perf-tests/clusterloader2
- Leader-election disabled
- Insecure-port enabled
- apiserver pprof debug enabled
- Prometheus debug enabled
- Env: 

export RUN_PREFIX=[descriptive_name_for_each_run]

export KUBEMARK_NUM_NODES=10000 NUM_NODES=110 SCALEOUT_TP_COUNT=1 # for 1-TP run only

export KUBEMARK_NUM_NODES=20000 NUM_NODES=210 SCALEOUT_TP_COUNT=2 # for 2-TP run only

export MASTER_DISK_SIZE=1000GB MASTER_ROOT_DISK_SIZE=1000GB KUBE_GCE_ZONE=us-west2-b MASTER_SIZE=n1-highmem-96 NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=1000GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false ETCD_QUOTA_BACKEND_BYTES=8589934592 SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true TEST_CLUSTER_LOG_LEVEL=--v=2 HOLLOW_KUBELET_TEST_LOG_LEVEL=--v=2 SCALEOUT_CLUSTER=true 

- Cmd: 
SCALEOUT_TEST_TENANT=[test_tenant_name] GOPATH=$HOME/go nohup ./perf-tests/clusterloader2/run-e2e.sh --nodes=10000 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-proxy --report-dir=/home/sonyali/logs/perf-test/gce-10000/arktos/release020321-10kx1 --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml

## 02/26/2021 [Scale-up] 500 Nodes
- Build and commit information:
```
32849a616d5 (HEAD, upstream/master) Promote admissionreview to v1 (#998)
103eaa9e749 Scheduler to connect to RP directly via separated client (#991)
2a8a5a5b5e7 fix kubelet permission issue in kube-up (#996)
08b0449c661 Promote admission webhook API to v1 (#981)
15e3e1e71fe (master, kubeletfailedregisternodes) add hack/arktos_cherrypick.sh to ensure cherrypick comments added when cherrypick from kubernetes (#990)
b0500d6dddb fix issue 655 (#992)
d11162827dc Consistent etcd key path (#989)
e679af091ff Use HTTPS as etcd-apiserver protocol when mTLS is enabled (#987)
3ade1409039 Use secure communication for client <--> proxy communication, cleanup unnecessary config files (#986)
1ffad5ca6a0 Read Arktos version from file instead of environment variable (#985)
b1b051adfdd Fix GCE deployment and arktos-up to correctly enable Vertical Scaling feature (#979)
54bb67006c9 Show more detailed message for file-updated-check (#984)
21c6205b999 Openapi addimportalias (#965)
...
```
- Test Result-density
 
500 nodes density run for scale-up just finished with success.

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1759.344331,
        "Perc90": 2539.691277,
        "Perc99": 2918.998883
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SaturationPodStartupLatency
```
{
      "data": {
        "Perc50": 1799.772371,
        "Perc90": 2496.840937,
        "Perc99": 2907.065999
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SchedulingThroughput:
```
{
  "perc50": 20,
  "perc90": 20,
  "perc99": 20.2,
  "max": 23.4
}
```
- Test Result-load

Load testing finished with success

- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/022621-rel430-500-up.

## 02/26/2021 [Scale-out] 500 Nodes * 2TP
- Build and commit information:
```
32849a616d5 (HEAD, upstream/master) Promote admissionreview to v1 (#998)
103eaa9e749 Scheduler to connect to RP directly via separated client (#991)
2a8a5a5b5e7 fix kubelet permission issue in kube-up (#996)
08b0449c661 Promote admission webhook API to v1 (#981)
15e3e1e71fe (master, kubeletfailedregisternodes) add hack/arktos_cherrypick.sh to ensure cherrypick comments added when cherrypick from kubernetes (#990)
b0500d6dddb fix issue 655 (#992)
d11162827dc Consistent etcd key path (#989)
e679af091ff Use HTTPS as etcd-apiserver protocol when mTLS is enabled (#987)
3ade1409039 Use secure communication for client <--> proxy communication, cleanup unnecessary config files (#986)
1ffad5ca6a0 Read Arktos version from file instead of environment variable (#985)
b1b051adfdd Fix GCE deployment and arktos-up to correctly enable Vertical Scaling feature (#979)
54bb67006c9 Show more detailed message for file-updated-check (#984)
21c6205b999 Openapi addimportalias (#965)
...
```
- Test Result-density
 
For TP1: 500 nodes density run finished with success.
For TP2: 500 nodes density run finished with success.

- Test Result-load

For TP1: 500 nodes load run finished with success.
For TP2: 500 nodes load run finished with error: failed with total 10 DaemonSets timeout.
```
E0227 04:01:12.283559   12850 clusterloader.go:213] Test Finished
E0227 04:01:12.283566   12850 clusterloader.go:214]   Test: testing/load/config.yaml
E0227 04:01:12.283571   12850 clusterloader.go:215]   Status: Fail
E0227 04:01:12.283576   12850 clusterloader.go:217]   Errors: [measurement call WaitForControlledPodsRunning - WaitForRunningDaemonSets error: 5 objects timed out: DaemonSets: zeta/iggvn7-testns/daemonset-0, zeta/0gzkyn-testns/daemonset-0, zeta/fcac84-testns/daemonset-0, zeta/b289mk-testns/daemonset-0, zeta/thn07g-testns/daemonset-0
measurement call WaitForControlledPodsRunning - WaitForRunningDaemonSets error: 5 objects timed out: DaemonSets: zeta/thn07g-testns/daemonset-0, zeta/iggvn7-testns/daemonset-0, zeta/0gzkyn-testns/daemonset-0, zeta/fcac84-testns/daemonset-0, zeta/b289mk-testns/daemonset-0]
E0227 04:01:12.283583   12850 clusterloader.go:219] --------------------------------------------------------------------------------
```

- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/rel022621-2x500.

- Addtional issues: The static pods on TP master nodes were recycled after the cluster is set.
```
sonyali@sonya-uswest2:~/go/src/k8s.io/arktos$ ./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-2 get pods -AT
TENANT   NAMESPACE     NAME                                                           HASHKEY               READY   STATUS    RESTARTS   AGE
system   kube-system   etcd-empty-dir-cleanup-rel022621-2x500-kubemark-tp-2-master    7073766536574742017   0/1     Pending   0          3s
system   kube-system   etcd-server-events-rel022621-2x500-kubemark-tp-2-master        2193143945917778344   0/1     Pending   0          5s
system   kube-system   etcd-server-rel022621-2x500-kubemark-tp-2-master               4864258539134919778   0/1     Pending   0          5s
system   kube-system   kube-addon-manager-rel022621-2x500-kubemark-tp-2-master        8749298084066034443   0/1     Pending   0          2s
system   kube-system   kube-apiserver-rel022621-2x500-kubemark-tp-2-master            346164495081931563    0/1     Pending   0          5s
system   kube-system   kube-controller-manager-rel022621-2x500-kubemark-tp-2-master   4341219673784413759   0/1     Pending   0          5s
system   kube-system   kube-scheduler-rel022621-2x500-kubemark-tp-2-master            339307273191752828    0/1     Pending   0          5s
system   kube-system   kubernetes-dashboard-57d4548978-b5mx6                          312684500175403707    1/1     Running   9          30m
system   kube-system   metadata-proxy-v0.1-gxmv4                                      6811363807074255224   0/2     Pending   0          27m
sonyali@sonya-uswest2:~/go/src/k8s.io/arktos$ ./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-proxy get pods -AT
TENANT   NAMESPACE     NAME                                                           HASHKEY               READY   STATUS    RESTARTS   AGE
system   kube-system   etcd-empty-dir-cleanup-rel022621-2x500-kubemark-tp-1-master    7073766536574742017   1/1     Running   0          11s
system   kube-system   etcd-server-events-rel022621-2x500-kubemark-tp-1-master        6449754804471478084   1/1     Running   0          13s
system   kube-system   etcd-server-rel022621-2x500-kubemark-tp-1-master               3912826831973656951   1/1     Running   0          13s
system   kube-system   kube-addon-manager-rel022621-2x500-kubemark-tp-1-master        8749298084066034443   1/1     Running   0          11s
system   kube-system   kube-apiserver-rel022621-2x500-kubemark-tp-1-master            2555674615027077171   1/1     Running   0          13s
system   kube-system   kube-controller-manager-rel022621-2x500-kubemark-tp-1-master   746976220035741203    1/1     Running   0          11s
system   kube-system   kube-scheduler-rel022621-2x500-kubemark-tp-1-master            339307273191752828    1/1     Running   1          10s
system   kube-system   kubernetes-dashboard-57d4548978-7mqb4                          9156635557236258716   0/1     Pending   0          35m
system   kube-system   metadata-proxy-v0.1-dbq6w                                      8020703965770946384   0/2     Pending   0          28m
sonyali@sonya-uswest2:~/go/src/k8s.io/arktos$ ./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 get pods -AT
TENANT   NAMESPACE     NAME                                                           HASHKEY               READY   STATUS    RESTARTS   AGE
system   kube-system   etcd-empty-dir-cleanup-rel022621-2x500-kubemark-tp-1-master    7073766536574742017   0/1     Pending   0          0s
system   kube-system   etcd-server-events-rel022621-2x500-kubemark-tp-1-master        6449754804471478084   1/1     Running   0          18s
system   kube-system   etcd-server-rel022621-2x500-kubemark-tp-1-master               3912826831973656951   1/1     Running   0          17s
system   kube-system   kube-addon-manager-rel022621-2x500-kubemark-tp-1-master        8749298084066034443   1/1     Running   0          16s
system   kube-system   kube-apiserver-rel022621-2x500-kubemark-tp-1-master            2555674615027077171   1/1     Running   0          17s
system   kube-system   kube-controller-manager-rel022621-2x500-kubemark-tp-1-master   746976220035741203    1/1     Running   0          16s
system   kube-system   kube-scheduler-rel022621-2x500-kubemark-tp-1-master            339307273191752828    1/1     Running   1          17s
system   kube-system   kubernetes-dashboard-57d4548978-7mqb4                          9156635557236258716   0/1     Pending   0          36m
system   kube-system   metadata-proxy-v0.1-dbq6w                                      8020703965770946384   0/2     Pending   0          28m

```

## 03/09/2021 [Scale-out] 500 Nodes * 1TP
- Build and commit information:
```
088f56cd93f (HEAD, upstream/master) Promote CRD to v1 (#1004)
32849a616d5 Promote admissionreview to v1 (#998)
103eaa9e749 Scheduler to connect to RP directly via separated client (#991)
2a8a5a5b5e7 fix kubelet permission issue in kube-up (#996)
08b0449c661 Promote admission webhook API to v1 (#981)
15e3e1e71fe (master, kubeletfailedregisternodes) add hack/arktos_cherrypick.sh to ensure cherrypick comments added when cherrypick from kubernetes (#990)
...
```
- Test Result-density
 
For TP1: 500 nodes density run finished with success.

- Test Result-load

For TP1: 500 nodes load run finished with success.

- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/scaleout-0309-500-1tp.


## 03/09/2021 [Scale-out][ETCD3.4.3] 500 Nodes * 1TP
- Build and commit information:
```
5e767647f9b (HEAD -> upstream-master-etcd343, origin/upstream-master-etcd343) fix ETCD pprof collect error after enable TLS for ETCD
1aa1439a177 ETCD3.4.3
088f56cd93f (upstream/master) Promote CRD to v1 (#1004)
32849a616d5 Promote admissionreview to v1 (#998)
103eaa9e749 Scheduler to connect to RP directly via separated client (#991)
2a8a5a5b5e7 fix kubelet permission issue in kube-up (#996)
08b0449c661 Promote admission webhook API to v1 (#981)
15e3e1e71fe (master, kubeletfailedregisternodes) add hack/arktos_cherrypick.sh to ensure cherrypick comments added when cherrypick from kubernetes (#990)
b0500d6dddb fix issue 655 (#992)
d11162827dc Consistent etcd key path (#989)
...
```
- Test Result-density
 
For TP1: 500 nodes density run finished with success.

- Test Result-load

For TP1: 500 nodes load run finished with success.

- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/etcd343-0309-500-1tp.

## 03/10/2021 [Scale-out][ETCD3.4.3] 10000 Nodes * 1TP
- Build and commit information:
```
5e767647f9b (HEAD -> upstream-master-etcd343, origin/upstream-master-etcd343) fix ETCD pprof collect error after enable TLS for ETCD
1aa1439a177 ETCD3.4.3
088f56cd93f (upstream/master) Promote CRD to v1 (#1004)
32849a616d5 Promote admissionreview to v1 (#998)
103eaa9e749 Scheduler to connect to RP directly via separated client (#991)
2a8a5a5b5e7 fix kubelet permission issue in kube-up (#996)
08b0449c661 Promote admission webhook API to v1 (#981)
15e3e1e71fe (master, kubeletfailedregisternodes) add hack/arktos_cherrypick.sh to ensure cherrypick comments added when cherrypick from kubernetes (#990)
b0500d6dddb fix issue 655 (#992)
d11162827dc Consistent etcd key path (#989)
...
```
- Test Result-density
 
Perf-test for 10K nodes has be brought to a halt after 6 hrs.

- Logs can be found under GCP project: workload-controller-manager on sonyadev4: //home/sonyali/logs/perf-test/gce-10000/arktos/etcd343-0310-1x10k.

- Analysis:
> perf-test logs stopped at 08:55, kube-apiserver.log
```
I0311 08:45:19.209451       1 cacher.go:1361] processing 6702 initEvents of *core.Pod took 5.38510514s
I0311 08:45:19.230388       1 cacher.go:1361] processing 40252 initEvents of *core.Pod took 5.431880528s
I0311 08:45:19.259229       1 cacher.go:1361] processing 27983 initEvents of *core.Pod took 5.429197404s
I0311 08:45:19.343455       1 cacher.go:1361] processing 91984 initEvents of *core.Pod took 5.521229227s
E0311 08:59:01.358287       1 watcher.go:299] watch chan error: etcdserver: mvcc: required revision has been compacted
I0311 08:59:12.846037       1 cacher.go:1225] Forcing watcher close due to unresponsiveness: *core.Pod
E0311 09:12:20.605704       1 watcher.go:299] watch chan error: etcdserver: mvcc: required revision has been compacted
```
> ETCD objects count for pods incorrect, only has pods# ~= 9
```
0.7 release run:
2/3 10K*1 Load test - pods 300K
2/4 10K*1 Density test - pods 310K (this is slightly higher than expected)
2/4 10K*2 Density test - pods 308K (slightly higher than expected)
```

## 03/16/2021 [Scale-out][ETCD3.4.3] 10000 Nodes * 1TP
- Build and commit information:
```
5f2a693 Fix issue 1023 (#1027)
5e76764 fix ETCD pprof collect error after enable TLS for ETCD
1aa1439 ETCD3.4.3
088f56c Promote CRD to v1 (#1004)
32849a6 Promote admissionreview to v1 (#998)
103eaa9 Scheduler to connect to RP directly via separated client (#991)
2a8a5a5 fix kubelet permission issue in kube-up (#996)
08b0449 Promote admission webhook API to v1 (#981)
15e3e1e add hack/arktos_cherrypick.sh to ensure cherrypick comments added when cherrypick from kubernetes (#990)
b0500d6 fix issue 655 (#992)
d111628 Consistent etcd key path (#989)
...
```
- Test Result-density
 
Perf-test for 10K nodes has be brought to a halt around 7 hrs.

- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/etcd343-0316-1x10k.

- Analysis:
> perf-test/clusterloader2 crashed and process was gone.

> cluster in good status, and still working, except kube-apiserver has these error:
```
E0317 04:16:21.753368       1 status.go:71] apiserver received an error that is not an metav1.Status: &errors.errorString{s:"context canceled"}
E0317 04:18:26.337387       1 status.go:71] apiserver received an error that is not an metav1.Status: &errors.errorString{s:"context canceled"}
E0317 04:19:05.159390       1 status.go:71] apiserver received an error that is not an metav1.Status: &errors.errorString{s:"context canceled"}
E0317 04:35:48.480247       1 watcher.go:299] watch chan error: etcdserver: mvcc: required revision has been compacted
I0317 04:38:20.233026       1 cacher.go:1361] processing 50935 initEvents of *core.Pod took 5.446604381s
I0317 04:38:20.233457       1 cacher.go:1361] processing 36378 initEvents of *core.Pod took 5.248161827s
I0317 04:38:20.275480       1 cacher.go:1361] processing 60598 initEvents of *core.Pod took 5.489824129s
I0317 04:38:20.285008       1 cacher.go:1361] processing 49714 initEvents of *core.Pod took 5.3010773s
I0317 04:38:20.348197       1 cacher.go:1361] processing 111588 initEvents of *core.Pod took 5.362539327s
E0317 04:51:51.892248       1 watcher.go:299] watch chan error: etcdserver: mvcc: required revision has been compacted
I0317 05:03:52.190169       1 log.go:172] http: TLS handshake error from 65.49.20.68:42218: tls: client offered only unsupported versions: [300]
I0317 05:04:20.871778       1 log.go:172] http: TLS handshake error from 65.49.20.68:35230: tls: no cipher suite supported by both client and server
I0317 05:08:16.185496       1 log.go:172] http: TLS handshake error from 65.49.20.68:51730: read tcp 10.40.3.242:443->65.49.20.68:51730: read: connection reset by peer
I0317 05:08:16.288591       1 log.go:172] http: TLS handshake error from 65.49.20.68:53448: read tcp 10.40.3.242:443->65.49.20.68:53448: read: connection reset by peer
I0317 05:08:16.391827       1 log.go:172] http: TLS handshake error from 65.49.20.68:55038: read tcp 10.40.3.242:443->65.49.20.68:55038: read: connection reset by peer
I0317 05:08:16.494810       1 log.go:172] http: TLS handshake error from 65.49.20.68:56744: read tcp 10.40.3.242:443->65.49.20.68:56744: read: connection reset by peer
I0317 05:08:16.597974       1 log.go:172] http: TLS handshake error from 65.49.20.68:58380: read tcp 10.40.3.242:443->65.49.20.68:58380: read: connection reset by peer
I0317 05:08:16.648306       1 log.go:172] http: TLS handshake error from 65.49.20.68:60008: tls: client offered only unsupported versions: [302 301 300]
I0317 05:08:16.802678       1 log.go:172] http: TLS handshake error from 65.49.20.68:33462: read tcp 10.40.3.242:443->65.49.20.68:33462: read: connection reset by peer
I0317 05:08:16.905747       1 log.go:172] http: TLS handshake error from 65.49.20.68:35118: read tcp 10.40.3.242:443->65.49.20.68:35118: read: connection reset by peer
I0317 05:08:17.008839       1 log.go:172] http: TLS handshake error from 65.49.20.68:36818: read tcp 10.40.3.242:443->65.49.20.68:36818: read: connection reset by peer
I0317 05:08:17.112111       1 log.go:172] http: TLS handshake error from 65.49.20.68:38500: read tcp 10.40.3.242:443->65.49.20.68:38500: read: connection reset by peer
I0317 05:08:58.789961       1 cacher.go:1361] processing 23794 initEvents of *core.Pod took 5.018155483s
I0317 05:08:58.818461       1 cacher.go:1361] processing 43281 initEvents of *core.Pod took 5.045810233s
E0317 05:08:58.848912       1 watcher.go:299] watch chan error: etcdserver: mvcc: required revision has been compacted
E0317 05:26:00.086596       1 watcher.go:299] watch chan error: etcdserver: mvcc: required revision has been compacted
I0317 05:39:36.888004       1 trace.go:81] Trace[1904157274]: "Get /api/v1/tenants/arktos/namespaces/8c5m0z-testns/pods/saturation-deployment-0-c47675f5-fvmzd" (started: 2021-03-17 05:39:32.132409314 +00
00 UTC m=+27589.320915454) (total time: 4.755548182s):
Trace[1904157274]: [4.755450275s] [4.755429542s] About to write a response
E0317 05:46:33.768153       1 watcher.go:299] watch chan error: etcdserver: mvcc: required revision has been compacted
```

## 03/17/2021 [Scale-out][ETCD3.4.3] 10000 Nodes * 1TP enabled core dump in dev machine that run perf-test
- Build and commit information:
```
5f2a693 Fix issue 1023 (#1027)
5e76764 fix ETCD pprof collect error after enable TLS for ETCD
1aa1439 ETCD3.4.3
088f56c Promote CRD to v1 (#1004)
32849a6 Promote admissionreview to v1 (#998)
103eaa9 Scheduler to connect to RP directly via separated client (#991)
2a8a5a5 fix kubelet permission issue in kube-up (#996)
08b0449 Promote admission webhook API to v1 (#981)
15e3e1e add hack/arktos_cherrypick.sh to ensure cherrypick comments added when cherrypick from kubernetes (#990)
b0500d6 fix issue 655 (#992)
d111628 Consistent etcd key path (#989)
...
```
- Test Result-density
 
Perf-test for 10K nodes has be brought to a halt around 11 hrs.

- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/etcd343-0317-1x10k.

- Analysis:
> perf-test/clusterloader2 crashed and process was gone. 
> failed to collect core dump information.

## 03/18/2021 [Scale-out][ETCD3.4.3] 10000 Nodes * 1TP QPSDoubleGCController=true
- Difference with 03/17
> Restart dev machine which is the one that start perf-test

> Double GC controller QPS to 40
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/perf-20210318
```
711ab3a Double GC controller QPS
5f2a693 Fix issue 1023 (#1027)
5e76764 fix ETCD pprof collect error after enable TLS for ETCD
1aa1439 ETCD3.4.3
088f56c Promote CRD to v1 (#1004)
32849a6 Promote admissionreview to v1 (#998)
103eaa9 Scheduler to connect to RP directly via separated client (#991)
2a8a5a5 fix kubelet permission issue in kube-up (#996)
08b0449 Promote admission webhook API to v1 (#981)
15e3e1e add hack/arktos_cherrypick.sh to ensure cherrypick comments added when cherrypick from kubernetes (#990)
b0500d6 fix issue 655 (#992)
d111628 Consistent etcd key path (#989)
...
```
- Test Result-density
 
> Run finished with success.

> Density test total time reduced from 14 hrs to 9.6 hrs

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1791.623735,
        "Perc90": 2546.899424,
        "Perc99": 3035.370173
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SaturationPodStartupLatency
```
{
      "data": {
        "Perc50": 1811.938542,
        "Perc90": 2513.338699,
        "Perc99": 2925.931699
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SchedulingThroughput:
```
{
  "perc50": 20.2,
  "perc90": 20.6,
  "perc99": 21.8,
  "max": 34.8
}
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/cloudshare/logs/perf-test/gce-10000/arktos/etcd343-0318-1x10k.

## 03/19/2021 [Scale-out][ETCD3.4.3] 500 Nodes * 1TP-1RP. QPSDoubleGCController=true
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/perf-20210319
```
f7f25fd2a5c (HEAD -> perf-20210319, arktos-perf/perf-20210319) Double GC/RS controller QPS. Guarded with feature gate.
4e217dd3927 ETCD3.4.3
488f134e6c5 Fix reference links in ControllerFramework.md (#1022)
c1a380272c6 Fix GC controller delete pod issue for multi-tenancy (#1026)
f41ff29723f Fix issue 1023 (#1027)
e57db758341 Bump kube-openapi to 20200410 version and SMD to V3  (#1010)
945730d90a0 Enable ssl transmission among Arktos components and enhance kubemark cluster setup flow (#1001)
81f8f5054ef Enable profiling (#1019)
...
```
- Test Result-density
 
Perf-test has this error:
```
E0319 19:08:33.705502    9433 wait_for_pods.go:85] WaitForControlledPodsRunning: namespace(q7uqni-testns), labelSelector(name=saturation-deployment-0): 1 pods disappeared: saturation-deployment-0-c47675f5-68825
```
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/master-031921-1x500.

- Analysis:
> 500 node run with reverted PR 1026 has the following log:
``` 
I0319 20:43:08.030928       1 gc_controller.go:162] Found orphaned Pod 43oa7b-testns/saturation-deployment-0-c47675f5-cs2l5 assigned to the Node hollow-node-8zcvp. Deleting.
I0319 20:43:08.032674       1 gc_controller.go:162] Found orphaned Pod 43oa7b-testns/saturation-deployment-0-c47675f5-ht9x4 assigned to the Node hollow-node-7rhx2. Deleting.
I0319 20:43:08.034746       1 gc_controller.go:162] Found orphaned Pod 43oa7b-testns/saturation-deployment-0-c47675f5-n5v5b assigned to the Node hollow-node-bm5xs. Deleting.
I0319 20:43:08.036744       1 gc_controller.go:162] Found orphaned Pod 43oa7b-testns/saturation-deployment-0-c47675f5-7ggdx assigned to the Node hollow-node-s5fd6. Deleting.
``` 
> Perf test started to delete pods on 20:51:16
```
I0319 20:51:16.527947    7129 simple_test_executor.go:135] Step "Deleting latency pods" started
I0319 20:52:56.629785    7129 simple_test_executor.go:162] Step "Deleting latency pods" ended
I0319 20:52:56.629825    7129 simple_test_executor.go:135] Step "Waiting for latency pods to be deleted" started
I0319 20:53:11.086608    7129 simple_test_executor.go:162] Step "Waiting for latency pods to be deleted" ended
I0319 20:53:11.086618    7129 simple_test_executor.go:135] Step "Collecting pod startup latency" started
I0319 20:53:11.693341    7129 simple_test_executor.go:162] Step "Collecting pod startup latency" ended
I0319 20:53:11.693352    7129 simple_test_executor.go:135] Step "Deleting saturation pods" started
I0319 20:53:12.704414    7129 simple_test_executor.go:162] Step "Deleting saturation pods" ended
I0319 20:53:12.704452    7129 simple_test_executor.go:135] Step "Waiting for saturation pods to be deleted" started
I0319 21:05:53.258737    7129 simple_test_executor.go:162] Step "Waiting for saturation pods to be deleted" ended
``` 
> There is a hidden bug revealed by RP 1026

> Without the RP support in kube-controller-manager, the kube-controller-manager should use the kubeconfig file point to the proxy so the proxy to handle getting nodes, pods etc.  It looks like the SSL change switch the kubeconfig to the local API server prematurely while the new parameter for the RP kubeconfig files are not there yet to the kube-controller-manager.

## 03/23/2021 [Scale-out][ETCD3.4.3] 500 Nodes * 1TP-1RP with fix issue 1038. QPSDoubleGCController=true
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/perf-20210322
```
941f41a fix issue 1038. kubeconfig for kcm on TP to use the proxy till the KCM supports direct talk to RPs
992ec18 ETCD3.4.3
8e5c308 Double GC/RS controller QPS. Guarded with feature gate. (#1037)
488f134 Fix reference links in ControllerFramework.md (#1022)
c1a3802 Fix GC controller delete pod issue for multi-tenancy (#1026)
f41ff29 Fix issue 1023 (#1027)
e57db75 Bump kube-openapi to 20200410 version and SMD to V3  (#1010)
945730d Enable ssl transmission among Arktos components and enhance kubemark cluster setup flow (#1001)
81f8f50 Enable profiling (#1019)
088f56c Promote CRD to v1 (#1004)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-500/arktos/fix1038-032321-1x500.

- Test Result-density
 
> Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1771.994261,
        "Perc90": 2473.796158,
        "Perc99": 2901.152003
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SaturationPodStartupLatency:
```
 {
      "data": {
        "Perc50": 1820.41396,
        "Perc90": 2519.235801,
        "Perc99": 2926.369712
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    }
```
SchedulingThroughput:
```
{
  "perc50": 20,
  "perc90": 20,
  "perc99": 20.2,
  "max": 23.4
}
```

- Test Result-load

> Load test finished with error:

```
E0323 21:52:29.609338    8850 clusterloader.go:217]   Errors: [measurement call WaitForControlledPodsRunning - WaitForRunningDaemonSets error: 5 objects timed out: DaemonSets: arktos/cus8ix-testns/daemonset-0, arktos/ltre25-testns/daemonset-0, arktos/ixv0k4-testns/daemonset-0, arktos/przy4q-testns/daemonset-0, arktos/64f059-testns/daemonset-0
measurement call WaitForControlledPodsRunning - WaitForRunningDaemonSets error: 5 objects timed out: DaemonSets: arktos/ltre25-testns/daemonset-0, arktos/ixv0k4-testns/daemonset-0, arktos/przy4q-testns/daemonset-0, arktos/64f059-testns/daemonset-0, arktos/cus8ix-testns/daemonset-0]
```


- Analysis

> High frequency log information in kube-apiserver.log on tp-1-master after cluster start up:
```
I0323 20:05:19.964341       1 log.go:172] http: TLS handshake error from 34.68.255.192:58092: write tcp 10.40.0.10:443->34.68.255.192:58092: write: connection reset by peer
```

## 03/23/2021 [Scale-up][ETCD3.4.3] 500 Nodes with fix issue 1038. QPSDoubleGCController=true
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/perf-20210322
```
941f41a fix issue 1038. kubeconfig for kcm on TP to use the proxy till the KCM supports direct talk to RPs
992ec18 ETCD3.4.3
8e5c308 Double GC/RS controller QPS. Guarded with feature gate. (#1037)
488f134 Fix reference links in ControllerFramework.md (#1022)
c1a3802 Fix GC controller delete pod issue for multi-tenancy (#1026)
f41ff29 Fix issue 1023 (#1027)
e57db75 Bump kube-openapi to 20200410 version and SMD to V3  (#1010)
945730d Enable ssl transmission among Arktos components and enhance kubemark cluster setup flow (#1001)
81f8f50 Enable profiling (#1019)
088f56c Promote CRD to v1 (#1004)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/up-fix1038-032321-500.

- Test Result-density
 
> Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1786.837805,
        "Perc90": 2545.773127,
        "Perc99": 2935.212069
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SaturationPodStartupLatency
```
{
      "data": {
        "Perc50": 1810.171084,
        "Perc90": 2519.816754,
        "Perc99": 2931.110916
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SchedulingThroughput:
```
{
  "perc50": 20,
  "perc90": 20,
  "perc99": 20.2,
  "max": 23.6
}
```

- Test Result-load

> Load test finished with success


## 03/26/2021 [Scale-out][ETCD3.4.3] 1TP*1RP*500 Nodes with fix issue 1038 QPSDoubleGCController=true
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/perf-20210326
```
fba04a5 fix issue 1046
1abbadc fix issue 1038. kubeconfig for kcm on TP to use the proxy till the KCM supports direct talk to RPs
3609f10 bug fix 1048: api server tsl handshake error with proxy server (#1051)
9a5095c fix issue: 1039 - add readwrite access to apps group for system:kube-controller-manager
6ce909e ETCD3.4.3
5a7619d Disable daemonset from perf-test: load testing (#1050)
8e5c308 Double GC/RS controller QPS. Guarded with feature gate. (#1037)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-500/arktos/fix1038-032621-1x1x500.

- Test Result-density
 
> Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1744.775706,
        "Perc90": 2387.502581,
        "Perc99": 2922.969794
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    }
```
SaturationPodStartupLatency
```
{
      "data": {
        "Perc50": 1793.158964,
        "Perc90": 2491.139126,
        "Perc99": 2894.66394
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SchedulingThroughput:
```
{
  "perc50": 20,
  "perc90": 20,
  "perc99": 20.2,
  "max": 24
}
```

- Test Result-load

> Load test finished with success

- Analysis:
> there are bunch of error logs from tp1-master: kube-controller-manager
```
I0327 00:00:25.051190       1 ttl_controller.go:268] Failed to change ttl annotation for node hollow-node-hnbrp: Unauthorized
E0327 00:00:25.051229       1 ttl_controller.go:218] Unauthorized
```

## 03/26/2021 [Scale-out][ETCD3.4.3] 2TP*1RP*500 Nodes with fix issue 1038. QPSDoubleGCController=true
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/perf-20210326
```
fba04a5 fix issue 1046
1abbadc fix issue 1038. kubeconfig for kcm on TP to use the proxy till the KCM supports direct talk to RPs
3609f10 bug fix 1048: api server tsl handshake error with proxy server (#1051)
9a5095c fix issue: 1039 - add readwrite access to apps group for system:kube-controller-manager
6ce909e ETCD3.4.3
5a7619d Disable daemonset from perf-test: load testing (#1050)
8e5c308 Double GC/RS controller QPS. Guarded with feature gate. (#1037)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/perf032621-2x1x500.

- Test Result-density
 
> TP1 Density test finished with success

> TP2 Density test failed with error

```
I0327 00:25:07.412011   25755 simple_test_executor.go:162] Step "Starting latency pod measurements" ended
I0327 00:25:07.412061   25755 simple_test_executor.go:135] Step "Creating latency pods" started
I0327 00:26:47.521423   25755 simple_test_executor.go:162] Step "Creating latency pods" ended
W0327 00:26:47.521495   25755 simple_test_executor.go:165] Got errors during step execution: [namespace 3i293t-testns object latency-deployment-0 creation error: tenants "zeta" not found
namespace 3i293t-testns object latency-deployment-1 creation error: tenants "zeta" not found
namespace 3i293t-testns object latency-deployment-2 creation error: tenants "zeta" not found
...
```
- Analysis

> TP2 kube-apiserver.log error
```
E0327 01:18:36.020636       1 authentication.go:66] Unable to authenticate the request due to an error: invalid bearer token
I0327 01:18:36.020905       1 wrap.go:47] POST /api/v1/tenants/zeta/namespaces: (377.834µs) 401 [kube-controller-manager/v0.7.0 (linux/amd64) kubernetes/$Format/system:serviceaccount:kube-system:te
nant-controller 35.236.29.200:32470]
E0327 01:18:36.022568       1 authentication.go:66] Unable to authenticate the request due to an error: invalid bearer token
I0327 01:18:36.022746       1 wrap.go:47] POST /api/v1/tenants/zeta/namespaces: (281.214µs) 401 [kube-controller-manager/v0.7.0 (linux/amd64) kubernetes/$Format/system:serviceaccount:kube-system:te
nant-controller 35.236.29.200:32470]
```
> TP2 kube-controller-manger.log error
```
I0327 01:32:35.634724       1 serviceaccounts_controller.go:189] Finished syncing namespace "zeta/44ygqv-testns" (54.204255ms)
E0327 01:32:35.634753       1 serviceaccounts_controller.go:181] zeta/44ygqv-testns failed with : tenants "zeta" not found
I0327 01:32:35.688318       1 serviceaccounts_controller.go:189] Finished syncing namespace "zeta/i801lo-testns" (53.534374ms)
E0327 01:32:35.688355       1 serviceaccounts_controller.go:181] zeta/i801lo-testns failed with : tenants "zeta" not found
```
> Apply deployment.yaml failed
```
sonyali@sonya-uswest2:~/go/src/k8s.io/arktos$ ./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-proxy get tenant
NAME     STORAGEID   STATUS   AGE
arktos   0           Active   19m
system   0           Active   41m
zeta     0           Active   19m
sonyali@sonya-uswest2:~/go/src/k8s.io/arktos$ ./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-proxy create ns ns-debugdp --tenant zeta
namespace/ns-debugdp created
sonyali@sonya-uswest2:~/go/src/k8s.io/arktos$ ./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-proxy get ns --tenant zeta
NAME         STATUS   AGE   TENANT
ns-debugdp   Active   23s   zeta
sonyali@sonya-uswest2:~/go/src/k8s.io/arktos$ ./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-proxy apply -f ~/deployment.yaml --tenant zeta
Error from server (NotFound): error when creating "/home/sonyali/deployment.yaml": tenants "zeta" not found
sonyali@sonya-uswest2:~/go/src/k8s.io/arktos$ ./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-proxy apply -f ~/deployment.yaml
Error from server (NotFound): error when creating "/home/sonyali/deployment.yaml": tenants "zeta" not found
```


## 03/30/2021 [Scale-out][Arktos-perf] 2TP*1RP*500 Nodes QPSDoubleGCController=true
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/perf-20210330
```
97f959a1188 (HEAD -> perf-20210330) retrieve proxy ip from kubeconfi in start-kubemark
fba04a5dd07 (arktos-perf/perf-20210326, perf-20210326) fix issue 1046
1abbadc93ad fix issue 1038. kubeconfig for kcm on TP to use the proxy till the KCM supports direct talk to RPs
3609f10906a bug fix 1048: api server tsl handshake error with proxy server (#1051)
9a5095c2321 fix issue: 1039 - add readwrite access to apps group for system:kube-controller-manager
6ce909e65a3 ETCD3.4.3
5a7619d1dbc (upstream/master) Disable daemonset from perf-test: load testing (#1050)
8e5c308a2a1 (arktos-perf/master) Double GC/RS controller QPS. Guarded with feature gate. (#1037)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/perf033021-2x1x500.

- Test Result-density
 
> TP1 Density test finished with success; Perf data for PodStartupLatency, SaturationPodStartupLatency, SchedulingThroughput looks good
 
> TP2 Density test finished with success; Perf data for PodStartupLatency, SaturationPodStartupLatency, SchedulingThroughput looks good

- Test Result-load
 
> TP1 load test finished with success; 
 
> TP2 load test finished with success; 


## 04/13/2021 [Scale-up][kubernetes1.18.5] 10K Nodes, HighQPS:2000
- Build and commit information: https://github.com/sonyafenge/kubernetes/commits/prometheus-pprof-18.5-highqps
```
1e5322a update qps to 2000
738a928 add pprof
bb17148 enable prometheus
4feba21 enable coredump
d0eb837 Update CHANGELOG/CHANGELOG-1.18.md for v1.18.5-rc.1
c0e4890 Release commit for Kubernetes v1.18.5-rc.1
378cb5b Merge pull request #92493 from justaugustus/118-hyperkube
cf89ebb hyperkube: Use debian-hyperkube-base@v1.1.0 image
934b415 Merge pull request #92354 from justaugustus/118-hyperkube-iptables
71b0f5b Merge pull request #91351 from iamchuckss/automated-cherry-pick-of-#91207-upstream-release-1.18
3f0bd32 Merge pull request #92015 from xing-yang/automated-cherry-pick-of-#91307-upstream-release-1.18
76967c8 hyperkube: Build debian-hyperkube-base v1.1.0 image
3b1b2d4 Merge pull request #92117 from neolit123/automated-cherry-pick-of-#89735-origin-release-1.18
2ff66c4 Update CHANGELOG/CHANGELOG-1.18.md for v1.18.4
9f41a1e Release commit for Kubernetes v1.18.5-rc.0
c96aede Release commit for Kubernetes v1.18.4
738b13e kubeadm join: Wait longer for TLS bootstrapping
...
```

- perf-test clusterloader2 build: https://github.com/kubernetes/perf-tests/commit/d9a552b4f2e00dfc4c12e74eddae0a5e10aeed71
```
d9a552b Merge pull request #1168 from coltonstapper/cstapper/kubelet-upstream
8673c8e Merge pull request #1167 from coltonstapper/cstapper/fix-golang-upstream
974a814 ClusterLoader: add kubelet port override option
c59e4ca Fix provider check that is always true
b9226d9 Merge pull request #1075 from vamossagar12/perf-tests-794
26b15e7 perf-tests-794 | Initial commit to add a wrapper measurement
d8a6af7 Merge pull request #1161 from mm4tt/perfdash_fix
17a84f7 Revert "feat(perfdash): build app in Dockerfile and use distroless as run image"
2847341 Merge pull request #1160 from mm4tt/perfdash-bump
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: //home/sonyali/logs/perf-test/gce-10000/kubernetes/kubernetes-041321-n10k-qps2k.

- Test Result-density: Success
 
PodStartupLatency:
```
"data": {
        "Perc50": 1409.00806,
        "Perc90": 2054.735316,
        "Perc99": 3561.089273
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 492792.313127,
        "Perc90": 852404.510516,
        "Perc99": 929950.654661
      },
```
SchedulingThroughput:
```
{
  "perc50": 289.8,
  "perc90": 323,
  "perc99": 401.2,
  "max": 431.8
}
```

## Release v0.8 (2021-06-04)

- Density test for 50K nodes with 5TP/5RP, each RP with 10K nodes, along with 1 GW ( implemented with HAproxy in v0.8)

- 5 tenants in test, one on each TP, sharing all 5 RP resources, namely tenant arktos, henry, monkey, rocket and zeta. By design in Arktos, tenant's pod objects were created in its assigned TP cluster, and the pods were distributed cross nodes in all 5 RPs.

- Test was run on GCE. The test env consists of 10 n1-highmem-96 ( 96 vCPUs and 624G RAM ) for the 10 TP/RP cluster masters, 1 n1-highmem-96 for the Gateway and 510 n1-highmem-16 (16 vCPUs and 104 GB RAM ) machines for the 50K simulated hollow-nodes in test.

- Test run with kubemark ( with slight modification in Arktos to support multiple RP/TPs ), with exports as below, where the KUBEMARK_NUM_NODES is number of simulated nodes per RP cluster, and NUM_NODES is the physical nodes in the GCE test env to run those simulated nodes in Arktos RP clusters.

```
> export KUBEMARK_NUM_NODES=10000 NUM_NODES=510 SCALEOUT_TP_COUNT=5 SCALEOUT_RP_COUNT=5 RUN_PREFIX=arktos-060121-50k
> export MASTER_DISK_SIZE=1000GB MASTER_ROOT_DISK_SIZE=1000GB KUBE_GCE_ZONE=us-central1-b MASTER_SIZE=n1-highmem-96 NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=1000GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false ETCD_QUOTA_BACKEND_BYTES=8589934592 SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=200 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true TEST_CLUSTER_LOG_LEVEL=--v=2 HOLLOW_KUBELET_TEST_LOG_LEVEL=--v=2 SCALEOUT_CLUSTER=true 
```

- Log: sonyadev4:/home/sonyali/logs/perf-test/gce-50k/arktos/arktos-060321-50k-qps20
- Test result
    - PodStartupLatency error: pod startup: too high latency 99th percentile: got 5.093897701s expected: 5s
    - Latency pod start up latency (threshold 5s):

|                | p50(s)      | p90(s)      | p99(s)      |
| ---            | ---         | ---         | ---         |
| tp1: arktos    | 1.819870854 | 2.784596246 | 5.717786249 |
| tp2: henry     | 1.827825824 | 2.725112181 | 4.886224392 |
| tp3: monkey    | 1.824768714 | 2.756572286 | 5.038229827 |
| tp4: rocket    | 1.826958803 | 2.770978078 | 5.093897701 |
| tp5: zeta      | 1.824472707 | 2.72456342  | 5.001295806 |

- Details, pod start-up latency break-up for each tenant:

|              | pod_startup(ms) | create_to_schedule(ms) | schedule_to_run(ms) | run_to_watch(ms) | schedule_to_watch(ms) |
| ---          | ---             | ---                    | ---                 | ---              | ---                   | 
| tp-1: arktos | P50=1819.870854<br>P90=2784.596246<br>P99=5717.786249 | P50=526.580985<br>P90=974.000987<br>P99=3761.588244 | P50=225.319609<br>P90=625.098374<br>P99=776.701427 | P50=1050.262389<br>P90=1825.74306<br>P99=4418.931859 | P50=1154.73403<br>P90=1947.637112<br>P99=4661.194803 |
| tp-2: henry  | P50=1827.825824<br>P90=2725.112181<br>P99=4886.224392 | P50=545.987881<br>P90=981.102164<br>P99=2921.625635 | P50=206.091434<br>P90=617.927796<br>P99=773.6584 | P50=1054.60192<br>P90=1837.12659<br> P99=3644.948615| P50=1156.023462<br>P90=1958.272828<br>P99=3851.369567 | 
| tp-3: monkey | P50=1824.768714<br>P90=2756.572286<br>P99=5038.229827|  P50=543.220697<br>P90=961.242202<br>P99=2945.793447| P50=207.377489<br>P90=617.773263<br>P99=797.404171| P50=1071.007671<br>P90=1849.333548<br>P99=3855.540329 | P50=1167.885541<br>P90=1966.247028<br>P99=4039.575946 |
| tp-4: rocket | P50=1826.958803<br>P90=2770.978078<br>P99=5093.897701 | P50=548.418613<br>P90=988.669012<br>P99=3128.763614| P50=245.648986<br>P90=647.264965<br>P99=800.944961 | P50=1058.540441<br>P90=1843.225399<br>P99=3921.390315| P50=1172.175789<br>P90=1956.915986<br>P99=4058.776458|
| tp-5: zeta   |P50=1824.472707<br>P90=2724.56342<br>P99=5001.295806 |  P50=548.791059<br>P90=969.469083<br>P99=3254.875013| P50=226.880201<br>P90=628.679609<br>P99=783.080782| P50=1058.351134<br>P90=1835.165429<br>P99=3777.419662| P50=1164.727486<br>P90=1954.672224<br>P99=3853.681969|

- Test result
    - Saturation pod start up latency (threshold 4h12m0s):

|                | p50(s)      | p90(s)      | p99(s)      |
| ---            | ---         | ---         | ---         |
| tp1: arktos    | 1.860936674 | 2.793119852 | 5.101391236 |
| tp2: henry     | 1.803290181 | 2.610070437 | 4.189356804 |
| tp3: monkey    | 1.821112025 | 2.632894486 | 4.305400782 |
| tp4: rocket    | 1.806557006 | 2.624574241 | 4.32382979  |
| tp5: zeta      | 1.806393538 | 2.627167431 | 4.366057416 |



# 2021 130 Release v0.7
## Scale-out
## Common Test Setup (specify specific test change below )
- build branch: master - https://github.com/CentaurusInfra/arktos
- 1 proxy
- 1 RP master
- multi TP masters
- WCM disabled
- Perf-test tool: https://github.com/CentaurusInfra/arktos/tree/master/perf-tests/clusterloader2
- Leader-election disabled
- Insecure-port enabled
- apiserver pprof debug enabled
- Prometheus debug enabled
- Env: 

export RUN_PREFIX=[descriptive_name_for_each_run]

export KUBEMARK_NUM_NODES=10000 NUM_NODES=110 SCALEOUT_TP_COUNT=1 # for 1-TP run only

export KUBEMARK_NUM_NODES=20000 NUM_NODES=210 SCALEOUT_TP_COUNT=2 # for 2-TP run only

export MASTER_DISK_SIZE=1000GB MASTER_ROOT_DISK_SIZE=1000GB KUBE_GCE_ZONE=us-west2-b MASTER_SIZE=n1-highmem-96 NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=1000GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false ETCD_QUOTA_BACKEND_BYTES=8589934592 SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true TEST_CLUSTER_LOG_LEVEL=--v=2 HOLLOW_KUBELET_TEST_LOG_LEVEL=--v=2 SCALEOUT_CLUSTER=true 

- Cmd: 
SCLAOUT_TEST_TENANT=[test_tenant_name] GOPATH=$HOME/go nohup ./perf-tests/clusterloader2/run-e2e.sh --nodes=10000 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-tp --report-dir=/home/sonyali/logs/perf-test/gce-10000/arktos/release020321-10kx1 --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/use_simple_latency_query.yaml


## 02/03/2021 10000 Nodes * 1TP-Load
- Build and commit information:
```
de146706bfe (HEAD -> master, upstream/master) fix issue that causes wrong service tier in scale-out (#969)
23d3fb99278 Make perf scripts ready for insecure scale-out tests (#964)
1d87f8e17e1 (origin/master) refactor (#961)
797fee74aad 1.18 improvement kubelet (#931)
fdbbd9aabe1 Enable prometheus/pprof debug (#952)
0c0ae6f8283 Use insecure port in configs only for scaleout architecture (#957)
82b53c6fec0 switch to rp client for node (#958)
6482fa9974e Merge perftest back to master (#954)
e6ac3030201 Master 822 missing cherry pick apiserver (#949)
9f7ff16c1b9 fix QPS issue in insecure mode (#953)
…
```
- Test Result-load
10K*1 scale-out load has finished with two known issues. Cluster is still in good status and no crash.
> object daemonset-priorityclass-0 creation error: the server could not find the requested resource
> objects timed out.


PodStartupLatency:
```
{
      {
      "data": {
        "Perc50": 182050.658537,
        "Perc90": 327643.315262,
        "Perc99": 388220.950367
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-10000/arktos/release020321-1x10k/arktos.

## 02/04/2021 10000 Nodes * 1TP-Density
- Build and commit information:
```
de146706bfe (HEAD -> master, upstream/master) fix issue that causes wrong service tier in scale-out (#969)
23d3fb99278 Make perf scripts ready for insecure scale-out tests (#964)
1d87f8e17e1 (origin/master) refactor (#961)
797fee74aad 1.18 improvement kubelet (#931)
fdbbd9aabe1 Enable prometheus/pprof debug (#952)
0c0ae6f8283 Use insecure port in configs only for scaleout architecture (#957)
82b53c6fec0 switch to rp client for node (#958)
6482fa9974e Merge perftest back to master (#954)
e6ac3030201 Master 822 missing cherry pick apiserver (#949)
9f7ff16c1b9 fix QPS issue in insecure mode (#953)
…
```
- Test Result-density
10K*1 scale-out density run has finished with success

PodStartupLatency:
```
{
"data": {
"Perc50": 1887.865827,
"Perc90": 2684.432972,
"Perc99": 3287.103262
},
"unit": "ms",
"labels": {
"Metric": "pod_startup"
}
},
```
SaturationPodStartupLatency
```
{
      "data": {
        "Perc50": 1842.065698,
        "Perc90": 2551.146945,
        "Perc99": 2988.178337
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SchedulingThroughput:
```
{
  "perc50": 20.4,
  "perc90": 20.8,
  "perc99": 22.6,
  "max": 36.6
}
```
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-100/arktos/release020421-1x10k/arktos.

## 02/01/2021 10000 Nodes * 2TP-Density

Created two non-systen tenant, named arktos and zeta. Ran perf-tests under each tenant with a workload of 10000 nodes in parallel.

- Build and commit information:
```
de146706bfe (HEAD -> master, upstream/master) fix issue that causes wrong service tier in scale-out (#969)
23d3fb99278 Make perf scripts ready for insecure scale-out tests (#964)
1d87f8e17e1 (origin/master) refactor (#961)
797fee74aad 1.18 improvement kubelet (#931)
fdbbd9aabe1 Enable prometheus/pprof debug (#952)
0c0ae6f8283 Use insecure port in configs only for scaleout architecture (#957)
82b53c6fec0 switch to rp client for node (#958)
6482fa9974e Merge perftest back to master (#954)
e6ac3030201 Master 822 missing cherry pick apiserver (#949)
9f7ff16c1b9 fix QPS issue in insecure mode (#953)
…
```
- Test Result-density
10K*2 scale-out density run has finished with success

PodStartupLatency:
```
 Tenant arktos:t
   saturation pods: perc50: 1.906325976s, perc90: 2.809626139s, perc99: 6.196764806s;
   latency pods: perc50: 1.949630944s, perc90: 2.78924387s, perc99: 4.48704955s;
 Tenant zeta:
   saturation pods: perc50: 1.874686309s, perc90: 2.603350283s, perc99: 3.217477739s;
   latency pods: perc50: 1.917054101s, perc90: 2.722818779s, perc99: 3.477489516s;
```
SchedulingThroughput:
```
Tenant arktos:  perc50: 20.2,  perc90: 21.2,  perc99: 29,  max: 36.8
Tenant zeta:  perc50: 20.2,  perc90: 20.8,  perc99: 24.2,  max: 32
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/cloudshare/scale-out-run-logs/two-TP/feb-01-2x10k.

## 02/04/2021 10000 Nodes * 2TP-Density

Created two non-systen tenant, named arktos and zeta. Ran perf-tests under each tenans with a workload of 10000 nodes in parallel.

- Build and commit information:

Applying code change in https://github.com/CentaurusInfra/arktos/pull/966 on top of the commits used in the previous 02/01 10k*2 run.

- Test Result-density
10K*2 scale-out density run has finished with success

PodStartupLatency:
```
 Tenant arktos:
   saturation pods: perc50: 1.902683788s, perc90: 2.661301165s, perc99: 3.373255865s;
   latency pods: perc50: 1.911967424s, perc90: 2.69025107s, perc99: 3.659101604s;
 Tenant zeta:
   saturation pods: perc50: 1.914173024s, perc90: 2.652082103s, perc99: 3.321362183s;
   latency pods: perc50: 1.922078707s, perc90: 2.705659562s, perc99: 3.511833046s;

```
SchedulingThroughput:
```
Tenant arktos:  perc50: 20.4,  perc90: 21.2,  perc99: 24.8,  max: 38
Tenant zeta:  perc50: 20.4,  perc90: 21,  perc99: 24.6,  max: 33.2
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/cloudshare/scale-out-run-logs/two-TP/feb-04-2x10k-2.



## Scale up

## Common Test Setup (specify specific test change below )
- build branch: master - https://github.com/CentaurusInfra/arktos
- 1 Apiserver
- 1 ETCD instance
- WCM disabled
- Perf-test tool: https://github.com/CentaurusInfra/arktos/tree/master/perf-tests/clusterloader2
- Leader-election disabled
- Insecure-port enabled
- apiserver pprof debug enabled
- Prometheus debug enabled
- Env: export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB KUBE_GCE_ZONE=us-west2-b MASTER_SIZE=n1-standard-32 NODE_SIZE=n1-standard-16 NUM_NODES=6 NODE_DISK_SIZE=200GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true ETCD_QUOTA_BACKEND_BYTES=8589934592 TEST_CLUSTER_LOG_LEVEL=--v=2 ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false SHARE_PARTITIONSERVER=false  LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBEMARK_NUM_NODES=500 KUBE_GCE_INSTANCE_PREFIX=release012921-500-scaleup KUBE_GCE_NETWORK=release012921-500-scaleup
- Cmd: 
GOPATH=$HOME/go nohup ./perf-tests/clusterloader2/run-e2e.sh --nodes=500 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark --report-dir=/home/sonyali/logs/perf-test/gce-500/arktos/release012921-500-scaleup --testconfig=testing/density/config.yaml 


## 01/29/2021 500 Nodes
- Build and commit information:
```
23d3fb99278 (HEAD -> master, upstream/master) Make perf scripts ready for insecure scale-out tests (#964)
1d87f8e17e1 (origin/master) refactor (#961)
797fee74aad 1.18 improvement kubelet (#931)
fdbbd9aabe1 Enable prometheus/pprof debug (#952)
0c0ae6f8283 Use insecure port in configs only for scaleout architecture (#957)
82b53c6fec0 switch to rp client for node (#958)
6482fa9974e Merge perftest back to master (#954)
e6ac3030201 Master 822 missing cherry pick apiserver (#949)
9f7ff16c1b9 fix QPS issue in insecure mode (#953)
…
```
- Test Result-density
 
500 nodes density run for scale-up just finished with success.

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1777.205356,
        "Perc90": 2447.529684,
        "Perc99": 2875.117077
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SaturationPodStartupLatency
```
{
      "data": {
        "Perc50": 1777.286132,
        "Perc90": 2481.233611,
        "Perc99": 2893.051633
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    }
```
SchedulingThroughput:
```
{
  "perc50": 20,
  "perc90": 20,
  "perc99": 20.2,
  "max": 23.8
}
```
- Test Result-load

Load testing finished with these two known issues
> 1. daemonset-priorityclass-0 creation error
> 2. objects time out

- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/release012921-500-scaleup/logs.


## 01/29/2021 8000 Nodes
- Build and commit information:
```
23d3fb99278 (HEAD -> master, upstream/master) Make perf scripts ready for insecure scale-out tests (#964)
1d87f8e17e1 (origin/master) refactor (#961)
797fee74aad 1.18 improvement kubelet (#931)
fdbbd9aabe1 Enable prometheus/pprof debug (#952)
0c0ae6f8283 Use insecure port in configs only for scaleout architecture (#957)
82b53c6fec0 switch to rp client for node (#958)
6482fa9974e Merge perftest back to master (#954)
e6ac3030201 Master 822 missing cherry pick apiserver (#949)
9f7ff16c1b9 fix QPS issue in insecure mode (#953)
…
```
- Test Result-density
8K nodes density run for scale-up finished with success.

PodStartupLatency:
```
{
      {
      "data": {
        "Perc50": 1850.111279,
        "Perc90": 2734.58063,
        "Perc99": 3967.77707
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SaturationPodStartupLatency
```
{
      {
      "data": {
        "Perc50": 1865.469134,
        "Perc90": 2626.634792,
        "Perc99": 3442.975861
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
```
SchedulingThroughput:
```
{
  "perc50": 20.2,
  "perc90": 20.8,
  "perc99": 24.8,
  "max": 40.6
}
```
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-10000/arktos/release012921-8k-scaleup/logs.