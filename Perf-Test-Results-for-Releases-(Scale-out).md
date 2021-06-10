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

- Test result
    - Saturation pod start up latency (threshold 4h12m0s):

|                | p50(s)      | p90(s)      | p99(s)      |
| ---            | ---         | ---         | ---         |
| tp1: arktos    | 1.860936674 | 2.793119852 | 5.101391236 |
| tp2: henry     | 1.803290181 | 2.610070437 | 4.189356804 |
| tp3: monkey    | 1.821112025 | 2.632894486 | 4.305400782 |
| tp4: rocket    | 1.806557006 | 2.624574241 | 4.32382979  |
| tp5: zeta      | 1.806393538 | 2.627167431 | 4.366057416 |


- Details, pod start-up latency break-up for each tenant:

|              | pod_startup(ms) | create_to_schedule(ms) | schedule_to_run(ms) | run_to_watch(ms) | schedule_to_watch(ms) |
| ---          | ---             | ---                    | ---                 | ---              | ---                   | 
| tp-1: arktos | P50=1819.870854<br>P90=2784.596246<br>P99=5717.786249 | P50=526.580985<br>P90=974.000987<br>P99=3761.588244 | P50=225.319609<br>P90=625.098374<br>P99=776.701427 | P50=1050.262389<br>P90=1825.74306<br>P99=4418.931859 | P50=1154.73403<br>P90=1947.637112<br>P99=4661.194803 |
| tp-2: henry  | P50=1827.825824<br>P90=2725.112181<br>P99=4886.224392 | P50=545.987881<br>P90=981.102164<br>P99=2921.625635 | P50=206.091434<br>P90=617.927796<br>P99=773.6584 | P50=1054.60192<br>P90=1837.12659<br> P99=3644.948615| P50=1156.023462<br>P90=1958.272828<br>P99=3851.369567 | 
| tp-3: monkey | P50=1824.768714<br>P90=2756.572286<br>P99=5038.229827|  P50=543.220697<br>P90=961.242202<br>P99=2945.793447| P50=207.377489<br>P90=617.773263<br>P99=797.404171| P50=1071.007671<br>P90=1849.333548<br>P99=3855.540329 | P50=1167.885541<br>P90=1966.247028<br>P99=4039.575946 |
| tp-4: rocket | P50=1826.958803<br>P90=2770.978078<br>P99=5093.897701 | P50=548.418613<br>P90=988.669012<br>P99=3128.763614| P50=245.648986<br>P90=647.264965<br>P99=800.944961 | P50=1058.540441<br>P90=1843.225399<br>P99=3921.390315| P50=1172.175789<br>P90=1956.915986<br>P99=4058.776458|
| tp-5: zeta   |P50=1824.472707<br>P90=2724.56342<br>P99=5001.295806 |  P50=548.791059<br>P90=969.469083<br>P99=3254.875013| P50=226.880201<br>P90=628.679609<br>P99=783.080782| P50=1058.351134<br>P90=1835.165429<br>P99=3777.419662| P50=1164.727486<br>P90=1954.672224<br>P99=3853.681969|

