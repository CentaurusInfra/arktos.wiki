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
30K | Kubemark Hollow-node | Density | 1TP + 1RP  | 120/30 | yet to start |  |
30K | Kubemark Hollow-node | Density | 1TP + 1RP  | 120/5 | yet to start |  |
50K | Kubemark Hollow-node | Density | 2TP + 2RP  | 100/25 | yet to start |  |

### Scale-up: 1apiserver
Node Num | Test Setup | Test Scope |   Run Status | Run Date  | Log Address 
----------| ------ | ---- | ---- | ---- | ---- |
1K | Kubemark Hollow-node | Load/Density |  Done | 9/20/2021 | sonyadev4: /home/sonyali/logs/perf-test/gce-1000/arktos/up-rel930-092021-1k

## 09/20/2021 [Scale-out][Master] 1TP*1RP*500 qps 100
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


## 09/20/2021 [Scale-out][Master] 1TP*1RP*1k qps 100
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

- **Density** Test Result: Test finished with Status: Success


PodStartupLatency: 
```

```
SaturationPodStartupLatency:
```

```
SchedulingThroughput:
```

```

- **Load** Test Result: Test finished with Status: Success

PodStartupLatency: 
```

```


