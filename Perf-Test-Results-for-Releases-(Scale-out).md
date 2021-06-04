## Release v0.8 (2021-06-04)

- Density test for 50K cluster with 5TP/5RP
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


