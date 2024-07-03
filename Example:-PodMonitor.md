> [!NOTE] 
> Non stadard Kubernetes object, requires [Prometheus Operator](https://github.com/prometheus-operator/prometheus-operator).

Create a Deployment with a PodMonitor.

```yaml
services:
  deployment1:
    enabled: true
    podMonitor:
      enabled: true
      endpoint:
        port: prometheus
        interval: 10s
        honorLabels: true
    containers:
      container1:
        image:
          repository: camptocamp/image
          tag: latest
        ports:
          prometheus:
            containerPort: 9110
            protocol: TCP
```