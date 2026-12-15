# Monitoring Stack

This umbrella chart vendors pinned upstream charts so ArgoCD can render the monitoring application from this repository without resolving chart dependencies during sync.

| Component | Upstream chart | Pinned chart version |
| --- | --- | --- |
| Grafana | `grafana/grafana` | `10.5.15` |
| Prometheus | `prometheus-community/prometheus` | `31.2.0` |
| Loki | `grafana-community/loki` | `22.1.0` |
| Alloy | `grafana/alloy` | `1.17.0` |
| Node Exporter | `prometheus-community/prometheus-node-exporter` | `6.0.0` |

The Prometheus chart also deploys the small `kube-state-metrics` dependency. Its bundled Alertmanager, Pushgateway, and Node Exporter are disabled; Node Exporter is installed as its own chart dependency.

The values in `../../values/monitoring.yaml` configure one replica of Grafana, Prometheus, Loki, and Alloy. Loki uses filesystem storage and a 72-hour retention period with the compactor enabled. Alloy drops log entries older than 72 hours before sending them, so its initial Kubernetes log read does not repeatedly submit entries outside the retention window. Prometheus retains metrics for seven days. Grafana uses NodePort `32004` behind Tailscale Funnel at `https://finsights-prod-node-01.tail73ddb8.ts.net:10000/grafana/`; UFW does not allow direct public access to that NodePort. Grafana uses the `monitoring-grafana-admin` Kubernetes Secret for its admin login; the Secret is created on the cluster and is deliberately not stored in Git.

Retrieve the Grafana admin password on a trusted machine with:

```sh
kubectl get secret monitoring-grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

Persistence uses the cluster's `local-path` StorageClass. The data remains on the node that owns each local volume, so this small setup is not highly available.

To update vendored dependencies intentionally, edit `Chart.yaml`, then run `helm dependency update charts/monitoring-stack` and commit both `Chart.lock` and the generated packages in `charts/monitoring-stack/charts/`.
