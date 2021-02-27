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
SCLAOUT_TEST_TENANT=[test_tenant_name] GOPATH=$HOME/go nohup ./perf-tests/clusterloader2/run-e2e.sh --nodes=10000 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-proxy --report-dir=/home/sonyali/logs/perf-test/gce-10000/arktos/release020321-10kx1 --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml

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
