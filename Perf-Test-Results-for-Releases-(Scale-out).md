## Release v0.8 (2021-06-04)

- Density test for 50K nodes with 5TP/5RP, each RP with 10K nodes, along with 1 GW ( implemented with HAproxy in v0.8)

- 5 tenants in test, one on each TP, sharing all 5 RP resources, namely tenant arktos, henry, monkey, rocket and zeta

- Test was run on GCE
- Test run with kubemark ( with slight modification in Arktos to support multiple RP/TPs ), with exports as below:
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
```
Arktos	Henry	Monkey	Rocket	Zeta

sonyali@sonyadev4:~/go/src/k8s.io/arktos$ cat ~/logs/perf-test/gce-50k/arktos/arktos-060121-50k/arktos/PodStartupLatency_PodStartupLatency_density_2021-06-04T13\:12\:54Z.json 
{
  "version": "1.0",
  "dataItems": [
    {
      "data": {
        "Perc50": 225.319609,
        "Perc90": 625.098374,
        "Perc99": 776.701427
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_run"
      }
    },
    {
      "data": {
        "Perc50": 1050.262389,
        "Perc90": 1825.74306,
        "Perc99": 4418.931859
      },
      "unit": "ms",
      "labels": {
        "Metric": "run_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1154.73403,
        "Perc90": 1947.637112,
        "Perc99": 4661.194803
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1819.870854,
        "Perc90": 2784.596246,
        "Perc99": 5717.786249
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
    {
      "data": {
        "Perc50": 526.580985,
        "Perc90": 974.000987,
        "Perc99": 3761.588244
      },
      "unit": "ms",
      "labels": {
        "Metric": "create_to_schedule"
      }
    }
  ]
}

sonyali@sonyaperf-4:~/logs/perf-test/gce-50k/arktos/arktos-060121-50k/henry$ cat PodStartupLatency_PodStartupLatency_density_2021-06-04T13\:22\:59Z.json 
{
  "version": "1.0",
  "dataItems": [
    {
      "data": {
        "Perc50": 545.987881,
        "Perc90": 981.102164,
        "Perc99": 2921.625635
      },
      "unit": "ms",
      "labels": {
        "Metric": "create_to_schedule"
      }
    },
    {
      "data": {
        "Perc50": 206.091434,
        "Perc90": 617.927796,
        "Perc99": 773.6584
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_run"
      }
    },
    {
      "data": {
        "Perc50": 1054.60192,
        "Perc90": 1837.12659,
        "Perc99": 3644.948615
      },
      "unit": "ms",
      "labels": {
        "Metric": "run_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1156.023462,
        "Perc90": 1958.272828,
        "Perc99": 3851.369567
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1827.825824,
        "Perc90": 2725.112181,
        "Perc99": 4886.224392
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    }
  ]
}

sonyali@sonyaperf-3:~/logs/perf-test/gce-50k/arktos/arktos-060121-50k/monkey$ cat PodStartupLatency_PodStartupLatency_density_2021-06-04T13\:26\:24Z.json 
{
  "version": "1.0",
  "dataItems": [
    {
      "data": {
        "Perc50": 1071.007671,
        "Perc90": 1849.333548,
        "Perc99": 3855.540329
      },
      "unit": "ms",
      "labels": {
        "Metric": "run_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1167.885541,
        "Perc90": 1966.247028,
        "Perc99": 4039.575946
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1824.768714,
        "Perc90": 2756.572286,
        "Perc99": 5038.229827
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
    {
      "data": {
        "Perc50": 543.220697,
        "Perc90": 961.242202,
        "Perc99": 2945.793447
      },
      "unit": "ms",
      "labels": {
        "Metric": "create_to_schedule"
      }
    },
    {
      "data": {
        "Perc50": 207.377489,
        "Perc90": 617.773263,
        "Perc99": 797.404171
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_run"
      }
    }
  ]
}

sonyali@sonyaperf2:~/logs/perf-test/gce-50k/arktos/arktos-060121-50k/rocket$ cat PodStartupLatency_PodStartupLatency_density_2021-06-04T13\:26\:40Z.json 
{
  "version": "1.0",
  "dataItems": [
    {
      "data": {
        "Perc50": 1172.175789,
        "Perc90": 1956.915986,
        "Perc99": 4058.776458
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1826.958803,
        "Perc90": 2770.978078,
        "Perc99": 5093.897701
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    },
    {
      "data": {
        "Perc50": 548.418613,
        "Perc90": 988.669012,
        "Perc99": 3128.763614
      },
      "unit": "ms",
      "labels": {
        "Metric": "create_to_schedule"
      }
    },
    {
      "data": {
        "Perc50": 245.648986,
        "Perc90": 647.264965,
        "Perc99": 800.944961
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_run"
      }
    },
    {
      "data": {
        "Perc50": 1058.540441,
        "Perc90": 1843.225399,
        "Perc99": 3921.390315
      },
      "unit": "ms",
      "labels": {
        "Metric": "run_to_watch"
      }
    }
  ]
}

sonyali@sonyaperf1:~/logs/perf-test/gce-50k/arktos/arktos-060121-50k/zeta$ cat PodStartupLatency_PodStartupLatency_density_2021-06-04T13\:28\:17Z.json 
{
  "version": "1.0",
  "dataItems": [
    {
      "data": {
        "Perc50": 548.791059,
        "Perc90": 969.469083,
        "Perc99": 3254.875013
      },
      "unit": "ms",
      "labels": {
        "Metric": "create_to_schedule"
      }
    },
    {
      "data": {
        "Perc50": 226.880201,
        "Perc90": 628.679609,
        "Perc99": 783.080782
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_run"
      }
    },
    {
      "data": {
        "Perc50": 1058.351134,
        "Perc90": 1835.165429,
        "Perc99": 3777.419662
      },
      "unit": "ms",
      "labels": {
        "Metric": "run_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1164.727486,
        "Perc90": 1954.672224,
        "Perc99": 3853.681969
      },
      "unit": "ms",
      "labels": {
        "Metric": "schedule_to_watch"
      }
    },
    {
      "data": {
        "Perc50": 1824.472707,
        "Perc90": 2724.56342,
        "Perc99": 5001.295806
      },
      "unit": "ms",
      "labels": {
        "Metric": "pod_startup"
      }
    }
  ]
}
 
```
