## [Scale-up]Common Test Setup (specify specific test change below )
- build branch: scale-out-poc-2021-0430 - https://github.com/CentaurusInfra/arktos/tree/scale-out-poc-2021-0430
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
export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB KUBE_GCE_ZONE=us-west2-b MASTER_SIZE=n1-standard-32 NODE_SIZE=n1-standard-16 NUM_NODES=6 NODE_DISK_SIZE=200GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true ETCD_QUOTA_BACKEND_BYTES=8589934592 TEST_CLUSTER_LOG_LEVEL=--v=2 ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false SHARE_PARTITIONSERVER=false  LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBEMARK_NUM_NODES=500 KUBE_GCE_INSTANCE_PREFIX=release43021-500-scaleup KUBE_GCE_NETWORK=release43021-500-scaleup
```
- Cmd: 
```
GOPATH=$HOME/go nohup ./perf-tests/clusterloader2/run-e2e.sh --nodes=500 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark --report-dir=/home/sonyali/logs/perf-test/gce-500/arktos/release43021-500-scaleup --testconfig=testing/density/config.yaml --testconfig=testing/load/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml
```


## [Scale-out]Common Test Setup (specify specific test change below )
- build branch: scale-out-poc-2021-0430 - https://github.com/CentaurusInfra/arktos/tree/scale-out-poc-2021-0430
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
export KUBEMARK_NUM_NODES=15000 NUM_NODES=310 SCALEOUT_TP_COUNT=2 SCALEOUT_RP_COUNT=2 RUN_PREFIX=poc430-041621-2x2x15k

export MASTER_DISK_SIZE=1000GB MASTER_ROOT_DISK_SIZE=1000GB KUBE_GCE_ZONE=us-central1-b MASTER_SIZE=n1-highmem-96 NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=1000GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false ETCD_QUOTA_BACKEND_BYTES=8589934592 SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=200 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true TEST_CLUSTER_LOG_LEVEL=--v=2 HOLLOW_KUBELET_TEST_LOG_LEVEL=--v=2 SCALEOUT_CLUSTER=true 
```

- Perf Cmd: 
```
SCALEOUT_TEST_TENANT=arktos RUN_PREFIX=poc430-041621-2x2x15k PERF_LOG_DIR=/home/sonyali/logs/perf-test/gce-15000/arktos/${RUN_PREFIX}/${SCALEOUT_TEST_TENANT} nohup perf-tests/clusterloader2/run-e2e.sh --nodes=15000 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-proxy --report-dir=${PERF_LOG_DIR} --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml > ${PERF_LOG_DIR}/perf-run.log  2>&1  &

SCALEOUT_TEST_TENANT=zeta RUN_PREFIX=poc430-041621-2x2x15k PERF_LOG_DIR=/home/sonyali/logs/perf-test/gce-15000/arktos/${RUN_PREFIX}/${SCALEOUT_TEST_TENANT}  nohup perf-tests/clusterloader2/run-e2e.sh --nodes=15000 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-proxy --report-dir=${PERF_LOG_DIR} --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml > ${PERF_LOG_DIR}/perf-run.log  2>&1  &
```

## 03/23/2021 [Scale-up][POC430] 500 Nodes. QPSDoubleGCController=true
- Build and commit information: https://github.com/CentaurusInfra/arktos/commit/a42c1ec790d52b5e819bd46e417553c6ccd436ad
```
a42c1ec790d (HEAD, upstream/scale-out-poc-2021-0430) multiple RP support -2: reset controller for multiple RPs (#1041)
c2de593f126 support multiple RP - 1: kubemark structure update to support multiple RPs (#1035)
ae1f1c5e8a1 perftest: clusterloader has option not to access RPs (#1032)
a0a3e773753 Double GC/RS controller QPS. Guarded with feature gate. (#1034)
c427766c5d4 Add some log to perf-test tool. (#1033)
4a5b88adf15 fix kube controller command line args in 430 branch (#1031)
5cd61abdcea Merge pull request #1030 from yb01/yb01-430-bugfix
6f0ac6146be Fix issue 1023 (#1027)
6080ffcd57f Merge pull request #1029 from Sindica/scale-out-poc-2021-0430
72fcb917e1e fix kubelet permission issue in kube-up (#996)
a3946a29d05 Fix kube-proxy stop running issue in local scale up cluster
bf38a08a0f1 Enable serviceaccount & serviceaccount-token controller in RP local cluster (#1028)
9baa5ea55e9 Pick up PR 1001 from master branch (#1024)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/up-poc430-032321-500.

- Test Result-density
 
> Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1786.548118,
        "Perc90": 2485.297847,
        "Perc99": 2897.980331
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
        "Perc50": 1816.725577,
        "Perc90": 2512.774746,
        "Perc99": 2924.103983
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
  "max": 23.2
}
```

- Test Result-load

> Load test finished with success

- Unexpected error in perf-test log

> there are bunch of errors:
```
E0324 01:49:32.616332   25393 wait_for_pods.go:85] WaitForControlledPodsRunning: namespace(te45uo-testns), labelSelector(name=daemonset-0): 10 pods disappeared: daemonset-0-7gm5k, daemonset-0-gtqkt, daemonset-0-ws66c, daemonset-0-7dxzn, daemonset-0-qmpfw, daemonset-0-dh2g9, daemonset-0-ddjnq, daemonset-0-2qxlj, daemonset-0-l5x9b, daemonset-0-gqtwr
E0324 01:49:32.616376   25393 wait_for_pods.go:89] WaitForControlledPodsRunning: namespace(te45uo-testns), labelSelector(name=daemonset-0): 10 pods appeared: daemonset-0-rjsxv, daemonset-0-llldl, daemonset-0-8dlb6, daemonset-0-qcsql, daemonset-0-v82pj, daemonset-0-gw87j, daemonset-0-bv7sw, daemonset-0-75kqt, daemonset-0-snsms, daemonset-0-2k272
```

## 03/23/2021 [Scale-out][POC430] 2TP*2RP*500 Nodes. QPSDoubleGCController=true
- Build and commit information: https://github.com/CentaurusInfra/arktos/commit/a42c1ec790d52b5e819bd46e417553c6ccd436ad
```
a42c1ec multiple RP support -2: reset controller for multiple RPs (#1041)
c2de593 support multiple RP - 1: kubemark structure update to support multiple RPs (#1035)
ae1f1c5 perftest: clusterloader has option not to access RPs (#1032)
a0a3e77 Double GC/RS controller QPS. Guarded with feature gate. (#1034)
c427766 Add some log to perf-test tool. (#1033)
4a5b88a fix kube controller command line args in 430 branch (#1031)
5cd61ab Merge pull request #1030 from yb01/yb01-430-bugfix
6f0ac61 Fix issue 1023 (#1027)
6080ffc Merge pull request #1029 from Sindica/scale-out-poc-2021-0430
72fcb91 fix kubelet permission issue in kube-up (#996)
a3946a2 Fix kube-proxy stop running issue in local scale up cluster
bf38a08 Enable serviceaccount & serviceaccount-token controller in RP local cluster (#1028)
9baa5ea Pick up PR 1001 from master branch (#1024)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-500/arktos/poc430-032321-2tp2rpx500.

- Test Result-density
 
> Density test finished with success for both tp1 and tp2

- Test Result-load

> Load test finished with fail errors for tp1
```
E0324 04:13:22.127487   12230 clusterloader.go:223]   Errors: [measurement call WaitForControlledPodsRunning - WaitForRunningDaemonSets error: 5 objects timed out: DaemonSets: arktos/zerp7a-testns/daemonset-0, arktos/4hoa2x-testns/daemonset-0, arktos/6xmnez-testns/daemonset-0, arktos/99xkc1-testns/daemonset-0, arktos/w5l1i5-testns/daemonset-0
measurement call WaitForControlledPodsRunning - WaitForRunningDaemonSets error: 5 objects timed out: DaemonSets: arktos/zerp7a-testns/daemonset-0, arktos/4hoa2x-testns/daemonset-0, arktos/6xmnez-testns/daemonset-0, arktos/99xkc1-testns/daemonset-0, arktos/w5l1i5-testns/daemonset-0]
```
> Load test finished with fail errors for tp2
```
E0324 04:09:53.356255   12224 clusterloader.go:221]   Status: Fail
E0324 04:09:53.356262   12224 clusterloader.go:223]   Errors: [measurement call WaitForControlledPodsRunning - WaitForRunningDaemonSets error: 5 objects timed out: DaemonSets: zeta/curern-testns/daemonset-0, zeta/mmkjcp-testns/daemonset-0, zeta/v7kf0y-testns/daemonset-0, zeta/lyzz41-testns/daemonset-0, zeta/9mlbl5-testns/daemonset-0
measurement call WaitForControlledPodsRunning - WaitForRunningDaemonSets error: 5 objects timed out: DaemonSets: zeta/curern-testns/daemonset-0, zeta/mmkjcp-testns/daemonset-0, zeta/v7kf0y-testns/daemonset-0, zeta/lyzz41-testns/daemonset-0, zeta/9mlbl5-testns/daemonset-0]
```


## 03/30/2021 [Scale-out][POC430] 2TP*2RP*5000 Nodes QPSDoubleGCController=true
- Build and commit information: https://github.com/CentaurusInfra/arktos/commit/b393fc6654c71572893d81a3d5dc1f1bb5029cd7
```
b393fc6 ETCD3.4.3
85970ba Disable daemonset from perf-test: load testing (#1050)
f0d932b bug fix 1048: api server tsl handshake error with proxy server (#1051)
750bc35 Kubeup & Kubemark changes for multiple RPs.
a434f80 Perf test changes for multiple RPs.
1d890c1 Manual for local scale out cluster setup.
e064212 KCM/Scheduler/kubelet code changes for scale out 2RPs
949981c Script change to start scale out cluster in local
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
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-5000/arktos/poc430-033021-2x2x5000.

- Test Result-density
 
> TP1 Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1772.918184,
        "Perc90": 2544.082337,
        "Perc99": 2939.801529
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
        "Perc50": 1789.365938,
        "Perc90": 2490.816866,
        "Perc99": 2903.590543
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
  "perc90": 20.4,
  "perc99": 21.6,
  "max": 32.2
}
```
 
> TP2 Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1815.670457,
        "Perc90": 2566.168817,
        "Perc99": 2964.943164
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
        "Perc50": 1803.227357,
        "Perc90": 2500.013054,
        "Perc99": 2910.145741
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
  "perc90": 20.4,
  "perc99": 21.4,
  "max": 25.2
}
```


## 03/30/2021 [Scale-up][POC430] 500 Nodes QPSDoubleGCController=true
- Build and commit information: https://github.com/CentaurusInfra/arktos/commit/b393fc6654c71572893d81a3d5dc1f1bb5029cd7
```
b393fc6 ETCD3.4.3
85970ba Disable daemonset from perf-test: load testing (#1050)
f0d932b bug fix 1048: api server tsl handshake error with proxy server (#1051)
750bc35 Kubeup & Kubemark changes for multiple RPs.
a434f80 Perf test changes for multiple RPs.
1d890c1 Manual for local scale out cluster setup.
e064212 KCM/Scheduler/kubelet code changes for scale out 2RPs
949981c Script change to start scale out cluster in local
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
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-500/arktos/up-poc430-033021-500.
- Test Result-density
 
> Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1796.734133,
        "Perc90": 2557.721915,
        "Perc99": 2955.612485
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
        "Perc50": 1772.342906,
        "Perc90": 2480.590887,
        "Perc99": 2879.390078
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


## 03/31/2021 [Scale-out][POC430] 2TP*2RP*10k Nodes. QPSDoubleGCController=true
- Build and commit information: https://github.com/CentaurusInfra/arktos/commit/b393fc6654c71572893d81a3d5dc1f1bb5029cd7
```
b393fc6 ETCD3.4.3
85970ba Disable daemonset from perf-test: load testing (#1050)
f0d932b bug fix 1048: api server tsl handshake error with proxy server (#1051)
750bc35 Kubeup & Kubemark changes for multiple RPs.
a434f80 Perf test changes for multiple RPs.
1d890c1 Manual for local scale out cluster setup.
e064212 KCM/Scheduler/kubelet code changes for scale out 2RPs
949981c Script change to start scale out cluster in local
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
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/poc430-033121-2x2x10k.

- Test Result-density
 
> TP1 Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1826.698146,
        "Perc90": 2631.415175,
        "Perc99": 3726.777428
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
        "Perc50": 1858.40089,
        "Perc90": 2618.433942,
        "Perc99": 3664.037397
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
  "perc50": 20.4,
  "perc90": 20.8,
  "perc99": 26.8,
  "max": 33.2
}
```
 
> TP2 Density test finished with success:

PodStartupLatency:
```
{
      "data": {
        "Perc50": 1842.766456,
        "Perc90": 2640.914349,
        "Perc99": 3580.602394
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
        "Perc50": 1857.72169,
        "Perc90": 2598.030866,
        "Perc99": 3393.357887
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
  "perc99": 26,
  "max": 32.8
}
```


## 04/01/2021 [Scale-out][POC430] 2TP*2RP*10k Nodes. QPSDoubleGCController=true, QPSDoubleRSController=true
- Build and commit information: https://github.com/CentaurusInfra/arktos/commit/b393fc6654c71572893d81a3d5dc1f1bb5029cd7
```
b393fc6 ETCD3.4.3
85970ba Disable daemonset from perf-test: load testing (#1050)
f0d932b bug fix 1048: api server tsl handshake error with proxy server (#1051)
750bc35 Kubeup & Kubemark changes for multiple RPs.
a434f80 Perf test changes for multiple RPs.
1d890c1 Manual for local scale out cluster setup.
e064212 KCM/Scheduler/kubelet code changes for scale out 2RPs
949981c Script change to start scale out cluster in local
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
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/poc430-040121-2x2x10k.

- Test Result-density
 
> TP1 Density test finished with success:

PodStartupLatency:
```
"data": {
        "Perc50": 1834.248799,
        "Perc90": 2643.494253,
        "Perc99": 3782.61578
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 1208029.981685,
        "Perc90": 2233073.243429,
        "Perc99": 2495872.06266
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }      
      
```
SchedulingThroughput:
```
{
  "perc50": 31,
  "perc90": 32.8,
  "perc99": 37,
  "max": 52.4
}
```
 
> TP2 Density test finished with success:

PodStartupLatency:
```
"data": {
        "Perc50": 1820.068939,
        "Perc90": 2611.308797,
        "Perc99": 3543.446505
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 1190575.076611,
        "Perc90": 2202764.713581,
        "Perc99": 2447885.209062
      },
```
SchedulingThroughput:
```
{
  "perc50": 31,
  "perc90": 32.6,
  "perc99": 36.8,
  "max": 51.4
}
```
- Analysis

> SaturationPodStartupLatency is extremely high than normal. This data should be almost same or slightly low than PodStartupLatency.

> There are several error logs in perf-test, but only on tp1

```
error dialing sonyali@35.238.94.110:22: 'ssh: handshake failed: read tcp 10.128.0.20:48366->35.238.94.110:22: read: connection reset by peer', retrying
E0401 23:41:20.697360   25297 kubemark.go:68] error when trying to SSH to master machine. Skipping probe
```

## 04/05/2021 [Scale-out][POC430] 2TP*2RP*15k Nodes. QPSDoubleGCController=true
- Build and commit information: https://github.com/CentaurusInfra/arktos/commit/b393fc6654c71572893d81a3d5dc1f1bb5029cd7
```
b393fc6 ETCD3.4.3
85970ba Disable daemonset from perf-test: load testing (#1050)
f0d932b bug fix 1048: api server tsl handshake error with proxy server (#1051)
750bc35 Kubeup & Kubemark changes for multiple RPs.
a434f80 Perf test changes for multiple RPs.
1d890c1 Manual for local scale out cluster setup.
e064212 KCM/Scheduler/kubelet code changes for scale out 2RPs
949981c Script change to start scale out cluster in local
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
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-040521-2x2x15k.

- Test Result-density
 
> TP1 Density test finished with fail:
```
E0406 12:25:51.737738   11938 clusterloader.go:219] Test Finished
E0406 12:25:51.737744   11938 clusterloader.go:220]   Test: testing/density/config.yaml
E0406 12:25:51.737750   11938 clusterloader.go:221]   Status: Fail
E0406 12:25:51.737754   11938 clusterloader.go:223]   Errors: [measurement call WaitForControlledPodsRunning - WaitForRunningSaturationDeployments error: 100 objects timed out: Deployments: arktos/4vxkt0-testns/saturation-deployment-0, arktos/b293nm-testns/saturation-deployment-0, arktos/okfm3y-testns/saturation-deployment-0, arktos/pwtk0l-testns/saturation-deployment-0, arktos/4lwyp4-testns/saturation-deployment-0, arktos/ur10wl-testns/saturation-deployment-0, arktos/m1e2lm-testns/saturation-deployment-0, arktos/rj33i1-testns/saturation-deployment-0, arktos/l4ahlr-testns/saturation-deployment-0, arktos/u9fnvc-testns/saturation-deployment-0, arktos/zvljge-testns/saturation-deployment-0, arktos/eabb7l-testns/saturation-deployment-0, arktos/qzk9de-testns/saturation-deployment-0, arktos/t6yos6-testns/saturation-deployment-0, arktos/4vvwz4-testns/saturation-deployment-0, arktos/udwaa9-testns/saturation-deployment-0, arktos/vyxyk3-testns/saturation-deployment-0, arktos/yas9gb-testns/saturation-deployment-0, arktos/cmoaut-testns/saturation-deployment-0, arktos/rsw5ll-testns/saturation-deployment-0, arktos/eidxgr-testns/saturation-deployment-0, arktos/wno5rh-testns/saturation-deployment-0, arktos/i4lwbx-testns/saturation-deployment-0, arktos/u9jo0m-testns/saturation-deployment-0, arktos/3iaq0f-testns/saturation-deployment-0, arktos/spdbbe-testns/saturation-deployment-0, arktos/5i6nts-testns/saturation-deployment-0, arktos/l09u2d-testns/saturation-deployment-0, arktos/pqbprf-testns/saturation-deployment-0, arktos/3b24w2-testns/saturation-deployment-0, arktos/vx17tg-testns/saturation-deployment-0, arktos/v2rufi-testns/saturation-deployment-0, arktos/1tiaae-testns/saturation-deployment-0, arktos/jhg7m9-testns/saturation-deployment-0, arktos/4vdusd-testns/saturation-deployment-0, arktos/mf9vme-testns/saturation-deployment-0, arktos/y7vw6l-testns/saturation-deployment-0, arktos/lldvqp-testns/saturation-deployment-0, arktos/npn4ca-testns/saturation-deployment-0, arktos/hgq1m9-testns/saturation-deployment-0, arktos/lixiio-testns/saturation-deployment-0, arktos/rh0evp-testns/saturation-deployment-0, arktos/uul8nd-testns/saturation-deployment-0, arktos/y4706l-testns/saturation-deployment-0, arktos/linwdn-testns/saturation-deployment-0, arktos/qcorf2-testns/saturation-deployment-0, arktos/tjkvxf-testns/saturation-deployment-0, arktos/t20am0-testns/saturation-deployment-0, arktos/xkqkef-testns/saturation-deployment-0, arktos/40gjf8-testns/saturation-deployment-0, arktos/lu4jah-testns/saturation-deployment-0, arktos/pqgy2t-testns/saturation-deployment-0, arktos/qorfjw-testns/saturation-deployment-0, arktos/r71fjd-testns/saturation-deployment-0, arktos/t57n0g-testns/saturation-deployment-0, arktos/y92nig-testns/saturation-deployment-0, arktos/k9bce3-testns/saturation-deployment-0, arktos/juqmm9-testns/saturation-deployment-0, arktos/l7p84p-testns/saturation-deployment-0, arktos/1oibos-testns/saturation-deployment-0, arktos/4d8he3-testns/saturation-deployment-0, arktos/v047xz-testns/saturation-deployment-0, arktos/ydwggr-testns/saturation-deployment-0, arktos/2uq6va-testns/saturation-deployment-0, arktos/j53e7y-testns/saturation-deployment-0, arktos/jc3l94-testns/saturation-deployment-0, arktos/pglb2u-testns/saturation-deployment-0, arktos/srxq3v-testns/saturation-deployment-0, arktos/tv8fdm-testns/saturation-deployment-0, arktos/nstow7-testns/saturation-deployment-0, arktos/le5iij-testns/saturation-deployment-0, arktos/mhfp7m-testns/saturation-deployment-0, arktos/oglku9-testns/saturation-deployment-0, arktos/owk6ku-testns/saturation-deployment-0, arktos/v2jx3e-testns/saturation-deployment-0, arktos/tj5q8b-testns/saturation-deployment-0, arktos/gvjdnq-testns/saturation-deployment-0, arktos/wl5z4x-testns/saturation-deployment-0, arktos/9pyo75-testns/saturation-deployment-0, arktos/j9mchv-testns/saturation-deployment-0, arktos/v6p6k9-testns/saturation-deployment-0, arktos/vejfo9-testns/saturation-deployment-0, arktos/q8iity-testns/saturation-deployment-0, arktos/fcqxkr-testns/saturation-deployment-0, arktos/mv35ku-testns/saturation-deployment-0, arktos/nt19sd-testns/saturation-deployment-0, arktos/wfdpjb-testns/saturation-deployment-0, arktos/1tcr3e-testns/saturation-deployment-0, arktos/l2wjha-testns/saturation-deployment-0, arktos/vbf0e7-testns/saturation-deployment-0, arktos/kj4hqb-testns/saturation-deployment-0, arktos/l0uoqj-testns/saturation-deployment-0, arktos/mrd8hr-testns/saturation-deployment-0, arktos/pmniv2-testns/saturation-deployment-0, arktos/quos2z-testns/saturation-deployment-0, arktos/x082p2-testns/saturation-deployment-0, arktos/kftt3a-testns/saturation-deployment-0, arktos/n3dnym-testns/saturation-deployment-0, arktos/s47291-testns/saturation-deployment-0, arktos/yo6whz-testns/saturation-deployment-0
measurement call WaitForControlledPodsRunning - WaitForRunningLatencyDeployments error: 15000 objects timed out: Deployments: arktos/0tm40u-testns/latency-deployment-31, arktos/37s2v6-testns/latency-deployment-63, arktos/okfm3y-testns/latency-deployment-35, arktos/kftt3a-testns/latency-deployment-50, arktos/rh0evp-testns/latency-deployment-52, arktos/vx17tg-testns/latency-deployment-88, arktos/wl5z4x-testns/latency-deployment-99, arktos/37s2v6-testns/latency-deployment-77, arktos/4vvwz4-testns/latency-deployment-54, arktos/a1avmk-testns/latency-deployment-46, arktos/cuxv3w-testns/latency-deployment-87, arktos/y4706l-testns/latency-deployment-74, arktos/ur10wl-testns/latency-deployment-82, arktos/ydwggr-testns/latency-deployment-51, arktos/ebfx7v-testns/latency-deployment-15, arktos/mf9vme-testns/latency-deployment-87, arktos/rh0evp-testns/latency-deployment-92, arktos/t20am0-testns/latency-deployment-89, arktos/awxyps-testns/latency-deployment-90, arktos/l7p84p-testns/latency-deployment-89, arktos/mrd8hr-testns/latency-deployment-31, arktos/h3rris-testns/latency-deployment-89, arktos/8qlsq4-testns/latency-deployment-17, arktos/ddjnvx-testns/latency-deployment-91, arktos/e9fw2s-testns/latency-deployment-94, arktos/g8fyrz-testns/latency-deployment-4, arktos/40gjf8-testns/latency-deployment-93, arktos/e9fw2s-testns/latency-deployment-19, arktos/jhg7m9-testns/latency-deployment-67, arktos/l09u2d-testns/latency-deployment-49, arktos/azpueu-testns/latency-deployment-42, arktos/dlumon-testns/latency-deployment-67, arktos/lixiio-testns/latency-deployment-90, arktos/a1avmk-testns/latency-deployment-57, arktos/e9fw2s-testns/latency-deployment-11, arktos/pqgy2t-testns/latency-deployment-54, arktos/cuxv3w-testns/latency-deployment-18, arktos/em2ppj-testns/latency-deployment-70, arktos/mhfp7m-testns/latency-deployment-15, arktos/lldvqp-testns/latency-deployment-85, arktos/ydwggr-testns/latency-deployment-38, arktos/eg3jdl-testns/latency-deployment-40, arktos/mf9vme-testns/latency-deployment-18, arktos/0tm40u-testns/latency-deployment-56, arktos/g8fyrz-testns/latency-deployment-28, arktos/udwaa9-testns/latency-deployment-13, arktos/74jlhf-testns/latency-deployment-54, arktos/vejfo9-testns/latency-deployment-27, arktos/ydwggr-testns/latency-deployment-83, arktos/a5njdr-testns/latency-deployment-96, arktos/l09u2d-testns/latency-deployment-97, arktos/4vxkt0-testns/latency-deployment-8, arktos/54pvfs-testns/latency-deployment-79, arktos/mrd8hr-testns/latency-deployment-56, arktos/ur10wl-testns/latency-deployment-22, arktos/u9fnvc-testns/latency-deployment-21, arktos/248kk0-testns/latency-deployment-66, arktos/ddjnvx-testns/latency-deployment-2, arktos/ehkmvv-testns/latency-deployment-77, arktos/rh0evp-testns/latency-deployment-73, arktos/ehkmvv-testns/latency-deployment-63, arktos/gx31q3-testns/latency-deployment-71, arktos/v047xz-testns/latency-deployment-42, arktos/v2jx3e-testns/latency-deployment-40, arktos/ydwggr-testns/latency-deployment-65, arktos/2uq6va-testns/latency-deployment-25, arktos/3obe5f-testns/latency-deployment-5, arktos/4vxkt0-testns/latency-deployment-10, arktos/8mo6j6-testns/latency-deployment-67, arktos/3b24w2-testns/latency-deployment-43, arktos/9qzfu2-testns/latency-deployment-49, arktos/vyxyk3-testns/latency-deployment-21, arktos/y4706l-testns/latency-deployment-78, arktos/x082p2-testns/latency-deployment-14, arktos/54pvfs-testns/latency-deployment-36, arktos/kj4hqb-testns/latency-deployment-40, arktos/okfm3y-testns/latency-deployment-22, arktos/pwtk0l-testns/latency-deployment-33, arktos/4vxkt0-testns/latency-deployment-20, arktos/i4lwbx-testns/latency-deployment-34, arktos/pmniv2-testns/latency-deployment-23, arktos/wfdpjb-testns/latency-deployment-17, arktos/4botdm-testns/latency-deployment-88, arktos/e1cn2e-testns/latency-deployment-28, arktos/y4706l-testns/latency-deployment-47, arktos/juqmm9-testns/latency-deployment-1, arktos/3myhm1-testns/latency-deployment-96, arktos/9qzfu2-testns/latency-deployment-97, arktos/ddjnvx-testns/latency-deployment-68, arktos/h3rris-testns/latency-deployment-7, arktos/cgi5yj-testns/latency-deployment-10, arktos/okfm3y-testns/latency-deployment-82, arktos/9t2qab-testns/latency-deployment-26, arktos/b293nm-testns/latency-deployment-77, arktos/b293nm-testns/latency-deployment-63, arktos/ur10wl-testns/latency-deployment-35, arktos/linwdn-testns/latency-deployment-42, arktos/mf9vme-testns/latency-deployment-37, arktos/cgi5yj-testns/latency-deployment-20, arktos/cuxv3w-testns/latency-deployment-37, arktos/d8wi0z-testns/latency-deployment-90, arktos/y7vw6l-testns/latency-deployment-66, arktos/y92nig-testns/latency-deployment-44, arktos/b293nm-testns/latency-deployment-86, arktos/e39mqq-testns/latency-deployment-68, arktos/eabb7l-testns/latency-deployment-5, arktos/eabb7l-testns/latency-deployment-45, arktos/l09u2d-testns/latency-deployment-60, arktos/ur10wl-testns/latency-deployment-62, arktos/l0uoqj-testns/latency-deployment-67, arktos/n3dnym-testns/latency-deployment-75, arktos/tj5q8b-testns/latency-deployment-23, arktos/uul8nd-testns/latency-deployment-23, arktos/eag4vt-testns/latency-deployment-25, arktos/linwdn-testns/latency-deployment-58, arktos/mhfp7m-testns/latency-deployment-93, arktos/em2ppj-testns/latency-deployment-52, arktos/eyn84y-testns/latency-deployment-79, arktos/42vryj-testns/latency-deployment-18, arktos/mf9vme-testns/latency-deployment-7, arktos/oglku9-testns/latency-deployment-17, arktos/quos2z-testns/latency-deployment-79, arktos/4lwyp4-testns/latency-deployment-21, arktos/em2ppj-testns/latency-deployment-92, arktos/ur10wl-testns/latency-deployment-84, arktos/1tiaae-testns/latency-deployment-37, arktos/7wtrbg-testns/latency-deployment-8, arktos/ebfx7v-testns/latency-deployment-93, arktos/lu4jah-testns/latency-deployment-47, arktos/ehkmvv-testns/latency-deployment-86, arktos/ur10wl-testns/latency-deployment-29, arktos/0bsfdp-testns/latency-deployment-40, arktos/u9jo0m-testns/latency-deployment-26, arktos/vejfo9-testns/latency-deployment-4, arktos/yo6whz-testns/latency-deployment-91, arktos/42vryj-testns/latency-deployment-87, arktos/rh0evp-testns/latency-deployment-70, arktos/a5njdr-testns/latency-deployment-71, arktos/lu4jah-testns/latency-deployment-78, arktos/qzk9de-testns/latency-deployment-1, arktos/npn4ca-testns/latency-deployment-54, arktos/okfm3y-testns/latency-deployment-64, arktos/pglb2u-testns/latency-deployment-33, arktos/pqgy2t-testns/latency-deployment-2, arktos/98ldi7-testns/latency-deployment-45, arktos/e1cn2e-testns/latency-deployment-85, arktos/g0pboa-testns/latency-deployment-68, arktos/n3dnym-testns/latency-deployment-48, arktos/v047xz-testns/latency-deployment-58, arktos/40gjf8-testns/latency-deployment-15, arktos/k9bce3-testns/latency-deployment-23, arktos/rj33i1-testns/latency-deployment-99, arktos/v6p6k9-testns/latency-deployment-9, arktos/t57n0g-testns/latency-deployment-21,...
measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 50th percentile: got 20m51.696481042s expected: 5s]
E0406 12:25:51.738929   11938 clusterloader.go:225] --------------------------------------------------------------------------------
```

PodStartupLatency:
```
"data": {
        "Perc50": 1251696.481042,
        "Perc90": 2463259.100873,
        "Perc99": 2687185.104476
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 1114662.541825,
        "Perc90": 2047311.402513,
        "Perc99": 2338858.692868
      },            
```
SchedulingThroughput:
```
{
  "perc50": 19,
  "perc90": 20.8,
  "perc99": 32.8,
  "max": 61.4
}
```
 
> TP2 Density test finished with fail:
```
E0406 12:24:29.127206   12089 clusterloader.go:219] Test Finished
E0406 12:24:29.127212   12089 clusterloader.go:220]   Test: testing/density/config.yaml
E0406 12:24:29.127217   12089 clusterloader.go:221]   Status: Fail
E0406 12:24:29.127221   12089 clusterloader.go:223]   Errors: [measurement call WaitForControlledPodsRunning - WaitForRunningSaturationDeployments error: 52 objects timed out: Deployments: zeta/kxy0bx-testns/saturation-deployment-0, zeta/vt2rzu-testns/saturation-deployment-0, zeta/z08jyg-testns/saturation-deployment-0, zeta/v4kblz-testns/saturation-deployment-0, zeta/5o4x0b-testns/saturation-deployment-0, zeta/luq5gc-testns/saturation-deployment-0, zeta/tyxgdo-testns/saturation-deployment-0, zeta/wr8ve0-testns/saturation-deployment-0, zeta/jhbg9g-testns/saturation-deployment-0, zeta/tpw88g-testns/saturation-deployment-0, zeta/b0n5ql-testns/saturation-deployment-0, zeta/hzo48s-testns/saturation-deployment-0, zeta/tci3nn-testns/saturation-deployment-0, zeta/emobq8-testns/saturation-deployment-0, zeta/nax08b-testns/saturation-deployment-0, zeta/zx18tt-testns/saturation-deployment-0, zeta/74dvc0-testns/saturation-deployment-0, zeta/usdxml-testns/saturation-deployment-0, zeta/yzmpcn-testns/saturation-deployment-0, zeta/vy0qrc-testns/saturation-deployment-0, zeta/xpe7i8-testns/saturation-deployment-0, zeta/1gh0fj-testns/saturation-deployment-0, zeta/cn7tok-testns/saturation-deployment-0, zeta/6a5omg-testns/saturation-deployment-0, zeta/b527pa-testns/saturation-deployment-0, zeta/y6d8sd-testns/saturation-deployment-0, zeta/39b3hn-testns/saturation-deployment-0, zeta/rwy9r3-testns/saturation-deployment-0, zeta/xzaivc-testns/saturation-deployment-0, zeta/tt6d5j-testns/saturation-deployment-0, zeta/sz3onk-testns/saturation-deployment-0, zeta/tgubun-testns/saturation-deployment-0, zeta/wp9bk4-testns/saturation-deployment-0, zeta/tle1th-testns/saturation-deployment-0, zeta/tikdns-testns/saturation-deployment-0, zeta/vex7nz-testns/saturation-deployment-0, zeta/vvzk2j-testns/saturation-deployment-0, zeta/aevzv6-testns/saturation-deployment-0, zeta/m8581x-testns/saturation-deployment-0, zeta/tu3yiv-testns/saturation-deployment-0, zeta/wxy377-testns/saturation-deployment-0, zeta/zrjs53-testns/saturation-deployment-0, zeta/zwveuy-testns/saturation-deployment-0, zeta/vppqnm-testns/saturation-deployment-0, zeta/u6eqlt-testns/saturation-deployment-0, zeta/yuqrt4-testns/saturation-deployment-0, zeta/vth3ca-testns/saturation-deployment-0, zeta/y40y6b-testns/saturation-deployment-0, zeta/ycv90e-testns/saturation-deployment-0, zeta/yvfb9d-testns/saturation-deployment-0, zeta/1etzjm-testns/saturation-deployment-0, zeta/xlgxdh-testns/saturation-deployment-0
measurement call WaitForControlledPodsRunning - WaitForRunningLatencyDeployments error: 1557 objects timed out: Deployments: zeta/0s52j1-testns/latency-deployment-29, zeta/0yhpxc-testns/latency-deployment-65, zeta/0s52j1-testns/latency-deployment-10, zeta/0yhpxc-testns/latency-deployment-51, zeta/0yworu-testns/latency-deployment-43, zeta/6b9wf5-testns/latency-deployment-46, zeta/2befsf-testns/latency-deployment-63, zeta/1pejte-testns/latency-deployment-45, zeta/0yworu-testns/latency-deployment-67, zeta/1etzjm-testns/latency-deployment-23, zeta/1qhrea-testns/latency-deployment-99, zeta/0yhpxc-testns/latency-deployment-60, zeta/0yworu-testns/latency-deployment-34, zeta/39b3hn-testns/latency-deployment-46, zeta/27biwg-testns/latency-deployment-65, zeta/2befsf-testns/latency-deployment-13, zeta/27biwg-testns/latency-deployment-51, zeta/0s52j1-testns/latency-deployment-79, zeta/0yhpxc-testns/latency-deployment-61, zeta/1qhrea-testns/latency-deployment-3, zeta/1pejte-testns/latency-deployment-28, zeta/0yhpxc-testns/latency-deployment-97, zeta/0s52j1-testns/latency-deployment-59, zeta/1qhrea-testns/latency-deployment-48, zeta/3twzg4-testns/latency-deployment-40, zeta/0s52j1-testns/latency-deployment-93, zeta/1etzjm-testns/latency-deployment-45, zeta/39b3hn-testns/latency-deployment-83, zeta/27biwg-testns/latency-deployment-5, zeta/2befsf-testns/latency-deployment-90, zeta/2c1rdw-testns/latency-deployment-15, zeta/3twzg4-testns/latency-deployment-18, zeta/1pejte-testns/latency-deployment-23, zeta/27biwg-testns/latency-deployment-61, zeta/2befsf-testns/latency-deployment-78, zeta/0yworu-testns/latency-deployment-62, zeta/27biwg-testns/latency-deployment-97, zeta/0yworu-testns/latency-deployment-92, zeta/3twzg4-testns/latency-deployment-9, zeta/1etzjm-testns/latency-deployment-5, zeta/2c1rdw-testns/latency-deployment-50, zeta/2ks27y-testns/latency-deployment-38, zeta/0yworu-testns/latency-deployment-41, zeta/39b3hn-testns/latency-deployment-54, zeta/0s52j1-testns/latency-deployment-94, zeta/1etzjm-testns/latency-deployment-44, zeta/27biwg-testns/latency-deployment-56, zeta/0yhpxc-testns/latency-deployment-88, zeta/2befsf-testns/latency-deployment-1, zeta/1etzjm-testns/latency-deployment-14, zeta/2befsf-testns/latency-deployment-7, zeta/3twzg4-testns/latency-deployment-99, zeta/2befsf-testns/latency-deployment-24, zeta/0yhpxc-testns/latency-deployment-56, zeta/27biwg-testns/latency-deployment-88, zeta/0s52j1-testns/latency-deployment-89, zeta/4v0b0t-testns/latency-deployment-17, zeta/1gh0fj-testns/latency-deployment-25, zeta/0yhpxc-testns/latency-deployment-5, zeta/39b3hn-testns/latency-deployment-58, zeta/2befsf-testns/latency-deployment-20, zeta/3wq3a2-testns/latency-deployment-42, zeta/1pejte-testns/latency-deployment-44, zeta/0yworu-testns/latency-deployment-21, zeta/1qhrea-testns/latency-deployment-18, zeta/39b3hn-testns/latency-deployment-26, zeta/3wq3a2-testns/latency-deployment-19, zeta/1pejte-testns/latency-deployment-14, zeta/1qhrea-testns/latency-deployment-40, zeta/3wq3a2-testns/latency-deployment-85, zeta/3twzg4-testns/latency-deployment-0, zeta/2befsf-testns/latency-deployment-77, zeta/3twzg4-testns/latency-deployment-48, zeta/45g4bk-testns/latency-deployment-85, zeta/0s52j1-testns/latency-deployment-35, zeta/2c1rdw-testns/latency-deployment-84, zeta/1gh0fj-testns/latency-deployment-74, zeta/1gh0fj-testns/latency-deployment-81, zeta/1gh0fj-testns/latency-deployment-16, zeta/45g4bk-testns/latency-deployment-19, zeta/0s52j1-testns/latency-deployment-22, zeta/45g4bk-testns/latency-deployment-42, zeta/39b3hn-testns/latency-deployment-55, zeta/1gh0fj-testns/latency-deployment-47, zeta/0yhpxc-testns/latency-deployment-0, zeta/1qhrea-testns/latency-deployment-27, zeta/27biwg-testns/latency-deployment-76, zeta/1pejte-testns/latency-deployment-93, zeta/27biwg-testns/latency-deployment-96, zeta/1pejte-testns/latency-deployment-59, zeta/1etzjm-testns/latency-deployment-10, zeta/1etzjm-testns/latency-deployment-29, zeta/0s52j1-testns/latency-deployment-28, zeta/3twzg4-testns/latency-deployment-5, zeta/1etzjm-testns/latency-deployment-73, zeta/1etzjm-testns/latency-deployment-9, zeta/0yworu-testns/latency-deployment-15, zeta/0yhpxc-testns/latency-deployment-96, zeta/0yhpxc-testns/latency-deployment-76, zeta/1etzjm-testns/latency-deployment-79, zeta/2ks27y-testns/latency-deployment-85, zeta/2ks27y-testns/latency-deployment-19, zeta/2c1rdw-testns/latency-deployment-62, zeta/2befsf-testns/latency-deployment-25, zeta/2ks27y-testns/latency-deployment-42, zeta/2c1rdw-testns/latency-deployment-92, zeta/0s52j1-testns/latency-deployment-23, zeta/27biwg-testns/latency-deployment-9, zeta/0yworu-testns/latency-deployment-50, zeta/1gh0fj-testns/latency-deployment-24, zeta/2befsf-testns/latency-deployment-3, zeta/0s52j1-testns/latency-deployment-45, zeta/1etzjm-testns/latency-deployment-93, zeta/45g4bk-testns/latency-deployment-38, zeta/1pejte-testns/latency-deployment-10, zeta/1etzjm-testns/latency-deployment-59, zeta/1gh0fj-testns/latency-deployment-77,....
measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 14m9.419823687s expected: 5s]
E0406 12:24:29.127363   12089 clusterloader.go:225] --------------------------------------------------------------------------------
```

PodStartupLatency:
```
"data": {
        "Perc50": 2348.759171,
        "Perc90": 849419.823687,
        "Perc99": 1090369.19997
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 456731.647184,
        "Perc90": 916855.430345,
        "Perc99": 1104196.674281
      },
```
SchedulingThroughput:
```
{
  "perc50": 20.2,
  "perc90": 22,
  "perc99": 34.8,
  "max": 57
}
```


## 04/06/2021 [Scale-out][POC430] 1TP*1RP*15k Nodes. QPSDoubleGCController=true
- Build and commit information: https://github.com/CentaurusInfra/arktos/commit/6279a553aaaf3afa285cfcefcd316beeb02d2478
```
80c82f3 fix rp server failed to collect pprof error (#1058)
9b88c2f scheduler binder searches node from all RPs (#1063)
b393fc6 ETCD3.4.3
85970ba Disable daemonset from perf-test: load testing (#1050)
f0d932b bug fix 1048: api server tsl handshake error with proxy server (#1051)
750bc35 Kubeup & Kubemark changes for multiple RPs.
a434f80 Perf test changes for multiple RPs.
1d890c1 Manual for local scale out cluster setup.
e064212 KCM/Scheduler/kubelet code changes for scale out 2RPs
949981c Script change to start scale out cluster in local
8e5c308 Double GC/RS controller QPS. Guarded with feature gate. (#1037)
488f134 Fix reference links in ControllerFramework.md (#1022)
c1a3802 Fix GC controller delete pod issue for multi-tenancy (#1026)
f41ff29 Fix issue 1023 (#1027)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-040621-1x1x15k.

- Test Result-density
 
> TP1 Density test finished with success:

PodStartupLatency:
```
"data": {
        "Perc50": 1818.621608,
        "Perc90": 2618.664776,
        "Perc99": 4442.431104
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 1859.907488,
        "Perc90": 2682.057015,
        "Perc99": 4339.077692
      },
```
SchedulingThroughput:
```
{
  "perc50": 21,
  "perc90": 22,
  "perc99": 28,
  "max": 46.4
}
```


## 04/15/2021 [Scale-out][POC430] 1TP*1RP*10k Nodes. QPSDoubleGCController=true,QPSDoubleRSController=true
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-04-13-2021 
```
cfe9abc Revert "trace around scheduler queue OPs"
7d652b4 minor fix up
4865c9e trace around scheduler queue OPs
ca97daf minor fix up
92e3a72 Merge pull request #86046 from ahg-g/ahg1-affinity
577798e Merge pull request #85862 from ahg-g/ahg-antiAffinity
78a1259 Merge pull request #78009 from hainesc/develop
14cf13d Merge pull request #81346 from mrkm4ntr/fits-on-node-fast-path
201c544 Merge pull request #85030 from ahg-g/ahg-nodestoscore
84bb538 Merge pull request #80533 from alculquicondor/refactor/find_nodes
75a4fb2  fix UT that missed in PR 1062 (#1075)
e2b1d80 Force setting nodes to be evaluated as 500. (#1072)
eae8229 reduce log entries for informational logs (#1074)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/poc430-041521-1x1x10k.

- Test Result-density: Test finished with success
 
PodStartupLatency:
```
"data": {
        "Perc50": 1828.048451,
        "Perc90": 2607.464966,
        "Perc99": 3169.972754
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 1929.211404,
        "Perc90": 3215.696135,
        "Perc99": 5992.242924
      },
```
SchedulingThroughput:
```
{
  "perc50": 40.8,
  "perc90": 42.6,
  "perc99": 52.8,
  "max": 72.8
}
```


## 04/16/2021 [Scale-out][POC430] 2TP*2RP*15k Nodes. QPSDoubleGCController=true, kube-controller-qps:40
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-04-13-2021 
```
cfe9abc Revert "trace around scheduler queue OPs"
7d652b4 minor fix up
4865c9e trace around scheduler queue OPs
ca97daf minor fix up
92e3a72 Merge pull request #86046 from ahg-g/ahg1-affinity
577798e Merge pull request #85862 from ahg-g/ahg-antiAffinity
78a1259 Merge pull request #78009 from hainesc/develop
14cf13d Merge pull request #81346 from mrkm4ntr/fits-on-node-fast-path
201c544 Merge pull request #85030 from ahg-g/ahg-nodestoscore
84bb538 Merge pull request #80533 from alculquicondor/refactor/find_nodes
75a4fb2  fix UT that missed in PR 1062 (#1075)
e2b1d80 Force setting nodes to be evaluated as 500. (#1072)
eae8229 reduce log entries for informational logs (#1074)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-041621-2x2x15k

- Test Result-density: run is manually stopped per schedulingthroughput is not good as expected.
 


## 04/20/2021 [Scale-out][POC430] 4TP*2RP*15k Nodes. QPSDoubleGCController=true
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-04-13-2021 
```
cfe9abc Revert "trace around scheduler queue OPs"
7d652b4 minor fix up
4865c9e trace around scheduler queue OPs
ca97daf minor fix up
92e3a72 Merge pull request #86046 from ahg-g/ahg1-affinity
577798e Merge pull request #85862 from ahg-g/ahg-antiAffinity
78a1259 Merge pull request #78009 from hainesc/develop
14cf13d Merge pull request #81346 from mrkm4ntr/fits-on-node-fast-path
201c544 Merge pull request #85030 from ahg-g/ahg-nodestoscore
84bb538 Merge pull request #80533 from alculquicondor/refactor/find_nodes
75a4fb2  fix UT that missed in PR 1062 (#1075)
e2b1d80 Force setting nodes to be evaluated as 500. (#1072)
eae8229 reduce log entries for informational logs (#1074)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k

- Test Result-density
> tp1: density passed with success
PodStartupLatency:
```
"data": {
        "Perc50": 1857.260431,
        "Perc90": 2670.729143,
        "Perc99": 3914.572632
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 2699.148183,
        "Perc90": 5054.587711,
        "Perc99": 8280.531045
      },
```
SchedulingThroughput:
```
{
  "perc50": 20.6,
  "perc90": 22,
  "perc99": 23,
  "max": 25.8
}
```

> tp2: density passed with success 
PodStartupLatency:
```
"data": {
        "Perc50": 1853.79794,
        "Perc90": 2647.615643,
        "Perc99": 3474.451728
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 2251.666137,
        "Perc90": 3584.809414,
        "Perc99": 4908.4684
      },
```
SchedulingThroughput:
```
{
  "perc50": 20.4,
  "perc90": 22,
  "perc99": 23.4,
  "max": 27.2
}
```
> tp3: density failed with error: 
```
writing to file /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/peter/34.69.147.104_kube-controller-manager_MemoryProfile_density_2021-04-20T23:03:14Z.pprof error: open /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/peter/34.69.147.104_kube-controller-manager_MemoryProfile_density_2021-04-20T23:03:14Z.pprof: too many open files
writing to file /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/peter/34.69.147.104_kube-controller-manager_MemoryProfile_density_2021-04-20T23:38:14Z.pprof error: open /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/peter/34.69.147.104_kube-controller-manager_MemoryProfile_density_2021-04-20T23:38:14Z.pprof: too many open files]
E0421 01:38:08.093647   24157 clusterloader.go:225] --------------------------------------------------------------------------------
Failed to create JUnit report file: /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/peter/junit.xml
        open /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/peter/junit.xml: too many open files
Failed to generate JUnit report data:
        invalid argumentF0421 01:38:08.094701   24157 clusterloader.go:333] 1 tests have failed!
```
PodStartupLatency:
```
I0420 22:30:05.946073   24157 phase_latency.go:127] PodStartupLatency: perc50: 1.768577709s, perc90: 2.535125185s, perc99: 3.178987793s
E0420 22:30:05.946086   24157 pod_startup_latency.go:167] PodStartupLatency: labelSelector(group = latency): pod startup: too high latency 99th percentile: got 24.948014332s expected: 5s
I0420 22:30:05.946197   24157 simple_test_executor.go:162] Step "Collecting pod startup latency" ended
W0420 22:30:05.946205   24157 simple_test_executor.go:165] Got errors during step execution: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 24.948014332s expected: 5s]
```


> tp4: density failed with error: 

```
writing to file /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/zeta/34.69.147.104_kube-controller-manager_MemoryProfile_density_2021-04-20T23:03:15Z.pprof error: open /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/zeta/34.69.147.104_kube-controller-manager_MemoryProfile_density_2021-04-20T23:03:15Z.pprof: too many open files
writing to file /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/zeta/34.69.147.104_kube-controller-manager_MemoryProfile_density_2021-04-20T23:38:15Z.pprof error: open /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/zeta/34.69.147.104_kube-controller-manager_MemoryProfile_density_2021-04-20T23:38:15Z.pprof: too many open files]
E0421 01:35:44.248995   24311 clusterloader.go:225] --------------------------------------------------------------------------------
Failed to create JUnit report file: /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/zeta/junit.xml
        open /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042021-4x2x15k/zeta/junit.xml: too many open files
Failed to generate JUnit report data:
        invalid argumentF0421 01:35:44.250039   24311 clusterloader.go:333] 1 tests have failed!
```
PodStartupLatency:
```
I0420 22:27:37.902458   24311 phase_latency.go:127] PodStartupLatency: perc50: 1.060818408s, perc90: 1.810977685s, perc99: 2.439922883s
I0420 22:27:37.902575   24311 simple_test_executor.go:162] Step "Collecting pod startup latency" ended
```


## 04/21/2021 [Scale-out][POC430] 4TP*2RP*15k Nodeswith GC double QPS and increasing apiserver requests-inflight
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/tree/poc-perftest-04-21-2021 
```
58d287b CalculateInterPodAffinityPriority.processNode uses slice instead of map
f74a865 getTPMapMatchingExistingAntiAffinity.processNode uses slice instead of map
1a0a574 use slice of node shapshot to replace tree structure
cfe9abc Revert "trace around scheduler queue OPs"
7d652b4 minor fix up
4865c9e trace around scheduler queue OPs
ca97daf minor fix up
92e3a72 Merge pull request #86046 from ahg-g/ahg1-affinity
577798e Merge pull request #85862 from ahg-g/ahg-antiAffinity
78a1259 Merge pull request #78009 from hainesc/develop
14cf13d Merge pull request #81346 from mrkm4ntr/fits-on-node-fast-path
201c544 Merge pull request #85030 from ahg-g/ahg-nodestoscore
84bb538 Merge pull request #80533 from alculquicondor/refactor/find_nodes
75a4fb2  fix UT that missed in PR 1062 (#1075)
e2b1d80 Force setting nodes to be evaluated as 500. (#1072)
eae8229 reduce log entries for informational logs (#1074)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-15000/arktos/poc430-042121-4x2x15k

- Test Result-density: perf-test terminated manually per the results is almost  same as 04/20/2021 [Scale-out][POC430] run. 



## 04/22/2021 [Scale-out][POC430] 1TP*1RP*20k Nodes with GC/RS double QPS and increasing apiserver requests-inflight
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-04-13-2021  
```
cfe9abc Revert "trace around scheduler queue OPs"
7d652b4 minor fix up
4865c9e trace around scheduler queue OPs
ca97daf minor fix up
92e3a72 Merge pull request #86046 from ahg-g/ahg1-affinity
577798e Merge pull request #85862 from ahg-g/ahg-antiAffinity
78a1259 Merge pull request #78009 from hainesc/develop
14cf13d Merge pull request #81346 from mrkm4ntr/fits-on-node-fast-path
201c544 Merge pull request #85030 from ahg-g/ahg-nodestoscore
84bb538 Merge pull request #80533 from alculquicondor/refactor/find_nodes
75a4fb2  fix UT that missed in PR 1062 (#1075)
e2b1d80 Force setting nodes to be evaluated as 500. (#1072)
eae8229 reduce log entries for informational logs (#1074)
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-20000/arktos/poc430-042221-1x1x20k

- Test Result-density: perf-test terminated manually per scheduler_pending_pods keep climbing and reach 150K. 


## 04/23/2021 [Scale-out][POC430] 1TP*1RP*10k Nodes with kube-scheduler back-port and qps 2000
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-04-23-2021  
```
73b0517 Make update
5b25442 Adopting e2e to Arktos
31fea92 Remove scheduler/algorithm/priorities/util package
f31a1fb Pick k8s PR 86983 - Remove test/e2e dependency on scheduler/predicates package Due to scheduler backporting make quick-release dependencies. + dup log code to remove cycle dependencies
6d21b97 Pick k8s PR 81043 - Add new flag for whitelisting node taints Due to scheduler backporting make quick release dependencies.
1ae12d3 Pick k8s PR 79879 - [e2e] Refactor andMove node related methods to framework/node package [1] Due to scheduler backporting make quick-release dependencies.
12d2a04 Fix perf-test clusterloader metrics - add back DeprecatedSchedulingLatencyName
2454598 Force setting nodes to be evaluated as 500. (#1072)
69a324e ETCD3.4.3
23b7426 Kubeup & Kubemakr changes for multiple RPs.
57591fe Perf test changes for multiple RPs.
526f2bb Arktos: Manual for local scale out cluster setup.
dc10164 Multi-tenancy changes in scheduler binder
...
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/newscheduler-042321-1x1x10k-qps2k

- Test Result-density: failed with the errors below.
```
Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 50th percentile: got 5.234670136s expected: 5s]
``` 
PodStartupLatency:
```
"data": {
        "Perc50": 5234.670136,
        "Perc90": 11202.54962,
        "Perc99": 14710.537753
      },
```
SaturationPodStartupLatency
```
 "data": {
        "Perc50": 637288.05149,
        "Perc90": 1152092.644907,
        "Perc99": 1260375.376913
      },
```
SchedulingThroughput:
```
{
  "perc50": 183,
  "perc90": 468.8,
  "perc99": 646.2,
  "max": 701.6
}
```


## 04/23/2021 [Scale-out][POC430] 1TP*1RP*10k Nodes with kube-scheduler back-port and qps 200
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-04-23-2021  
```
73b0517 Make update
5b25442 Adopting e2e to Arktos
31fea92 Remove scheduler/algorithm/priorities/util package
f31a1fb Pick k8s PR 86983 - Remove test/e2e dependency on scheduler/predicates package Due to scheduler backporting make quick-release dependencies. + dup log code to remove cycle dependencies
6d21b97 Pick k8s PR 81043 - Add new flag for whitelisting node taints Due to scheduler backporting make quick release dependencies.
1ae12d3 Pick k8s PR 79879 - [e2e] Refactor andMove node related methods to framework/node package [1] Due to scheduler backporting make quick-release dependencies.
12d2a04 Fix perf-test clusterloader metrics - add back DeprecatedSchedulingLatencyName
2454598 Force setting nodes to be evaluated as 500. (#1072)
69a324e ETCD3.4.3
23b7426 Kubeup & Kubemakr changes for multiple RPs.
57591fe Perf test changes for multiple RPs.
526f2bb Arktos: Manual for local scale out cluster setup.
dc10164 Multi-tenancy changes in scheduler binder
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=200 --kube-api-burst=400" KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=600" KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/newsche-042321-1x1x10k-qps200

- Test Result-density: failed with errors:
```
E0424 00:20:00.519037    8132 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 12.335699915s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 4942.059789,
        "Perc90": 12335.699915,
        "Perc99": 16393.893615
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 9063.225659,
        "Perc90": 20015.069323,
        "Perc99": 34070.202227
      },
```
SchedulingThroughput:
```
{
  "perc50": 204.4,
  "perc90": 311,
  "perc99": 558.8,
  "max": 588.8
}
```


## 04/27/2021 [Scale-out][POC430] 4TP*2RP*15k Nodes with kube-scheduler back-port and qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-04-27-2021  
```
bfe18e4 fix scheduler error: event_recorder.go:55] Could not construct reference to: '<nil>' due to: 'can't reference a nil object'
0e372a1 fix error: User "system:kube-scheduler" cannot create resource "events"
73b0517 Make update
5b25442 Adopting e2e to Arktos
31fea92 Remove scheduler/algorithm/priorities/util package
f31a1fb Pick k8s PR 86983 - Remove test/e2e dependency on scheduler/predicates package Due to scheduler backporting make quick-release dependencies. + dup log code to remove cycle dependencies
6d21b97 Pick k8s PR 81043 - Add new flag for whitelisting node taints Due to scheduler backporting make quick release dependencies.
1ae12d3 Pick k8s PR 79879 - [e2e] Refactor andMove node related methods to framework/node package [1] Due to scheduler backporting make quick-release dependencies.
12d2a04 Fix perf-test clusterloader metrics - add back DeprecatedSchedulingLatencyName
2454598 Force setting nodes to be evaluated as 500. (#1072)
69a324e ETCD3.4.3
23b7426 Kubeup & Kubemakr changes for multiple RPs.
57591fe Perf test changes for multiple RPs.
526f2bb Arktos: Manual for local scale out cluster setup.
dc10164 Multi-tenancy changes in scheduler binder.
0c2b12e Disable feature CSINodeInfo as it is introduced by 1.18.5 scheduler backporting and not supported in Arktos.
4083ae2 make update
1c8f8b7 Arktos POC changes - KCM/Scheduler/Kubelet code changes for scale out 2RPs - part 2 Missing changes from previous commit.
96f3c59 Arktos POC changes - KCM/Scheduler/Kubelet code chagnes for scale out 2RPs Missing changes for some kubelet and scheduler due to scheduler refactor
5594bd8 Arktos POC: script change to start scale out cluster in local
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150" KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-15000/arktos/newsche-042721-4x2x15k-qps100

- TP "arktos" Test Result-density: Finished and Fail with error:
```
E0427 20:42:12.633039   13899 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 7.903073261s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 3037.891447,
        "Perc90": 7903.073261,
        "Perc99": 14698.067367
      },
```
SaturationPodStartupLatency
```
 "data": {
        "Perc50": 3467.992017,
        "Perc90": 6945.739001,
        "Perc99": 10790.675801
      },
```
SchedulingThroughput:
```
{
  "perc50": 100.8,
  "perc90": 145.4,
  "perc99": 202.4,
  "max": 224.6
}
```
- TP henry Test Result-density: Finished and Fail with error:
```
E0427 20:42:05.119818   13886 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 7.494432686s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 2902.229435,
        "Perc90": 7494.432686,
        "Perc99": 13931.444051
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 3283.350949,
        "Perc90": 6544.618786,
        "Perc99": 9883.695166
      },
```
SchedulingThroughput:
```
{
  "perc50": 101.4,
  "perc90": 149,
  "perc99": 187.8,
  "max": 254.6
}
```
- TP "peter" Test Result-density: Finished and Fail with error:
```
E0427 20:42:03.838047   18194 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 7.00188286s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 2833.355767,
        "Perc90": 7001.88286,
        "Perc99": 12196.637623
      },
```
SaturationPodStartupLatency
```

      "data": {
        "Perc50": 3204.540387,
        "Perc90": 6536.500612,
        "Perc99": 9967.894416
      },
```
SchedulingThroughput:
```
{
  "perc50": 99.8,
  "perc90": 143,
  "perc99": 187.2,
  "max": 196.8
}
```
- TP "zeta" Test Result-density: Finished and Fail with error:
```
E0427 20:42:20.223526   18205 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 5.802031825s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 2723.506326,
        "Perc90": 5802.031825,
        "Perc99": 11411.936411
      },
```
SaturationPodStartupLatency
```
 "data": {
        "Perc50": 2812.3995,
        "Perc90": 5381.076748,
        "Perc99": 8902.619398
      },
```
SchedulingThroughput:
```
{
  "perc50": 100.6,
  "perc90": 136.4,
  "perc99": 183.4,
  "max": 294
}
```


## 04/28/2021 [Scale-out][POC430] 5TP*5RP*10k Nodes with kube-scheduler back-port and qps 100
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-04-27-2021  
```
bfe18e4 fix scheduler error: event_recorder.go:55] Could not construct reference to: '<nil>' due to: 'can't reference a nil object'
0e372a1 fix error: User "system:kube-scheduler" cannot create resource "events"
73b0517 Make update
5b25442 Adopting e2e to Arktos
31fea92 Remove scheduler/algorithm/priorities/util package
f31a1fb Pick k8s PR 86983 - Remove test/e2e dependency on scheduler/predicates package Due to scheduler backporting make quick-release dependencies. + dup log code to remove cycle dependencies
6d21b97 Pick k8s PR 81043 - Add new flag for whitelisting node taints Due to scheduler backporting make quick release dependencies.
1ae12d3 Pick k8s PR 79879 - [e2e] Refactor andMove node related methods to framework/node package [1] Due to scheduler backporting make quick-release dependencies.
12d2a04 Fix perf-test clusterloader metrics - add back DeprecatedSchedulingLatencyName
2454598 Force setting nodes to be evaluated as 500. (#1072)
69a324e ETCD3.4.3
23b7426 Kubeup & Kubemakr changes for multiple RPs.
57591fe Perf test changes for multiple RPs.
526f2bb Arktos: Manual for local scale out cluster setup.
dc10164 Multi-tenancy changes in scheduler binder.
0c2b12e Disable feature CSINodeInfo as it is introduced by 1.18.5 scheduler backporting and not supported in Arktos.
4083ae2 make update
1c8f8b7 Arktos POC changes - KCM/Scheduler/Kubelet code changes for scale out 2RPs - part 2 Missing changes from previous commit.
96f3c59 Arktos POC changes - KCM/Scheduler/Kubelet code chagnes for scale out 2RPs Missing changes for some kubelet and scheduler due to scheduler refactor
5594bd8 Arktos POC: script change to start scale out cluster in local
...
```
- additional env var
```
export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150" KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=300 --kube-api-burst=450" KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000" KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- Logs can be found under GCP project: workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/newsche-042821-5x5x10k

- TP "arktos" Test Result-density: Finished and Fail with error:
```
E0428 21:27:58.292726   23886 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 5.60125226s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 2056.333699,
        "Perc90": 5601.25226,
        "Perc99": 12204.204594
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 3081.355968,
        "Perc90": 6604.864961,
        "Perc99": 13290.265016
      },
```
SchedulingThroughput:
```
{
  "perc50": 103.8,
  "perc90": 142.4,
  "perc99": 170.2,
  "max": 183.6
}
```
- TP henry Test Result-density: Finished and Fail with error:
```
E0428 21:27:45.451488   23874 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 5.191205023s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 2074.193002,
        "Perc90": 5191.205023,
        "Perc99": 13086.093303
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 2804.133266,
        "Perc90": 5500.643807,
        "Perc99": 10386.180749
      },
```
SchedulingThroughput:
```
{
  "perc50": 102.8,
  "perc90": 140,
  "perc99": 177.2,
  "max": 194
}
```
- TP "monkey" Test Result-density: Finished and Fail with error:
```
E0428 21:27:14.782899   15051 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 99th percentile: got 10.984221767s expected: 5s]
```

PodStartupLatency:
```
 "data": {
        "Perc50": 2064.437304,
        "Perc90": 4870.433605,
        "Perc99": 10984.221767
      },
```
SaturationPodStartupLatency
```
"data": {
        "Perc50": 2683.32719,
        "Perc90": 5408.796343,
        "Perc99": 9082.259841
      },
```
SchedulingThroughput:
```
{
  "perc50": 101.6,
  "perc90": 144.4,
  "perc99": 170,
  "max": 193.6
}
```
- TP "rocket" Test Result-density: Finished and Fail with error:
```
E0428 21:27:23.068034   15045 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 5.452288846s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 2091.208876,
        "Perc90": 5452.288846,
        "Perc99": 12060.310258
      },
```
SaturationPodStartupLatency
```
 "data": {
        "Perc50": 2831.313161,
        "Perc90": 5583.679766,
        "Perc99": 8914.178914
      },
```
SchedulingThroughput:
```
{
  "perc50": 102.4,
  "perc90": 140.8,
  "perc99": 168.2,
  "max": 182.4
}
```
- TP "zeta" Test Result-density: 
```
E0428 21:27:24.903597   15223 clusterloader.go:223]   Errors: [measurement call PodStartupLatency - PodStartupLatency error: pod startup: too high latency 90th percentile: got 5.046386907s expected: 5s]
```

PodStartupLatency:
```
"data": {
        "Perc50": 2057.755476,
        "Perc90": 5046.386907,
        "Perc99": 10818.397391
      },
```
SaturationPodStartupLatency
```
 "data": {
        "Perc50": 2707.465559,
        "Perc90": 5088.636303,
        "Perc99": 8688.251473
      },
```
SchedulingThroughput:
```
{
  "perc50": 101.4,
  "perc90": 139.4,
  "perc99": 163.4,
  "max": 177.6
}
```

## 05/04/2021 [Scale-out][POC430] 5TP*5RP*10k Nodes with kube-scheduler back-port and qps 50
- Build and commit information: https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-05-03-2021
```
306a070be set log level 2 for getting pod from api server and starting to schedule pod
bfe18e4c3 fix scheduler error: event_recorder.go:55] Could not construct reference to: '<nil>' due to: 'can't reference a nil object'
0e372a16d fix error: User "system:kube-scheduler" cannot create resource "events"
73b0517cc Make update
5b2544274 Adopting e2e to Arktos
31fea9202 Remove scheduler/algorithm/priorities/util package
f31a1fb0d Pick k8s PR 86983 - Remove test/e2e dependency on scheduler/predicates package Due to scheduler backporting make quick-release dependencies. + dup log code to remove cycle dependencies
6d21b975d Pick k8s PR 81043 - Add new flag for whitelisting node taints Due to scheduler backporting make quick release dependencies.
1ae12d311 Pick k8s PR 79879 - [e2e] Refactor andMove node related methods to framework/node package [1] Due to scheduler backporting make quick-release dependencies.
12d2a04fe Fix perf-test clusterloader metrics - add back DeprecatedSchedulingLatencyName
...
```
- additional env vars
```
KUBE_APISERVER_EXTRA_ARGS=--max-mutating-requests-inflight=20000 --max-requests-inflight=40000
KUBE_SCHEDULER_EXTRA_ARGS=--kube-api-qps=300 --kube-api-burst=450
KUBE_CONTROLLER_EXTRA_ARGS=--kube-api-qps=50 --kube-api-burst=80
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- logs can be found under GCP project workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/newsche-050421-5x5x10k

- test result
All perf tests were categorized as failed, the error is about "pod startup: too high latency 99th percentile; expected: 5s"

|              | pod_startup(ms) | create_to_schedule(ms) | schedule_to_run(ms) | run_to_watch(ms) | schedule_to_watch(ms) |
| ---          | ---             | ---                    | ---                 | ---              | ---                   | 
| tp-1: arktos | P50=1844.760815<br>P90=2839.443068<br>P99=5998.982959 | P50=558.390535<br>P90=988.766413<br>P99=3890.327562 | P50=233.389119<br>P90=641.215357<br>P99=808.681824 | P50=1055.147525<br>P90=1840.438098<br>P99=4597.327605 | P50=1162.98579<br>P90=1974.737398<br>P99=4923.986805 |
| tp-2: henry  | P50=1838.841538<br>P90=2795.85276<br>P99=5276.210953 | P50=547.660814<br>P90=975.794059<br>P99=3375.281067 | P50=232.666043<br>P90=637.229231<br>P99=797.93536 | P50=1066.015159<br>P90=1845.005572<br>P99=3905.969223 | P50=1164.837187<br>P90=1972.143232<br>P99=4060.793268 | 
| tp-3: monkey |P50=1855.818257<br>P90=2851.940355<br>P99=5448.742658 | P50=553.408972<br>P90=979.12302<br>P99=3452.590704 | P50=232.372364<br>P90=632.767138<br>P99=794.225934 | P50=1073.829042<br>P90=1875.766527<br>P99=4114.117808 | P50=1182.986751<br>P90=1986.715327<br>P99=4408.271538 |
| tp-4: rocket | P50=1846.332609<br>P90=2791.836084<br>P99=5083.07418 | P50=550.495673<br>P90=971.347888<br>P99=3067.141504 | P50=225.548056<br>P90=629.679832<br>P99=790.477229 | P50=1066.170935<br>P90=1852.181959<br>P99=3951.949816 | P50=1170.928675<br>P90=1968.504035<br>P99=4069.780107 |
| tp-5: zeta   | P50=1850.239194<br>P90=2795.451855<br>P99=5313.685245 | P50=552.022406<br>P90=968.352025<br>P99=3198.598611 | P50=228.804839<br>P90=633.713421<br>P99=790.752315 | P50=1068.138933<br>P90=1846.650674<br>P99=3953.805896 | P50=1170.761784<br>P90=1968.286605<br>P99=4040.982048 |


## 05/10/2021 [Scale-out][POC430] 5TP*5RP*10k Nodes with kube-scheduler back-port and qps 20
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-05-07-2021 
```
c5b8191 using gcr.io as docker registry for flannel ds
306a070 set log level 2 for getting pod from api server and starting to schedule pod
bfe18e4 fix scheduler error: event_recorder.go:55] Could not construct reference to: '<nil>' due to: 'can't reference a nil object'
0e372a1 fix error: User "system:kube-scheduler" cannot create resource "events"
73b0517 Make update
5b25442 Adopting e2e to Arktos
31fea92 Remove scheduler/algorithm/priorities/util package
f31a1fb Pick k8s PR 86983 - Remove test/e2e dependency on scheduler/predicates package Due to scheduler backporting make quick-release dependencies. + dup log code to remove cycle dependencies
6d21b97 Pick k8s PR 81043 - Add new flag for whitelisting node taints Due to scheduler backporting make quick release dependencies.
1ae12d3 Pick k8s PR 79879 - [e2e] Refactor andMove node related methods to framework/node package [1] Due to scheduler backporting make quick-release dependencies.
```

- additional env vars
```
KUBE_APISERVER_EXTRA_ARGS=--max-mutating-requests-inflight=20000 --max-requests-inflight=40000
KUBE_CONTROLLER_EXTRA_ARGS=--kube-api-qps=20 --kube-api-burst=30
KUBE_SCHEDULER_EXTRA_ARGS=--kube-api-qps=300 --kube-api-burst=450
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- logs can be found under GCP project workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/nsch-0-051021-5x5x10k/

- test result
4 out of 5 perf tests were categorized as failed, the error is about "pod startup: too high latency 99th percentile; expected: 5s"
```
arktos: pod startup: too high latency 99th percentile: got 5.867044077s expected: 5s
henry: pod startup: too high latency 99th percentile: got 5.196532492s expected: 5s
monkey: pod startup: too high latency 99th percentile: got 5.032303755s expected: 5s
rocket: pod startup: too high latency 99th percentile: got 5.070993608s expected: 5s
zeta: PodStartupLatency: perc50: 1.836339261s, perc90: 2.74588857s, perc99: 4.992774884s; threshold 5s
```

__notes__: as the P99 did not meet the 5s threshold, test cluster was shutdown befor ethe pref test finished and provided the phased details.  No detailed pahse percentile data is available for this run.

## 05/11/2021 [Scale-out][POC430][load test] 2TP*2RP
- 2 runs were conducted: 2x2x1000, 2x2x500
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-05-07-2021 
```
c5b8191 using gcr.io as docker registry for flannel ds
306a070 set log level 2 for getting pod from api server and starting to schedule pod
bfe18e4 fix scheduler error: event_recorder.go:55] Could not construct reference to: '<nil>' due to: 'can't reference a nil object'
0e372a1 fix error: User "system:kube-scheduler" cannot create resource "events"
73b0517 Make update
5b25442 Adopting e2e to Arktos
31fea92 Remove scheduler/algorithm/priorities/util package
f31a1fb Pick k8s PR 86983 - Remove test/e2e dependency on scheduler/predicates package Due to scheduler backporting make quick-release dependencies. + dup log code to remove cycle dependencies
6d21b97 Pick k8s PR 81043 - Add new flag for whitelisting node taints Due to scheduler backporting make quick release dependencies.
1ae12d3 Pick k8s PR 79879 - [e2e] Refactor andMove node related methods to framework/node package [1] Due to scheduler backporting make quick-release dependencies.
```

- additional env vars
```
KUBE_APISERVER_EXTRA_ARGS=--max-mutating-requests-inflight=20000 --max-requests-inflight=40000
KUBE_CONTROLLER_EXTRA_ARGS=--kube-api-qps=100 --kube-api-burst=150
KUBE_SCHEDULER_EXTRA_ARGS=--kube-api-qps=300 --kube-api-burst=450
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- logs can be found under GCP project workload-controller-manager on hwdev-1

| run | log path |
| --- | --- |
| 2x2x1000 | /home/cloudshare/logs/perf-test/gce-2000/arktos/zz-nsch-load-051121-2 |
| 2x2x500 | /home/cloudshare/logs/perf-test/gce-1000/arktos/zz-nsch-load-051121-2x500 | 

- test result
### 2x2x1000 
#### TP1 result:
```xml
<?xml version="1.0" encoding="UTF-8"?>
  <testsuite name="ClusterLoaderV2" tests="1" failures="1" errors="0" time="11487.312">
      <testcase name="testing/load/config.yaml" classname="ClusterLoaderV2" time="11487.312227205">
          <failure type="Failure">:0&#xA;[measurement call WaitForControlledPodsRunning - WaitForRunningJobs error: 3 objects timed out: Jobs: arktos/bhve08-testns/big-job-0, arktos/tsekhz-testns/big-job-0, a
rktos/wh9q3w-testns/big-job-0&#xA;measurement call WaitForControlledPodsRunning - WaitForRunningDeployments error: 82 objects timed out: Deployments: arktos/wcco24-testns/big-deployment-0, ...&#xA;:0</failure>
      </testcase>
  </testsuite>
```
#### TP2 result:
```xml
<?xml version="1.0" encoding="UTF-8"?>
  <testsuite name="ClusterLoaderV2" tests="1" failures="1" errors="0" time="11580.124">
      <testcase name="testing/load/config.yaml" classname="ClusterLoaderV2" time="11580.124257062">
          <failure type="Failure">:0&#xA;[measurement call WaitForControlledPodsRunning - WaitForRunningStatefulSets error: 1 objects timed out: StatefulSets: zeta/vbvof8-testns/medium-statefulset-0&#xA;measurement call WaitForControlledPodsRunning - WaitForRunningJobs error: 3 objects timed out: Jobs: zeta/8xxd65-testns/big-job-0, zeta/vbvof8-testns/big-job-0, zeta/gamv0v-testns/big-job-0&#xA;measurement call Wa
itForControlledPodsRunning - WaitForRunningDeployments error: 80 objects timed out: Deployments: zeta/8xxd65-testns/small-deployment-192, zeta/mkvuxg-testns/small-deployment-201,...&#xA;:0</failure>
      </testcase>
  </testsuite>
```
### 2x2x500
#### TP1 result
```xml
<?xml version="1.0" encoding="UTF-8"?>
  <testsuite name="ClusterLoaderV2" tests="1" failures="0" errors="0" time="3463.166">
      <testcase name="testing/load/config.yaml" classname="ClusterLoaderV2" time="3463.166822904"></testcase>
  </testsuite>
```
#### TP2 result
```xml
<?xml version="1.0" encoding="UTF-8"?>
  <testsuite name="ClusterLoaderV2" tests="1" failures="0" errors="0" time="3452.244">
      <testcase name="testing/load/config.yaml" classname="ClusterLoaderV2" time="3452.244286134"></testcase>
  </testsuite>
```

## 05/18/2021 [Scale-out][POC430] 1TP*1RP*10k QPS=100 with beefy Nodes
- Build and commit information:  https://github.com/futurewei-cloud/arktos-perftest/commits/poc-perftest-05-12-2021 
```
4c9d8e6 Merge branch 'poc-perftest-05-12-2021' of github.com:futurewei-cloud/arktos-perftest into poc-perftest-05-12-2021
e118382 fix prometheus config to include haproxy metrics
3661999 Merge pull request #3 from futurewei-cloud/poc-530-bugfix
a3be808 Multiple RP support - bug fix - clone nodeInfo with rpId
3f0ae90 suppor running test without proxy
34dfa1c add perf test log on pod watchphase time
c5b8191 using gcr.io as docker registry for flannel ds
306a070 set log level 2 for getting pod from api server and starting to schedule pod
bfe18e4 fix scheduler error: event_recorder.go:55] Could not construct reference to: '<nil>' due to: 'can't reference a nil object'
0e372a1 fix error: User "system:kube-scheduler" cannot create resource "events"
```

- additional env vars
```
KUBE_APISERVER_EXTRA_ARGS=--max-mutating-requests-inflight=20000 --max-requests-inflight=40000
KUBE_CONTROLLER_EXTRA_ARGS=--kube-api-qps=100 --kube-api-burst=150
KUBE_SCHEDULER_EXTRA_ARGS=--kube-api-qps=300 --kube-api-burst=450
KUBE_FEATURE_GATES=ExperimentalCriticalPodAnnotation=true,QPSDoubleGCController=true
```
- logs can be found under GCP project workload-controller-manager on sonyadev4: /home/sonyali/logs/perf-test/gce-10000/arktos/nsch-0-051821-1x1x10k

- test result

note: latency phase result matters; saturation result is for comparison only.

| phase      | pod_startup(ms) | create_to_schedule(ms) |  schedule_to_run(ms) | run_to_watch(ms) | schedule_to_watch(ms) |
| ---        | ---             | ---                    |  ---                 | ---              | ---                   |
| latency    | P50=5986.797082<br>P90=12996.857487<br>P99=17235.833315 | P50=2453.315508<br>P90=8944.166244<br>P99=12541.101644 | P50=333.268347<br>P90=1518.502915<br>P99=6886.235872 | P50=1616.268668<br>P90=6600.878544<br>P99=13530.30464 | P50=2173.242578<br>P90=7704.447692<br>P99=14058.991634 |
| saturation | P50=5732.359363<br>P90=14717.009754<br>P99=22845.228988 | P50=2487.577673<br>P90=7886.694697<br>P99=11946.419999 | P50=460.683258<br>P90=4169.029698<br>P99=10944.47924 |P50=2384.142823<br>P90=9490.870161<br>P99=15354.882272 | P50=1640.487808<br>P90=5704.072983<br>P99=12238.890083 | 