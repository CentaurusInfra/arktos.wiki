Given the prometheus snapshot is available, prometheus is able to replay the metrics for offline analysis.

Assuming the snapshot folder is <snapshots-yyyy-mm-dd>, the service port is 9098:

```bash
touch prometheus.yml
prometheus --web.listen-address=":9098" --storage.tsdb.path ${PWD}
```