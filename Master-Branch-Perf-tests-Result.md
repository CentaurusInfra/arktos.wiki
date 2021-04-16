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
