I don't like hopping from pod to pod to get logs, I prefer centralizing them. To that end, I really adore Grafana. Once you adjust to its log query structure it is fairly wonderful. It does need a bit of configuration to be useful though. As always, you can just swipe my configuration from the repo, but pay special attention to [this rule in alloy](https://github.com/FailureToLoad/homelab-cluster/blob/ee0afbab28842fa1408a821580b2cfb6e8d6ba18/cluster/apps/alloy/helmrelease.yaml#L48). It configures a label to be able to query logs by namespace.  

You can get pretty fancy depending on your use case. At a previous job I was able to establish a schema for our application's structured logging which enabled performing ingest transformation from log lines to structured metadata. My current projects are too loosey-goosey to commit to that, but I highly recommend it if you want more easily searchable logs.

## Components

| Component | Description | Location |
|-----------|-------------|----------|
| Prometheus | Metrics collection | `cluster/apps/prometheus/helmrelease.yaml` |
| Loki | Log aggregation | `cluster/apps/loki/helmrelease.yaml` |
| Alloy | Log/metrics shipper | `cluster/apps/alloy/helmrelease.yaml` |
| Grafana | Visualization | `cluster/apps/grafana/helmrelease.yaml` |

## Namespace & Secrets

| Resource | Location |
|----------|----------|
| Namespace + Grafana ExternalSecret | `cluster/namespaces/core-observe.yaml` |

I run it with auth shut off since I expose it over tailscale but as a paranoid measure I still set the admin user and admin password for grafana.

### Required Secrets (in Bitwarden)

- `grafana-admin-user`
- `grafana-admin-password`

## Flux Kustomizations

All defined in `cluster/flux-system/apps.yaml`:

| Kustomization | Dependencies |
|---------------|--------------|
| `prometheus` | `longhorn` |
| `loki` | `longhorn` |
| `alloy` | `prometheus`, `loki` |
| `grafana` | `prometheus`, `loki`, `external-secrets`, `tailscale` |

## Ingress

Grafana is exposed via Tailscale at `https://grafana.<your-tailnet>.ts.net`

| Resource | Location |
|----------|----------|
| Grafana Ingress | `cluster/apps/grafana/ingress.yaml` |
