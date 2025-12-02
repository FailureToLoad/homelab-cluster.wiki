## Observability Stack

I don't like hopping from pod to pod to get logs, I prefer centralizing them. To that end, I really adore Grafana. Once you adjust to its log query structure it is fairly wonderful. It does need a bit of configuration to be useful though. As always, you can just swipe my configuration from the repo, but pay special attention to [this rule in alloy](https://github.com/FailureToLoad/homelab-cluster/blob/dc47ca961dc9c0031a99229f0e1fcfd7ec8db506/cluster/resources/alloy/values.yaml#L29). It configures a label to be able to query logs by namespace.  

You can get pretty fancy depending on your use case. At a previous job I was able to establish a schema for our application's structured logging which enabled performing ingest transformation from log lines to structured metadata. My current projects are too loosey-goosey to commit to that, but I highly recommend it if you want more easily searchable logs. 

### Observability Namespace

- cluster/namespaces/core-observe.yaml

I run it with auth shut off since I expose it over tailscale but as a paranoid measure I still set the admin user and admin password for grafana.

#### Observability Secrets

- grafana-admin-user
- grafana-admin-password

### Observability Applications

- cluster/apps/core-alloy.yaml
- cluster/apps/core-grafana.yaml
- cluster/apps/core-loki.yaml
- cluster/apps/core-prometheus.yaml

### Observability Resources

- cluster/resources/alloy/values.yaml
- cluster/resources/grafana/ingress.yaml
- cluster/resources/grafana/values.yaml
- cluster/resources/loki/values.yaml
- cluster/resources/prometheus/values.yaml