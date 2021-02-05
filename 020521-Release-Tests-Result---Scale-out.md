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
- Logs can be found under GCP project: workload-controller-manager on sonya-uswest2: /home/sonyali/logs/perf-test/gce-100/arktos/release020321-1x10k/arktos.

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

Created two non-systen tenant, named arktos and zeta. Ran perf-tests under each tenants with a workload of 10000 nodes in parallel.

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
 Tenant arktos:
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

Created two non-systen tenant, named arktos and zeta. Ran perf-tests under each tenants with a workload of 10000 nodes in parallel.

- Build and commit information:

Applying code change in https://github.com/CentaurusInfra/arktos/pull/966 one top of the master branch used in the previous 02/01 10k*2 run.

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
