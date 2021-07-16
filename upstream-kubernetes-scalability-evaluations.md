In order to have an idea how well the upstream Kubernetes is doing with large scaled configuration, we conduct some kubemark perf tests and record the results. the purpose of such exercises is for comparison with Arktos in scalability, and get the estimate the room for Arktos 1x1 setup to potentially improve.

Perf tool used is clusterloader2 corresponding k8s 1.18.5 (commit d9a552b4f2e00dfc4c12e74eddae0a5e10aeed71, 2020/4/9). This version is used as we would like to have the "same" tool as Arktos perf runs.

This is known issue that perf test reported as failed due to inability to extract metrics from scheduler pod by the perf tool against k8s 1.21. Since we care about pod latency only for the sake of scalability, such failure is ignored. 

### version 1.21, 15K hollow nodes
* Latency result

| phase      | pod_startup(ms) | create_to_schedule(ms) |  schedule_to_run(ms) | run_to_watch(ms) | schedule_to_watch(ms) |
| ---        | ---             | ---                    |  ---                 | ---              | ---                   |
| latency    | P50=1543.16<br>P90=2612.09<br>P99=5645.06 | P50=639.83<br>P90=1137.97<br>P99=3503.60 | P50=-98.76<br>P90=292.26<br>P99=809.40 | P50=1066.72<br>P90=1677.73<br>P99=4841.41 | P50=934.70<br>P90=1460.66<br>P99=4730.00 |

* detailed log

host: hw-k8s-test <br/>
folder: home/howell/logs/perf-test/gce-15000/hwtest-k8s121-0715-15k/
