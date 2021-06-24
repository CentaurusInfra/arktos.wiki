# Goals
1. Burst scheduling support
    - QPS 40 per 10K cluster
    - 1TP/1RP QPS >= 40
    - 50K cluster QPS 200: 5TP/5RP, 3TP/4RP possible < 200
1. Minimal management cost for 50K cluster
    - Number of TP <= 5, number of RP <= 5
1. Daemonset handling in RP
    - System tenant only
    - Multi-tenancy daemonset out of scope
1. System partition pod handling raw design

# Current status
## Release 0.8
1. 5TP/5RP 50K cluster 20 QPS, pod start up latency <= 6s (p99)

## Current Work in Progress (6/24)
1. Burst scheduling support
    1. 1TP/1RP 10K cluster 100 QPS - 6/21, pod start up latency <= 3s (p99)
    1. 1TP/1RP 15K cluster 100 QPS - 6/22, pod start up latency > 5s, p99 > 21s
    1. API server performance: log, code analysis - Yunwen
    1. API server 1.18 improvement - YingH
1. Daemonset handling in RP
    1. Design - Hongwei
