# Signoz
Signoz is a visualization dashboard for opentemetry as a centralized obsirvability tool for Logs, Metrics, And tracers.

## Installation

### Signoz
```bash
helm repo add signoz https://charts.signoz.io
helm show values signoz/signoz > signoz-values.yaml
```

edit `global.clusterDomain` and `global.clusterName` to <Your-cluster-name>


```bash
helm upgrade --install -n signoz-otel --create-namespace signoz signoz/signoz -f signoz-values.yaml --wait --timeout 3h
```
Just wait for data migration to be done and all pods to be in `Ready` status.

Then forwarard signoz pod and start the setup:

You'll see steps:

- Send your logs >> need to install k8s-infra

- Send your Matrics >> need to install k8s-infra

- Send your Traces >> Maybe later (It may require developers as it depends on library)

### K8s-infra
You need this to deploy the agent which will send the data from the nodes.

first get the values for customization
```bash
helm show values signoz/k8s-infra > k8s-infra-values.yaml
```

Set the endpoint to send the data. (I had some issuus so i did both endpoint).
```yaml
otelAgent:
  config:
    exporter: {}
```
with
```yaml
otelAgent:
  config:
    exporters:
      otlp:
        endpoint: signoz-otel-collector:4317
      otlphttp:
        endpoint: http://signoz-otel-collector:4318
```

And do the same with `otelDeployment`

Also to get GPU monitor running, you need to screp the data from the dcgm exporter, so add the following:
```yaml
otelDeployment:
  config:
    recievers:
      prometheus:
        config:
          scrape_configs:
            - job_name: 'dcgm-exporter'
              scrape_interval: 30s  # Adjust based on your needs (e.g., 15s for more frequent)
              static_configs:
                - targets: ['nvidia-dcgm-exporter.gpu-operator.svc.<your-cluster-name>:9400']

#####################
    service:
      pipelines:
        metrics/dcgm:
          receivers: [prometheus]  # Add to existing receivers if any
          processors: [batch]      # Ensures efficient batching
          exporters: [otlp, otlphttp]            # Uses the default OTLP exporter to SigNoz
```

```bash
helm upgrade --install -n signoz-otel k8s-infra signoz/k8s-infra -f k8s-infra-values.yaml
```

Then apply the ingress:
```bash
kubectl apply -f ingress-signoz.yaml
```

References:
- https://signoz.io/docs/collection-agents/k8s/k8s-infra/install-k8s-infra/
- https://github.com/SigNoz/charts/blob/main/README.md
- Some of ChatGPT
- https://signoz.io/guides/kubernetes-monitoring-prometheus/