## [Scale-up]Common Test Setup (specify specific test change below )
- build branch: scale-out-poc-2021-0930 - https://github.com/CentaurusInfra/arktos/commits/scale-out-poc-2021-0930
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
export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB KUBE_GCE_ZONE=us-west2-b MASTER_SIZE=n1-standard-32 NODE_SIZE=n1-standard-16 NUM_NODES=6 NODE_DISK_SIZE=200GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true ETCD_QUOTA_BACKEND_BYTES=8589934592 TEST_CLUSTER_LOG_LEVEL=--v=2 ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false SHARE_PARTITIONSERVER=false  LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBEMARK_NUM_NODES=500 KUBE_GCE_INSTANCE_PREFIX=release93021-500-scaleup KUBE_GCE_NETWORK=release93021-500-scaleup
```
- Cmd: 
```
GOPATH=$HOME/go nohup ./perf-tests/clusterloader2/run-e2e.sh --nodes=500 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark --report-dir=/home/sonyali/logs/perf-test/gce-500/arktos/release93021-500-scaleup --testconfig=testing/density/config.yaml --testconfig=testing/load/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml
```

## [Scale-out]Common Test Setup (specify specific test change below )
- build branch: scale-out-poc-2021-0930 - https://github.com/CentaurusInfra/arktos/commits/scale-out-poc-2021-0930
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


## 07/28/2021 [Scale-out][POC930] 1TP*1RP*15k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0728  
```
62f5941 copy right header fix
16f1b50 Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c15 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e Merge master into POC 930 (#1121)
2ff8d8d loggimg to investiagte extra GET calls (#1118)
1e99cf1 ETCD3.4.3 (#1110)
8addb44 set user agnet for hollow nodes and perf test clients (#1108)
1156bbc Add perf log to perf test and controller manager (#1107)
fdf160f Decouple proxy operations from kube-up and create-master functions in Kubemark and kube-up and only create once at the end of clusters setup. (#1105)
d4ebf1e fix prometheus config to include haproxy metrics (#1103)
fb66dab Multiple RP with scheduler backporting from 1.18.5 (#1097)
f092f83 Add mizar namespace controller (#1095)
8f83b3a Add labels to mizar pod controller (#1094)
0d55111 Add mizar network policy json conversion (#1090)
fea14b6 Adding mizar network policy controller (#1080)
dd6922b fix issue 1038. kubeconfig for kcm on TP to use the proxy till the KCM supports direct talk to RPs (#1040)
00fbd1a fix rp server failed to collect pprof error (#1058)
4338f4f bug fix 1048: api server tsl handshake error with proxy server (#1051) (#1060)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-15000/arktos/poc930-072821-1x1x15k/arktos

- Test Result-density: Success

PodStartupLatency:
```
"data": {
        "Perc50": 1826.712886,
        "Perc90": 2643.433263,
        "Perc99": 4400.639117
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 1857.706998,
        "Perc90": 2677.4264,
        "Perc99": 4209.002952
      },
```
SchedulingThroughput:
```
{
  "perc50": 102.4,
  "perc90": 107.4,
  "perc99": 150,
  "max": 167.6
}
```


## 07/29/2021 [Scale-out][POC930] 1TP*1RP*20k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0728  
```
62f5941 copy right header fix
16f1b50 Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c15 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e Merge master into POC 930 (#1121)
2ff8d8d loggimg to investiagte extra GET calls (#1118)
1e99cf1 ETCD3.4.3 (#1110)
8addb44 set user agnet for hollow nodes and perf test clients (#1108)
1156bbc Add perf log to perf test and controller manager (#1107)
fdf160f Decouple proxy operations from kube-up and create-master functions in Kubemark and kube-up and only create once at the end of clusters setup. (#1105)
d4ebf1e fix prometheus config to include haproxy metrics (#1103)
fb66dab Multiple RP with scheduler backporting from 1.18.5 (#1097)
f092f83 Add mizar namespace controller (#1095)
8f83b3a Add labels to mizar pod controller (#1094)
0d55111 Add mizar network policy json conversion (#1090)
fea14b6 Adding mizar network policy controller (#1080)
dd6922b fix issue 1038. kubeconfig for kcm on TP to use the proxy till the KCM supports direct talk to RPs (#1040)
00fbd1a fix rp server failed to collect pprof error (#1058)
4338f4f bug fix 1048: api server tsl handshake error with proxy server (#1051) (#1060)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-20k/arktos/poc930-072921-1x1x20k/arktos

- Test Result-density: Test finished with fail error:
```
E0730 02:56:10.775727   18718 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 5.534832105s expected: 5s]
```

PodStartupLatency:  schedule_to_watch, schedule_to_run, create_to_schedule data, all display 0
```
	"data": {
        "Perc50": 1845.589615,
        "Perc90": 2706.534456,
        "Perc99": 5534.832105
      },
```
SaturationPodStartupLatency:
```
	"data": {
        "Perc50": 1873.132747,
        "Perc90": 2763.122224,
        "Perc99": 5249.348189
      },
```
SchedulingThroughput:
```
		{
  "perc50": 103.8,
  "perc90": 113.4,
  "perc99": 179.4,
  "max": 242.6
}
```


## 08/03/2021 [Scale-out][POC930] 1TP*1RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0803  
```
e6f4b6e uses CopyConfigs to deep-copy config composite object
fc8673a bug fix: gc controller deletes pods as it cannot access node resources
ec21c44 bug fix: unable to delete pods at hollow nodes
a2b7b52 Add role for node-ipam-controller
63e7008 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941 copy right header fix
16f1b50 Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c15 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e Merge master into POC 930 (#1121)
2ff8d8d loggimg to investiagte extra GET calls (#1118)
1e99cf1 ETCD3.4.3 (#1110)
8addb44 set user agnet for hollow nodes and perf test clients (#1108)
1156bbc Add perf log to perf test and controller manager (#1107)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-080321-1x1x25k/arktos

- Test Result-density: Test finished with fail error:
```
E0804 00:31:49.329730    9675 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 7.122837131s expected: 5s]
```

PodStartupLatency:  schedule_to_watch, schedule_to_run, create_to_schedule data, all display 0
```
	"data": {
        "Perc50": 1859.92048,
        "Perc90": 2834.086709,
        "Perc99": 7122.837131
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1908.26674,
        "Perc90": 3253.26174,
        "Perc99": 6967.952868
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 105.2,
  "perc90": 131,
  "perc99": 202,
  "max": 235.2
}
```


## 08/04/2021 [Scale-out][POC930] 2TP*2RP*500 qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0803  
```
e6f4b6e uses CopyConfigs to deep-copy config composite object
fc8673a bug fix: gc controller deletes pods as it cannot access node resources
ec21c44 bug fix: unable to delete pods at hollow nodes
a2b7b52 Add role for node-ipam-controller
63e7008 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941 copy right header fix
16f1b50 Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c15 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e Merge master into POC 930 (#1121)
2ff8d8d loggimg to investiagte extra GET calls (#1118)
1e99cf1 ETCD3.4.3 (#1110)
8addb44 set user agnet for hollow nodes and perf test clients (#1108)
1156bbc Add perf log to perf test and controller manager (#1107)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-500/arktos/poc930-080421-2x2x500

- Density Test Result: success
> 1. TP: arktos test result
PodStartupLatency: 
```
"data": {
        "Perc50": 1850.280082,
        "Perc90": 2588.968538,
        "Perc99": 3018.740031
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1950.861258,
        "Perc90": 2760.258483,
        "Perc99": 3549.568641
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 99.8,
  "perc90": 100.2,
  "perc99": 122.4,
  "max": 122.4
}
```
> 2. TP: zeta test result
PodStartupLatency: 
```
"data": {
        "Perc50": 1867.66991,
        "Perc90": 2610.547892,
        "Perc99": 3000.401292
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1934.511826,
        "Perc90": 2750.422403,
        "Perc99": 3546.555203
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 100,
  "perc90": 100.2,
  "perc99": 122.4,
  "max": 122.4
}
```
- Load Test Result: success



## 08/05/2021 [Scale-up][POC930] 10k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0803  
```
e6f4b6e uses CopyConfigs to deep-copy config composite object
fc8673a bug fix: gc controller deletes pods as it cannot access node resources
ec21c44 bug fix: unable to delete pods at hollow nodes
a2b7b52 Add role for node-ipam-controller
63e7008 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941 copy right header fix
16f1b50 Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c15 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e Merge master into POC 930 (#1121)
2ff8d8d loggimg to investiagte extra GET calls (#1118)
1e99cf1 ETCD3.4.3 (#1110)
8addb44 set user agnet for hollow nodes and perf test clients (#1108)
1156bbc Add perf log to perf test and controller manager (#1107)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/up-poc930-080521-10k

- Density Test Result: success

PodStartupLatency: 
```
"data": {
        "Perc50": 1863.00916,
        "Perc90": 2768.231141,
        "Perc99": 4091.06059
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1909.72077,
        "Perc90": 2789.223187,
        "Perc99": 4235.790797
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 102.2,
  "perc90": 111.4,
  "perc99": 151.4,
  "max": 180.8
}
```



## 08/06/2021 [Scale-out][POC930] 1TP*1RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0806  
```
ecd69c6b5 (HEAD -> poc20210930-perf-0806, upstream/scale-out-poc-2021-0930, arktos-perf/poc20210930-perf-0806) Start informer after index was added
e6f4b6ef1 (arktos-perf/poc20210930-perf-0803) uses CopyConfigs to deep-copy config composite object
fc8673a02 bug fix: gc controller deletes pods as it cannot access node resources
ec21c44bf (arktos-perf/poc20210930-perf-0729) bug fix: unable to delete pods at hollow nodes
a2b7b5293 Add role for node-ipam-controller
63e7008e3 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941ae (arktos-perf/poc20210930-perf-0728) copy right header fix
16f1b508e Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c1597 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e5f Merge master into POC 930 (#1121)
2ff8d8de4 loggimg to investiagte extra GET calls (#1118)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-080621-1x1x25k

- Test Result-density: Test finished with fail error:
```
E0807 02:48:37.022170   22890 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 7.21538117s expected: 5s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1855.270586,
        "Perc90": 2815.021358,
        "Perc99": 7215.38117
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1885.168014,
        "Perc90": 3004.502254,
        "Perc99": 7317.197568
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 103.4,
  "perc90": 120.2,
  "perc99": 197.8,
  "max": 226.6
}
```



## 08/11/2021 [Scale-out][POC930] 2TP*2RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0806  
```
ecd69c6b5 (HEAD -> poc20210930-perf-0806, upstream/scale-out-poc-2021-0930, arktos-perf/poc20210930-perf-0806) Start informer after index was added
e6f4b6ef1 (arktos-perf/poc20210930-perf-0803) uses CopyConfigs to deep-copy config composite object
fc8673a02 bug fix: gc controller deletes pods as it cannot access node resources
ec21c44bf (arktos-perf/poc20210930-perf-0729) bug fix: unable to delete pods at hollow nodes
a2b7b5293 Add role for node-ipam-controller
63e7008e3 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941ae (arktos-perf/poc20210930-perf-0728) copy right header fix
16f1b508e Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c1597 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e5f Merge master into POC 930 (#1121)
2ff8d8de4 loggimg to investiagte extra GET calls (#1118)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-081121-2x2x25k

- [tenant: arktos] Test Result-density: Test finished with fail error:
```
E0812 02:23:48.757614    3802 clusterloader.go:221]   Status: Fail
E0812 02:23:48.757619    3802 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 10.123553901s expected: 5s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1928.117317,
        "Perc90": 4254.743634,
        "Perc99": 10123.553901
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2389.635258,
        "Perc90": 6700.131713,
        "Perc99": 9949.474826
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 104.2,
  "perc90": 144.2,
  "perc99": 165.2,
  "max": 212.8
}
```
- [tenant: zeta] Test Result-density: Test finished with fail error:
```
E0812 02:23:53.374513   12045 clusterloader.go:221]   Status: Fail
E0812 02:23:53.374518   12045 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 9.137562428s expected: 5s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1915.74634,
        "Perc90": 3525.170915,
        "Perc99": 9137.562428
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2250.369552,
        "Perc90": 6035.220474,
        "Perc99": 9062.337617
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 104.4,
  "perc90": 145.2,
  "perc99": 168.8,
  "max": 227.2
}
```


## 08/12/2021 [Scale-out][POC930] 1TP*1RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0812  
```
4b7eb083166 (HEAD -> poc20210930-perf-0812, arktos-perf/poc20210930-perf-0812) Reduce kubelet getting node requests.
b84d2a6ae4b (upstream/scale-out-poc-2021-0930) Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
495ebe5130e Revert changes to resyncCheckPeriod. It is not used in watch time out.
a704ddbbe56 (arktos-perf/poc20210930-perf-0811, poc20210930-perf-0811) Merge master PR 1129 (replace watch with list pods in node controller) - pick up UT changes.
669e5c10df7 Set watch as never expire
7f68baac03a PR 96117 - Disable watchcache for events 1.18
ecd69c6b5bc (arktos-perf/poc20210930-perf-0806, poc20210930-perf-0806) Start informer after index was added
e6f4b6ef1f4 (arktos-perf/poc20210930-perf-0803) uses CopyConfigs to deep-copy config composite object
fc8673a0209 bug fix: gc controller deletes pods as it cannot access node resources
ec21c44bf26 (arktos-perf/poc20210930-perf-0729) bug fix: unable to delete pods at hollow nodes
a2b7b5293c4 Add role for node-ipam-controller
63e7008e3e3 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941aebe (arktos-perf/poc20210930-perf-0728) copy right header fix
16f1b508eaf Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c159727 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-081221-1x1x25k

- Test Result-density: Test finished with fail error:
```
E0813 02:41:50.731908   12800 clusterloader.go:221]   Status: Fail
E0813 02:41:50.731913   12800 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 6.241544013s expected: 5s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1849.764339,
        "Perc90": 2737.235867,
        "Perc99": 6241.544013
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1841.003084,
        "Perc90": 2640.322459,
        "Perc99": 4667.066684
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 103.6,
  "perc90": 111.2,
  "perc99": 158.4,
  "max": 210.2
}
```


## 08/16/2021 [Scale-out][POC930] 1TP*1RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0816  
```
85c4948f2cb (HEAD -> poc20210930-perf-0816, upstream/scale-out-poc-2021-0930, arktos-perf/poc20210930-perf-0816) porting changes from community issue 77733 (#1151)
46089756785 Reduce kubelet getting node requests.
b84d2a6ae4b Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
495ebe5130e Revert changes to resyncCheckPeriod. It is not used in watch time out.
a704ddbbe56 (arktos-perf/poc20210930-perf-0811, poc20210930-perf-0811) Merge master PR 1129 (replace watch with list pods in node controller) - pick up UT changes.
669e5c10df7 Set watch as never expire
7f68baac03a PR 96117 - Disable watchcache for events 1.18
ecd69c6b5bc (arktos-perf/poc20210930-perf-0806, poc20210930-perf-0806) Start informer after index was added
e6f4b6ef1f4 (arktos-perf/poc20210930-perf-0803) uses CopyConfigs to deep-copy config composite object
fc8673a0209 bug fix: gc controller deletes pods as it cannot access node resources
ec21c44bf26 (arktos-perf/poc20210930-perf-0729) bug fix: unable to delete pods at hollow nodes
a2b7b5293c4 Add role for node-ipam-controller
63e7008e3e3 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941aebe (arktos-perf/poc20210930-perf-0728) copy right header fix
16f1b508eaf Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c159727 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e5f2f Merge master into POC 930 (#1121)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-081621-1x1x25k

- Test Result-density: Test finished with fail error:
```
E0817 03:04:51.494896   18827 clusterloader.go:221]   Status: Fail
E0817 03:04:51.494903   18827 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 5.975662871s expected: 5s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1862.467903,
        "Perc90": 2724.509024,
        "Perc99": 5975.662871
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1856.86419,
        "Perc90": 2657.809919,
        "Perc99": 4629.298857
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 103.8,
  "perc90": 110.8,
  "perc99": 164,
  "max": 197.6
}
```




## 08/17/2021 [Scale-out][POC930] 2TP*2RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0816  
```
85c4948f2cb (HEAD -> poc20210930-perf-0816, upstream/scale-out-poc-2021-0930, arktos-perf/poc20210930-perf-0816) porting changes from community issue 77733 (#1151)
46089756785 Reduce kubelet getting node requests.
b84d2a6ae4b Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
495ebe5130e Revert changes to resyncCheckPeriod. It is not used in watch time out.
a704ddbbe56 (arktos-perf/poc20210930-perf-0811, poc20210930-perf-0811) Merge master PR 1129 (replace watch with list pods in node controller) - pick up UT changes.
669e5c10df7 Set watch as never expire
7f68baac03a PR 96117 - Disable watchcache for events 1.18
ecd69c6b5bc (arktos-perf/poc20210930-perf-0806, poc20210930-perf-0806) Start informer after index was added
e6f4b6ef1f4 (arktos-perf/poc20210930-perf-0803) uses CopyConfigs to deep-copy config composite object
fc8673a0209 bug fix: gc controller deletes pods as it cannot access node resources
ec21c44bf26 (arktos-perf/poc20210930-perf-0729) bug fix: unable to delete pods at hollow nodes
a2b7b5293c4 Add role for node-ipam-controller
63e7008e3e3 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941aebe (arktos-perf/poc20210930-perf-0728) copy right header fix
16f1b508eaf Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c159727 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e5f2f Merge master into POC 930 (#1121)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-081721-1x1x25k

- [tenant: arktos] Test Result-density: Test finished with fail error:
```
E0818 00:27:12.294501   14624 clusterloader.go:221]   Status: Fail
E0818 00:27:12.294507   14624 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 6.59198245s expected: 5s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1872.543351,
        "Perc90": 2737.056435,
        "Perc99": 6591.98245
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1887.956645,
        "Perc90": 2975.651761,
        "Perc99": 6194.65866
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 103.8,
  "perc90": 119.4,
  "perc99": 159,
  "max": 243
}
```
- [tenant: zeta] Test Result-density: Test finished with fail error:
```
E0818 00:27:05.167437   27389 clusterloader.go:221]   Status: Fail
E0818 00:27:05.167441   27389 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 6.28700086s expected: 5s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1870.721801,
        "Perc90": 2732.194128,
        "Perc99": 6287.00086
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1883.449623,
        "Perc90": 2832.542762,
        "Perc99": 5975.803154
      },
      "unit": "ms",
```
SchedulingThroughput:
```

  "perc50": 103.8,
  "perc90": 116.2,
  "perc99": 166.4,
  "max": 216.2
}
```



## 08/18/2021 [Scale-out][POC930] 1TP*1RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0818  
```
dab6b1a10d0 (HEAD, arktos-perf/poc20210930-perf-0818) By randomize first update lease time, even out update lease requests.
85c4948f2cb (upstream/scale-out-poc-2021-0930, arktos-perf/poc20210930-perf-0816, poc20210930-perf-0818, poc20210930-perf-0816) porting changes from community issue 77733 (#1151)
46089756785 Reduce kubelet getting node requests.
b84d2a6ae4b Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
495ebe5130e Revert changes to resyncCheckPeriod. It is not used in watch time out.
a704ddbbe56 (arktos-perf/poc20210930-perf-0811, poc20210930-perf-0811) Merge master PR 1129 (replace watch with list pods in node controller) - pick up UT changes.
669e5c10df7 Set watch as never expire
7f68baac03a PR 96117 - Disable watchcache for events 1.18
ecd69c6b5bc (arktos-perf/poc20210930-perf-0806, poc20210930-perf-0806) Start informer after index was added
e6f4b6ef1f4 (arktos-perf/poc20210930-perf-0803) uses CopyConfigs to deep-copy config composite object
fc8673a0209 bug fix: gc controller deletes pods as it cannot access node resources
ec21c44bf26 (arktos-perf/poc20210930-perf-0729) bug fix: unable to delete pods at hollow nodes
a2b7b5293c4 Add role for node-ipam-controller
63e7008e3e3 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941aebe (arktos-perf/poc20210930-perf-0728) copy right header fix
16f1b508eaf Adopting PR 79370 - Migrate TaintManager to use watch for listing pods instead of expensive listing pods call. TODO - pick up UT.
a283c159727 PR 88131: Shrink mutation detection critical section liggitt @2020-02-14
18f188e5f2f Merge master into POC 930 (#1121)
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-081821-1x1x25k

- Test Result-density: Test finished with fail error:
```
E0819 03:12:09.350050   27061 clusterloader.go:221]   Status: Fail
E0819 03:12:09.350055   27061 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 6.039439259s expected: 5s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1854.503969,
        "Perc90": 2698.477189,
        "Perc99": 6039.439259
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1841.734209,
        "Perc90": 2641.359467,
        "Perc99": 4673.133704
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 104,
  "perc90": 113,
  "perc99": 164.4,
  "max": 215.2
}
```



## 08/20/2021 [Scale-out][POC930] 2TP*2RP*25k qps 50
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0820  
```
e0123559dd6 (HEAD, arktos-perf/poc20210930-perf-0820) Add constants to skip deleting latency pods or satuationn pods
7066ac70b83 add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
85c4948f2cb (upstream/scale-out-poc-2021-0930, arktos-perf/poc20210930-perf-0816, poc20210930-perf-0818, poc20210930-perf-0816) porting changes from community issue 77733 (#1151)
46089756785 Reduce kubelet getting node requests.
b84d2a6ae4b Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
495ebe5130e Revert changes to resyncCheckPeriod. It is not used in watch time out.
a704ddbbe56 (arktos-perf/poc20210930-perf-0811, poc20210930-perf-0811) Merge master PR 1129 (replace watch with list pods in node controller) - pick up UT changes.
669e5c10df7 Set watch as never expire
7f68baac03a PR 96117 - Disable watchcache for events 1.18
ecd69c6b5bc (arktos-perf/poc20210930-perf-0806, poc20210930-perf-0806) Start informer after index was added
e6f4b6ef1f4 (arktos-perf/poc20210930-perf-0803) uses CopyConfigs to deep-copy config composite object
fc8673a0209 bug fix: gc controller deletes pods as it cannot access node resources
ec21c44bf26 (arktos-perf/poc20210930-perf-0729) bug fix: unable to delete pods at hollow nodes
a2b7b5293c4 Add role for node-ipam-controller
63e7008e3e3 Set user agent for clients when talking to api servers in the partition - fix scale out client identity
62f5941aebe (arktos-perf/poc20210930-perf-0728) copy right header fix
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=50 --kube-api-burst=100" 
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: change pod latency threshold to 6s; skip deleting saturation pods; skip deleting latency pods
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-082021-1x1x25k

- [tenant: arktos] Test Result-density: Test finished with fail error:
```
E0820 21:39:43.155303   16628 clusterloader.go:221]   Status: Fail
E0820 21:39:43.155307   16628 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 6.827615689s expected: 6s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1853.351013,
        "Perc90": 2722.151033,
        "Perc99": 6827.615689
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1822.260466,
        "Perc90": 2619.64076,
        "Perc99": 4992.105344
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 51.8,
  "perc90": 54.8,
  "perc99": 79.6,
  "max": 104
}
```
- [tenant: zeta] Test Result-density: Test finished with fail error:
```
E0820 21:39:33.353287   14582 clusterloader.go:221]   Status: Fail
E0820 21:39:33.353291   14582 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 6.336461945s expected: 6s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1838.41623,
        "Perc90": 2706.205624,
        "Perc99": 6336.461945
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1817.006373,
        "Perc90": 2595.185493,
        "Perc99": 4622.631648
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 52,
  "perc90": 54.6,
  "perc99": 80.2,
  "max": 166.6
}
```



## 08/26/2021 [Scale-out][POC930] 1TP*1RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0826  
```
8f69d09b086 (HEAD -> poc20210930-perf-0826, arktos-perf/poc20210930-perf-0826) add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
be50da1e2f8 Add constants to skip deleting latency pods or satuationn pods (#1159)
7c688e5ca16 fix hack/install-etcd.sh error for linux when run hack/instal-etcd.sh or hack/update-etcd.sh, will get error below !!! [0825 02:03:27] Call tree: !!! [0825 02:03:27]  1: hack/update-etcd.sh:25 kube::etcd::install(...) !!! Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156   Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156. '((i<3-1))' exited with status 1
5ddd1ddf5ad Add "create_to_run" to pod latency"
8412e931551 Reduce perf test list all pods from API server cache
a19d13da409 Revert "Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections."
fdb3a9d069c Add trace for list/watch resync
85c4948f2cb (arktos-perf/poc20210930-perf-0816, poc20210930-perf-0818, poc20210930-perf-0816) porting changes from community issue 77733 (#1151)
46089756785 Reduce kubelet getting node requests.
b84d2a6ae4b Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
495ebe5130e Revert changes to resyncCheckPeriod. It is not used in watch time out.
a704ddbbe56 (arktos-perf/poc20210930-perf-0811, poc20210930-perf-0811) Merge master PR 1129 (replace watch with list pods in node controller) - pick up UT changes.
669e5c10df7 Set watch as never expire
7f68baac03a PR 96117 - Disable watchcache for events 1.18
ecd69c6b5bc (arktos-perf/poc20210930-perf-0806, poc20210930-perf-0806) Start informer after index was added
e6f4b6ef1f4 (arktos-perf/poc20210930-perf-0803) uses CopyConfigs to deep-copy config composite object
fc8673a0209 bug fix: gc controller deletes pods as it cannot access node resources
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-082621-1x1x25k

- Test Result-density: Test finished with success after we set threshold to 6s

PodStartupLatency: 
```
"data": {
        "Perc50": 1820.241071,
        "Perc90": 2651.612061,
        "Perc99": 5001.830268
      },
      "unit": "ms",

```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1925.994147,
        "Perc90": 3325.499119,
        "Perc99": 7255.82525
      },
      "unit": "ms",

```
SchedulingThroughput:
```
{
  "perc50": 106.2,
  "perc90": 224,
  "perc99": 299.2,
  "max": 364.6
}
```


## 09/01/2021 [Scale-out][POC930] 1TP*1RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0901  
```
4e47e9d92a6 (HEAD -> poc20210930-perf-0901, arktos-perf/poc20210930-perf-0901) add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
ab0c704f6e4 Add constants to skip deleting latency pods or satuationn pods
26b0e6c4344 (yb01/yb01-930-portcode) porting community perftest PR 1855 Add channel for events to PodStartupLatency
a4f8fdaf69b community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
5651252ad6e (upstream/scale-out-poc-2021-0930) Merge pull request #1165 from sonyafenge/fixETCDinstallerror
5ddd1ddf5ad Add "create_to_run" to pod latency"
702501938c8 (origin/fixETCDinstallerror, fixETCDinstallerror) fix hack/install-etcd.sh error for linux when run hack/instal-etcd.sh or hack/update-etcd.sh, will get error below !!! [0825 02:03:27] Call tree: !!! [0825 02:03:27]  1: hack/update-etcd.sh:25 kube::etcd::install(...) !!! Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156   Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156. '((i<3-1))' exited with status 1
8412e931551 Reduce perf test list all pods from API server cache
a19d13da409 Revert "Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections."
fdb3a9d069c Add trace for list/watch resync
85c4948f2cb (arktos-perf/poc20210930-perf-0816, poc20210930-perf-0818, poc20210930-perf-0816) porting changes from community issue 77733 (#1151)
46089756785 Reduce kubelet getting node requests.
b84d2a6ae4b (yb01/yb01-930-2) Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-090121-1x1x25k

- Test Result-density: Test finished with success after we set threshold to 6s

PodStartupLatency: 
```
"data": {
        "Perc50": 1824.482808,
        "Perc90": 2650.888123,
        "Perc99": 4876.353089
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1935.853261,
        "Perc90": 3165.411546,
        "Perc99": 7042.75745
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 106.2,
  "perc90": 223.8,
  "perc99": 304.2,
  "max": 367.6
}
```


## 09/02/2021 [Scale-out][POC930] 2TP*2RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0901  
```
4e47e9d92a6 (HEAD -> poc20210930-perf-0901, arktos-perf/poc20210930-perf-0901) add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
ab0c704f6e4 Add constants to skip deleting latency pods or satuationn pods
26b0e6c4344 (yb01/yb01-930-portcode) porting community perftest PR 1855 Add channel for events to PodStartupLatency
a4f8fdaf69b community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
5651252ad6e (upstream/scale-out-poc-2021-0930) Merge pull request #1165 from sonyafenge/fixETCDinstallerror
5ddd1ddf5ad Add "create_to_run" to pod latency"
702501938c8 (origin/fixETCDinstallerror, fixETCDinstallerror) fix hack/install-etcd.sh error for linux when run hack/instal-etcd.sh or hack/update-etcd.sh, will get error below !!! [0825 02:03:27] Call tree: !!! [0825 02:03:27]  1: hack/update-etcd.sh:25 kube::etcd::install(...) !!! Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156   Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156. '((i<3-1))' exited with status 1
8412e931551 Reduce perf test list all pods from API server cache
a19d13da409 Revert "Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections."
fdb3a9d069c Add trace for list/watch resync
85c4948f2cb (arktos-perf/poc20210930-perf-0816, poc20210930-perf-0818, poc20210930-perf-0816) porting changes from community issue 77733 (#1151)
46089756785 Reduce kubelet getting node requests.
b84d2a6ae4b (yb01/yb01-930-2) Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
495ebe5130e Revert changes to resyncCheckPeriod. It is not used in watch time out.
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150" 
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: change pod latency threshold to 6s; skip deleting saturation pods; skip deleting latency pods
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-090221-1x1x25k

- [tenant: arktos] Test Result-density: Test finished with Status: Fail
```
E0902 21:49:57.940801   16375 clusterloader.go:221]   Status: Fail
E0902 21:49:57.940805   16375 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 9.143108099s expected: 6s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1871.028412,
        "Perc90": 2904.951549,
        "Perc99": 9143.108099
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2462.078896,
        "Perc90": 6734.088267,
        "Perc99": 9548.794433
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 119.8,
  "perc90": 262.4,
  "perc99": 356.8,
  "max": 413.6
}
```
- [tenant: zeta] Test Result-density: Test finished with Status: Fail
```
E0902 21:50:30.151746   26270 clusterloader.go:221]   Status: Fail
E0902 21:50:30.151750   26270 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 8.271200995s expected: 6s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1866.508274,
        "Perc90": 2836.541837,
        "Perc99": 8271.200995
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2157.059386,
        "Perc90": 5682.357165,
        "Perc99": 8760.282799
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 110.4,
  "perc90": 240,
  "perc99": 334.8,
  "max": 391.2
}
```



## 09/08/2021 [Scale-out][POC930] 1TP*1RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0908 
```
1800a1869e1 (HEAD -> poc20210930-perf-0908) add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
d9914ff49e0 Add constants to skip deleting latency pods or satuationn pods (#1159)
c33ecf282be (upstream/scale-out-poc-2021-0930, arktos-perf/poc20210930-perf-0908) Add label name indexer to pod (#1169)
8f718d2fbde porting community perftest PR 1855 Add channel for events to PodStartupLatency
49596b7fc55 community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
5651252ad6e Merge pull request #1165 from sonyafenge/fixETCDinstallerror
5ddd1ddf5ad Add "create_to_run" to pod latency"
702501938c8 (origin/fixETCDinstallerror, fixETCDinstallerror) fix hack/install-etcd.sh error for linux when run hack/instal-etcd.sh or hack/update-etcd.sh, will get error below !!! [0825 02:03:27] Call tree: !!! [0825 02:03:27]  1: hack/update-etcd.sh:25 kube::etcd::install(...) !!! Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156   Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156. '((i<3-1))' exited with status 1
8412e931551 Reduce perf test list all pods from API server cache
a19d13da409 Revert "Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections."
fdb3a9d069c Add trace for list/watch resync
85c4948f2cb (arktos-perf/poc20210930-perf-0816, poc20210930-perf-0818, poc20210930-perf-0816) porting changes from community issue 77733 (#1151)
46089756785 Reduce kubelet getting node requests.
b84d2a6ae4b (yb01/yb01-930-2) Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections.
495ebe5130e Revert changes to resyncCheckPeriod. It is not used in watch time out.
a704ddbbe56 (arktos-perf/poc20210930-perf-0811, poc20210930-perf-0811) Merge master PR 1129 (replace watch with list pods in node controller) - pick up UT changes.
669e5c10df7 Set watch as never expire
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: change pod latency threshold to 6s; skip deleting saturation pods; skip deleting latency pods
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-090821-1x1x25k

- Test Result-density: Test finished with success after we set threshold to 6s

PodStartupLatency: 
```
"data": {
        "Perc50": 1805.453349,
        "Perc90": 2619.932866,
        "Perc99": 4511.688168
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 1900.034228,
        "Perc90": 3113.041004,
        "Perc99": 6894.458555
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 106.6,
  "perc90": 130.2,
  "perc99": 199.2,
  "max": 226.6
}
```




## 09/09/2021 [Scale-out][POC930] 2TP*2RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0909  
```
c4fcecf27bc (HEAD -> poc20210930-perf-0909, arktos-perf/poc20210930-perf-0909) add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
e8da0836410 Add constants to skip deleting latency pods or satuationn pods (#1159)
7c03ee6f668 add 5 minutes delay before cleanup resources
81cca9cd236 Increase log level for watch closing due to expiration
d30f5d7bcc1 Temporary increase pod cache size for density test in 25K cluster.
c33ecf282be (upstream/scale-out-poc-2021-0930) Add label name indexer to pod (#1169)
8f718d2fbde porting community perftest PR 1855 Add channel for events to PodStartupLatency
49596b7fc55 community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
5651252ad6e Merge pull request #1165 from sonyafenge/fixETCDinstallerror
5ddd1ddf5ad Add "create_to_run" to pod latency"
702501938c8 (origin/fixETCDinstallerror, fixETCDinstallerror) fix hack/install-etcd.sh error for linux when run hack/instal-etcd.sh or hack/update-etcd.sh, will get error below !!! [0825 02:03:27] Call tree: !!! [0825 02:03:27]  1: hack/update-etcd.sh:25 kube::etcd::install(...) !!! Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156   Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156. '((i<3-1))' exited with status 1
8412e931551 Reduce perf test list all pods from API server cache
a19d13da409 Revert "Increase watch timeout period. Trying to reduce impact on frequently re-establishing watch connections."
fdb3a9d069c Add trace for list/watch resync
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150" 
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: change pod latency threshold to 6s; skip deleting saturation pods; skip deleting latency pods
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-090921-1x1x25k

- [tenant: arktos] Test Result-density: Test finished with Status: Fail
```
E0910 00:22:03.703874    4624 clusterloader.go:221]   Status: Fail
E0910 00:22:03.703878    4624 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 9.890521923s expected: 6s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1830.458097,
        "Perc90": 2814.290098,
        "Perc99": 9890.521923
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2448.434348,
        "Perc90": 7856.327592,
        "Perc99": 11844.112978
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 110.2,
  "perc90": 148.2,
  "perc99": 178.6,
  "max": 205.2
}
```
- [tenant: zeta] Test Result-density: Test finished with Status: Fail
```
E0910 00:22:18.167961   26339 clusterloader.go:221]   Status: Fail
E0910 00:22:18.167966   26339 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 9.012538712s expected: 6s]
```

PodStartupLatency: 
```
"data": {
        "Perc50": 1851.907282,
        "Perc90": 2795.141373,
        "Perc99": 9012.538712
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2185.389878,
        "Perc90": 6834.90322,
        "Perc99": 11687.961996
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 107.2,
  "perc90": 148.2,
  "perc99": 162.6,
  "max": 239.8
}
```


## 09/13/2021 [Scale-out][POC930] 2TP*2RP*25k qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0913  
```
24ece4d66ad (HEAD -> poc20210930-perf-0913, arktos-perf/poc20210930-perf-0913) Reduce threshold of send bookmark event. But only does it for watcher that is very specific.
219d1abe081 Send fake bookmark event to client to reduce size of initEvents.
940c760a7e2 Add log for apiserver watch channel size
c4fcecf27bc (arktos-perf/poc20210930-perf-0909, poc20210930-perf-0909) add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
e8da0836410 Add constants to skip deleting latency pods or satuationn pods (#1159)
7c03ee6f668 add 5 minutes delay before cleanup resources
81cca9cd236 Increase log level for watch closing due to expiration
d30f5d7bcc1 Temporary increase pod cache size for density test in 25K cluster.
c33ecf282be (upstream/scale-out-poc-2021-0930) Add label name indexer to pod (#1169)
8f718d2fbde porting community perftest PR 1855 Add channel for events to PodStartupLatency
49596b7fc55 community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
5651252ad6e Merge pull request #1165 from sonyafenge/fixETCDinstallerror
5ddd1ddf5ad Add "create_to_run" to pod latency"
702501938c8 (origin/fixETCDinstallerror, fixETCDinstallerror) fix hack/install-etcd.sh error for linux when run hack/instal-etcd.sh or hack/update-etcd.sh, will get error below !!! [0825 02:03:27] Call tree: !!! [0825 02:03:27]  1: hack/update-etcd.sh:25 kube::etcd::install(...) !!! Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156   Error in /home/sonyali/go/src/k8s.io/arktos/hack/lib/etcd.sh:156. '((i<3-1))' exited with status 1
8412e931551 Reduce perf test list all pods from API server cache
...
```
- additional env var
```
KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150" 
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" 
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: change pod latency threshold to 6s; skip deleting saturation pods; skip deleting latency pods
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-091321-1x1x25k

- [tenant: arktos] Test Result-density: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1791.780279,
        "Perc90": 2542.478341,
        "Perc99": 2987.47201
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2124.362345,
        "Perc90": 6523.352902,
        "Perc99": 10869.129132
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 108.4,
  "perc90": 148.6,
  "perc99": 170.6,
  "max": 199.2
}
```
- [tenant: zeta] Test Result-density: Test finished with Status: Success

PodStartupLatency: 
```
"data": {
        "Perc50": 1792.584561,
        "Perc90": 2542.756798,
        "Perc99": 2964.703505
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2024.374624,
        "Perc90": 5420.023026,
        "Perc99": 9583.109323
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 107.4,
  "perc90": 148.2,
  "perc99": 168.6,
  "max": 209.2
}
```



## 09/14/2021 [Scale-out][POC930] 1TP*1RP*25k qps 150
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0914 
```
e1b7cd2d1fa (HEAD -> poc20210930-perf-0914, arktos-perf/poc20210930-perf-0914) update perftest tuningSets qpsLoad to 25
86d4d05208d update --target-ram-mb=1500000 when start apiserver
dc7402e5768 Reduce threshold of send bookmark event. But only does it for watcher that is very specific.
48d066ed10d Send fake bookmark event to client to reduce size of initEvents.
5189028f447 Add log for apiserver watch channel size
9143216213c add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
ee9f27920c7 Add constants to skip deleting latency pods or satuationn pods (#1159)
28df4b35c2a add 5 minutes delay before cleanup resources
6fa5b55189c Increase log level for watch closing due to expiration
c33ecf282be (upstream/scale-out-poc-2021-0930) Add label name indexer to pod (#1169)
8f718d2fbde porting community perftest PR 1855 Add channel for events to PodStartupLatency
49596b7fc55 community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
5651252ad6e Merge pull request #1165 from sonyafenge/fixETCDinstallerror
5ddd1ddf5ad Add "create_to_run" to pod latency"
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=150 --kube-api-burst=300"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: change pod latency threshold to 6s; skip deleting saturation pods; skip deleting latency pods
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-25k/arktos/poc930-091421-1x1x25k

- Test Result-density: Test finished with success after we set threshold to 6s

PodStartupLatency: 
```
"data": {
        "Perc50": 1816.77689,
        "Perc90": 2662.080838,
        "Perc99": 5529.433075
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 2144.578815,
        "Perc90": 5318.939241,
        "Perc99": 8253.679783
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 163.4,
  "perc90": 209.4,
  "perc99": 237,
  "max": 265
}
```



## 09/15/2021 [Scale-out][POC930] 1TP*1RP*30k qps 150
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0915 
```
b8929783669 (HEAD -> poc20210930-perf-0915, arktos-perf/poc20210930-perf-0915) update perftest tuningSets qpsLoad to 30
77d46a1bbfe update --target-ram-mb=1800000 when start apiserver, nodes num >= 30000
dc7402e5768 Reduce threshold of send bookmark event. But only does it for watcher that is very specific.
48d066ed10d Send fake bookmark event to client to reduce size of initEvents.
5189028f447 Add log for apiserver watch channel size
9143216213c add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
ee9f27920c7 Add constants to skip deleting latency pods or satuationn pods (#1159)
28df4b35c2a add 5 minutes delay before cleanup resources
6fa5b55189c Increase log level for watch closing due to expiration
c33ecf282be (upstream/scale-out-poc-2021-0930) Add label name indexer to pod (#1169)
8f718d2fbde porting community perftest PR 1855 Add channel for events to PodStartupLatency
49596b7fc55 community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
5651252ad6e Merge pull request #1165 from sonyafenge/fixETCDinstallerror
5ddd1ddf5ad Add "create_to_run" to pod latency"
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=150 --kube-api-burst=300"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: change pod latency threshold to 6s; skip deleting saturation pods; skip deleting latency pods
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-30k/arktos/poc930-091521-1x1x30k

- Test Result-density: Test finished with Status: Fail
```
E0915 19:51:31.426537   18980 clusterloader.go:221]   Status: Fail
E0915 19:51:31.426541   18980 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 6.962550064s expected: 6s]
```

PodStartupLatency: 
```

      "data": {
        "Perc50": 1830.498221,
        "Perc90": 2755.426461,
        "Perc99": 6962.550064
      },
      "unit": "ms",
```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 3460.608304,
        "Perc90": 7879.513122,
        "Perc99": 10653.584051
      },
      "unit": "ms",
```
SchedulingThroughput:
```
{
  "perc50": 175.4,
  "perc90": 203,
  "perc99": 258.8,
  "max": 1641.6
}
```



## 09/16/2021 [Scale-out][POC930] 1TP*1RP*35k qps 150
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/tree/poc20210930-perf-0916 
```
8dfdbbfb5b7 (HEAD -> poc20210930-perf-0916) update target-ram-mb = ${NUM_NODES} * 60
580c67e3607 update perftest tuningSets qpsLoad to 35
dc7402e5768 Reduce threshold of send bookmark event. But only does it for watcher that is very specific.
48d066ed10d Send fake bookmark event to client to reduce size of initEvents.
5189028f447 Add log for apiserver watch channel size
9143216213c add POD_STARTUP_LATENCY_THRESHOLD override for 25K_nodes (#1158)
ee9f27920c7 Add constants to skip deleting latency pods or satuationn pods (#1159)
28df4b35c2a add 5 minutes delay before cleanup resources
6fa5b55189c Increase log level for watch closing due to expiration
c33ecf282be (upstream/scale-out-poc-2021-0930) Add label name indexer to pod (#1169)
8f718d2fbde porting community perftest PR 1855 Add channel for events to PodStartupLatency
49596b7fc55 community perftest PR 1780: Migrate NewInformer to cache.ListerWatcher
5651252ad6e Merge pull request #1165 from sonyafenge/fixETCDinstallerror
5ddd1ddf5ad Add "create_to_run" to pod latency"
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=150 --kube-api-burst=300"
KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450"
KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=40000 --max-requests-inflight=80000"
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Additional perf config: change pod latency threshold to 6s; skip deleting saturation pods; skip deleting latency pods
```
--testoverrides=./testing/density/25k_nodes/override.yaml
--testoverrides=./testing/experiments/deleting_saturation_pods.yaml
--testoverrides=./testing/experiments/deleting_latency_pods.yaml
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-35k/arktos/poc930-091621-1x1x35k

- Test Result-density: Test finished with Status: Fail
```
E0916 20:07:57.093545   18130 clusterloader.go:221]   Status: Fail
E0916 20:07:57.093549   18130 clusterloader.go:223]   Errors: [namespace jieeyz-testns object latency-deployment-30 creation error: the server is currently unable to handle the request
…….
measurement call WaitForControlledPodsRunning - WaitForRunningLatencyDeployments error: 2 objects timed out: Deployments: arktos/01qlqx-testns/latency-deployment-0, arktos/01qlqx-testns/latency-deployment-2
measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 8.626109645s expected: 6s]

```

PodStartupLatency: 
```
"data": {
        "Perc50": 1866.946704,
        "Perc90": 2888.931091,
        "Perc99": 8626.109645
      },
      "unit": "ms",

```
SaturationPodStartupLatency:
```
"data": {
        "Perc50": 5716.501344,
        "Perc90": 11555.876429,
        "Perc99": 17591.731826
      },
      "unit": "ms",

```
SchedulingThroughput:
```
{
  "perc50": 179,
  "perc90": 216.4,
  "perc99": 295,
  "max": 383.2
}

```