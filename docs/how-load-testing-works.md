{/* This doc is aggregated into the EKS Forge documentation site: https://eks-forge.readthedocs.io/latest/. It is not meant to be read directly in this repository. */}
# How Load Testing Works

A load test sends synthetic requests to an app, to see how it holds and scales before real users find out for you. EKS Forge load tests podinfo with [k6](https://grafana.com/docs/k6/latest/), in two ways: from inside the cluster, and through its load balancer. This page explains how each is built, and why.
For the steps to load test your own app, see [Load Test an Application](/docs/applications/load-testing/load-test-an-application/). To then autoscale it, see [Autoscale an Application](/docs/applications/load-testing/autoscale-an-application/).

## Where k6 Runs
k6 can run in two places, and each tests a different part of the path a request takes:

| | Inside the cluster | Through the load balancer |
|---|---|---|
| **What it tests** | The app and its autoscaling | The whole path through the ALB, and the SLOs measured there |
| **Use it to** | Find one pod's capacity, and size the autoscaler on it | Check an SLO and its alerts under load |
| **Reaches** | Any app, private ones included | Public apps only |

The two complement each other: size the autoscaler inside the cluster, then check through the load balancer that users get the SLO.

## Inside the Cluster
This is the load test to size an app's autoscaling: it reaches any app, and shows how the app and its autoscaler behave under load.

### What It's Made Of
The in-cluster load test is three files, next to the app they target (see [`manifests/podinfo/`](../manifests/podinfo/)):
- A `ConfigMap` holding the k6 script, which says which URL k6 requests (the app's `Service`), and how many virtual users it runs over time.
- A suspended `CronJob`, which runs k6 with that script when you trigger it.
- A `CiliumNetworkPolicy`, which lets the k6 pod reach the app.

```mermaid
flowchart LR
    you["You"] -->|"create a Job from"| cron["CronJob<br/>k6-loadtest"]
    cron -->|"runs"| k6["k6 pod"]
    script["ConfigMap<br/>k6-loadtest-script"] -->|"mounted into"| k6
    k6 -->|"HTTP requests"| app["podinfo pods"]
```

### Why k6 Runs as a Pod
k6 runs as a pod, and calls the app's [`Service`](https://kubernetes.io/docs/concepts/services-networking/service/) by its cluster DNS name, like `podinfo.podinfo.svc.cluster.local`. The app needs no hostname, a private app needs no [Tailscale](/docs/networking/tailscale/) connection, and the load doesn't depend on your machine or its network.

The k6 pod runs on the [`elastic` NodePool](/docs/compute/how-pods-are-scheduled/#elastic-nodepool), like podinfo. Karpenter launches a node for it if none has room, and removes it after the run.

The trade-off is what the load skips. A user's request goes through the gateway and its load balancer before it reaches the app, and k6's doesn't. A run tells you how the app and its autoscaling behave, not how the whole path does. An SLO measured at the load balancer, like podinfo's, never sees the load (see [Measure at the Load Balancer](/docs/monitoring/paging/add-an-slo-and-page-alert/#measure-at-the-load-balancer)).

### Why a Suspended CronJob
A load test should run when you ask for it, not when it's deployed. A plain [`Job`](https://kubernetes.io/docs/concepts/workloads/controllers/job/) in git does the opposite: it runs once, as soon as ArgoCD syncs it, in every environment the app of apps repository deploys to. And running it again means deleting it first, so ArgoCD recreates it.

So k6 is declared as a [`CronJob`](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) with `suspend: true`, in [`manifests/podinfo/k6-loadtest-cronjob.yaml`](../manifests/podinfo/k6-loadtest-cronjob.yaml). A suspended `CronJob` never starts anything on its own: its `schedule` is required, but ignored. It only serves as a template, which `kubectl create job --from` copies into a `Job` each time you want a run.

A failed run isn't retried. Its `backoffLimit` and `restartPolicy` are set so that a k6 pod that fails stays failed, so the app never receives a second wave of load nobody asked for.

### The Script Lives in a ConfigMap
The script is a key of a `ConfigMap`, mounted into the k6 pod as a file. The pod runs the stock [`grafana/k6`](https://hub.docker.com/r/grafana/k6) image, so there's no image to build or push, and changing the load is a git change like any other.

podinfo's script, in [`manifests/podinfo/k6-loadtest-script.yaml`](../manifests/podinfo/k6-loadtest-script.yaml), uses k6's [`ramping-vus` executor](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-vus/). It ramps the number of virtual users up, each requesting podinfo in a loop, then back down, over a few minutes. One run then shows the app scaling up and scaling back down.

Each virtual user waits for its response before sending its next request. A slow app then receives fewer requests, which caps the load at what the app can serve. That suits finding a pod's capacity, not checking what users get (see [A Fixed Rate of Requests](#a-fixed-rate-of-requests)).

### Network Policies
podinfo's namespace denies all traffic by default, so k6's requests are dropped unless both ends allow them (see [Why Both Ends Need a Rule](/docs/security/how-network-policies-work/#why-both-ends-need-a-rule)). k6 has its own policy, [`manifests/podinfo/k6-loadtest-network-policy.yaml`](../manifests/podinfo/k6-loadtest-network-policy.yaml), which allows egress to podinfo. And [`manifests/podinfo/podinfo-network-policy.yaml`](../manifests/podinfo/podinfo-network-policy.yaml) allows ingress from k6.

k6 also resolves the `Service` name. It runs in the app's namespace, which carries the label [`kube-dns-egress.yaml`](../manifests/network-policies/cluster-wide/kube-dns-egress.yaml) selects, so it needs no DNS rule of its own.

## Through the Load Balancer
This is the load test to check an SLO measured at the load balancer, and its alerts, once the autoscaling is sized.

### Why k6 Runs From Your Machine
k6 runs on your machine, with [`scripts/k6/alb-load-test.js`](../scripts/k6/alb-load-test.js), against the app's public URL. Its requests go through the ALB like a user's, so the SLIs measured there, and their alerts, react to the load. It needs no manifest, and no network policy of its own: the app already accepts the ALB's traffic (see [Allow Gateway Traffic](/docs/networking/expose-an-app/#allow-gateway-traffic)).

The trade-offs are on your side. Only a public app can be reached this way, and your machine and its network cap the rate it can send.

### A Fixed Rate of Requests
The script uses k6's [`constant-arrival-rate` executor](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/): it starts a fixed number of requests per second, whatever the response time, as long as it has virtual users free to send them. Real users behave the same way: they don't wait for each other's requests to finish. A slow app then sees requests pile up, as it would in production, unlike with the in-cluster script.

### k6's Timings Are Approximate
The script reads each request's time to first byte, measured from your machine, so it includes the round trip to the ALB. The ALB's `TargetResponseTime` starts once the ALB forwards the request. The script subtracts the round trip you pass as `RTT_MS`, and counts each request as fast or slow against the SLO's threshold.

The round trip varies during a run, so those counts are approximate. The ALB's metrics, which the SLOs read, are the reference.

## What the Load Triggers
Wherever k6 runs, the app's [HorizontalPodAutoscaler](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) (HPA) and [Karpenter](https://karpenter.sh/) react to its load once it passes the HPA's target per pod. Below that, the app keeps its replicas. podinfo's HPA is created by [KEDA](https://keda.sh/), from a `ScaledObject`.

podinfo's `ScaledObject`, in [`manifests/podinfo/podinfo-scaledobject.yaml`](../manifests/podinfo/podinfo-scaledobject.yaml), keeps the requests per second (RPS) of each podinfo pod at a target. KEDA reads the total RPS from Prometheus and serves it to the HPA it created, which adds or removes pods to get back to that target, between its minimum and maximum number of replicas.

Pods need nodes. When a new pod doesn't fit on the existing `elastic` nodes, Karpenter launches one for it. When the load drops, the HPA removes the pods, and Karpenter removes the nodes left underused. For how these steps chain for any app, and what limits them, see [How Autoscaling Works](/docs/compute/how-autoscaling-works/).

```mermaid
---
title: One run against podinfo
---
sequenceDiagram
    autonumber
    participant k6 as k6
    participant podinfo as podinfo pods
    participant hpa as HPA
    participant karpenter as Karpenter
    k6->>podinfo: The load rises
    podinfo->>podinfo: RPS per pod goes above the HPA's target
    hpa->>podinfo: Adds pods
    karpenter->>podinfo: Launches a node for the pods that don't fit
    k6->>podinfo: The load drops or ends
    hpa->>podinfo: Removes pods
    karpenter->>podinfo: Removes the underused nodes
```

podinfo's `Deployment` sets no `replicas`, since the HPA owns that field (see [Why KEDA](/docs/compute/how-autoscaling-works/#why-keda)).

podinfo's `ScaledObject` also shortens the HPA's scale-down wait, so a run shows the scale down without waiting for the default. It's a demo setting: a real app keeps the default (see [Scale Down and Disruption](/docs/compute/how-autoscaling-works/#scale-down-and-disruption)).

But podinfo never scales down blind. Its query counts every request podinfo serves, probes and Prometheus scrapes included, so its series exists as long as Prometheus scrapes podinfo. An empty result then means a lost scrape, not an idle app, and the `fallback` holds the current replicas (see [When Something Fails](/docs/compute/how-autoscaling-works/#when-something-fails)). The fields that set this are in [Add the Autoscaler](/docs/applications/load-testing/autoscale-an-application/#add-the-autoscaler).
