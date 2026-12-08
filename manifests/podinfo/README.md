<!-- This doc is aggregated into the EKS Forge documentation site: https://eks-forge.readthedocs.io/latest/docs/reference/manifests/podinfo/. It is not meant to be read directly in this repository. -->

# `podinfo` Manifests Reference

The [`podinfo` manifests](./) deploy [stefanprodan/podinfo](https://github.com/stefanprodan/podinfo), a sample app used to verify an end-to-end deploy, meant to be swapped for a real app in a fork. Exposes `/metrics`, scraped via the bundled `ServiceMonitor`. Also demos autoscaling on requests per second with a KEDA `ScaledObject`, see [How Load Testing Works](/docs/applications/load-testing/how-load-testing-works/) and [How Autoscaling Works](/docs/compute/how-autoscaling-works/).

## What's Inside

- **[podinfo-deployment.yaml](podinfo-deployment.yaml)**: the app itself
- **[podinfo-svc.yaml](podinfo-svc.yaml)**: `ClusterIP` service, fronts the deployment
- **[podinfo-network-policy.yaml](podinfo-network-policy.yaml)**: `CiliumNetworkPolicy`, ingress from the ALB, kubelet probes, and Prometheus
- **[podinfo-servicemonitor.yaml](podinfo-servicemonitor.yaml)**: tells `kube-prometheus-stack` to scrape `/metrics`
- **[podinfo-slo.yaml](podinfo-slo.yaml)**: Sloth `PrometheusServiceLevel`, availability (non-5xx) and latency (100ms or less) [SLOs](/docs/monitoring/paging/how-slo-alerting-works/#podinfos-slos) at 99% over 30 days, measured at podinfo's ALB from the CloudWatch metrics [`yace`](/docs/reference/helm_charts/monitoring/yace/) exports. Its burn-rate alerts carry `component: slo`, see the [`sloth` Helm Chart](/docs/reference/helm_charts/monitoring/sloth/) reference
- **[podinfo-down.yaml](podinfo-down.yaml)**: `PrometheusRule` paging on `PodinfoDown` when the blackbox probe of podinfo's public URL fails for 5m. With little or no traffic the ALB SLIs can't be relied on to page, so this alert covers a full outage
- **[podinfo-scaledobject.yaml](podinfo-scaledobject.yaml)**: KEDA `ScaledObject` on requests per second from Prometheus, the load-testing demo target. While the metric is unreadable (Prometheus down, or no podinfo series), the replicas never go down. See the [`keda` Helm Chart](/docs/reference/helm_charts/scaling/keda/) reference
- **[k6-loadtest-cronjob.yaml](k6-loadtest-cronjob.yaml)**: suspended `CronJob`, triggers a k6 run on demand
- **[k6-loadtest-script.yaml](k6-loadtest-script.yaml)**: `ConfigMap` holding the k6 script the CronJob runs
- **[k6-loadtest-network-policy.yaml](k6-loadtest-network-policy.yaml)**: `CiliumNetworkPolicy`, egress from the k6 pods to podinfo
