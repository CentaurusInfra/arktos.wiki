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