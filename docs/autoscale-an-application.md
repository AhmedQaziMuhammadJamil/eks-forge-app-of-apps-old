{/* This doc is aggregated into the EKS Forge documentation site: https://eks-forge.readthedocs.io/latest/. It is not meant to be read directly in this repository. */}

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# How to Autoscale an Application

This guide shows you how to scale an app's pods with its load, from the capacity of one pod: pick the metric to scale on, add an HPA or a KEDA `ScaledObject`, then check the scale out with a load test. You need it when a load test shows your app's traffic needs more pods than a fixed replica count gives it. It assumes you've measured one pod's capacity and added the k6 load test, as in [Find One Pod's Capacity](/docs/applications/load-testing/load-test-an-application/#find-one-pods-capacity), on a branch of your app of apps fork.

If you're new to autoscaling in EKS Forge, read [How Autoscaling Works](/docs/compute/how-autoscaling-works/) first.

Every file below goes next to your app's files: in `manifests/<name>/` for plain manifests, or in `templates/` for a Helm chart.

## Pick the Scaling Metric

Pick the metric that grows with the load of your app, and set its target at about 70% of the pod's capacity. The rest is headroom for the traffic that arrives while new pods start (see [From a Scale Out to a New Node](/docs/compute/how-autoscaling-works/#from-a-scale-out-to-a-new-node)).

| Workload | Metric | Autoscaler |
|----------|--------|------------|
| CPU-bound requests (e.g. encoding, compression) | CPU usage | HPA |
| Short requests of similar cost | Requests per second per pod | KEDA, `prometheus` trigger |
| Requests that wait on a database or another service | In-flight requests per pod, if the app exposes them | KEDA, `prometheus` trigger |
| Queue workers | Queue depth (e.g. SQS messages visible) | KEDA, the queue's scaler |
| Inference servers | Requests waiting in the server's queue | KEDA, `prometheus` trigger |

For podinfo, the target is 300 requests per second per pod, about 70% of its 430.

## Add the Autoscaler

<Tabs groupId="autoscaler">
<TabItem value="hpa" label="HPA">

Add a [`HorizontalPodAutoscaler`](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) that targets your app's `Deployment`, with its range of replicas and the CPU usage to hold:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: <name>
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: <name>
  minReplicas: 1
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: <percent>
```

The HPA measures usage as a share of the CPU `requests`, so set one on every container. Set `averageUtilization` to 70% of the pod's CPU usage at capacity, as a percent of its CPU `requests`. For example, a pod that uses twice its request at capacity is at 200%, so set `140`.

</TabItem>
<TabItem value="keda" label="KEDA">

Add a [KEDA `ScaledObject`](https://keda.sh/docs/latest/reference/scaledobject-spec/) that targets your app's `Deployment`. KEDA creates and owns the HPA. For example, podinfo scales on its requests per second, in [`manifests/podinfo/podinfo-scaledobject.yaml`](../manifests/podinfo/podinfo-scaledobject.yaml):
```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: podinfo
spec:
  scaleTargetRef:
    name: podinfo
  minReplicaCount: 1
  maxReplicaCount: 10
  fallback:
    failureThreshold: 3
    replicas: 1
    behavior: currentReplicasIfHigher
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://kube-prometheus-stack-prometheus.monitoring.svc.cluster.local:9090
        query: sum(rate(http_request_duration_seconds_count{namespace="podinfo"}[2m]))
        threshold: "300"
        ignoreNullValues: "false"
  ...
```

In it:
- `query`: the total for all pods. KEDA divides it by the number of replicas and compares the result to `threshold`, the target per pod. Keep the probe and scrape requests in it: they add little next to `threshold`, and they keep the series alive while the app is idle.
- `failureThreshold`: the number of failed reads of the metric in a row before the fallback applies.
- `replicas`: the replicas to fall back to.
- `behavior: currentReplicasIfHigher`: keeps the current replicas instead, if there are more.
- `ignoreNullValues: "false"`: counts a query with no result as a failed read, not as `0`.

To understand why the fallback never scales the app down, see [When Something Fails](/docs/compute/how-autoscaling-works/#when-something-fails).

For another trigger, see KEDA's [Scalers](https://keda.sh/docs/latest/scalers/). A trigger on a source other than Prometheus needs a matching egress rule in [`charts/scaling/keda/templates/network-policy-operator.yaml`](../charts/scaling/keda/templates/network-policy-operator.yaml). A trigger on an AWS source, like SQS, also needs IAM permissions, and EKS Forge gives the KEDA operator no IAM role yet: add one in the catalog first. For the other limits KEDA sets, see [Why KEDA](/docs/compute/how-autoscaling-works/#why-keda).

</TabItem>
</Tabs>

Set `maxReplicas` (or `maxReplicaCount`) to the most pods the slowest downstream dependency can serve, as noted in [Check What Scaling Can't Fix](/docs/applications/load-testing/load-test-an-application/#check-what-scaling-cant-fix). For the other limits on a scale out, see [What Caps a Scale Out](/docs/compute/how-autoscaling-works/#what-caps-a-scale-out).

Remove `replicas` from the `Deployment`, and from the per-environment values files if they set it. The HPA sets it, and ArgoCD would revert it to the manifest's value on every sync.

## Prepare for the Scale Out

Before trusting the autoscaler:
- Set a `readinessProbe`, so a new pod only receives traffic once it can serve it.
- In `prod`, set `minReplicas` (or `minReplicaCount`) to at least `2`, so one pod's failure or eviction never takes the app down (see [Configure an App per Environment](/docs/applications/configure-an-app-per-environment/)). A value per environment needs a Helm chart: a plain-manifest app uses the same `minReplicas` in every environment, so set it to `2` everywhere.
- Keep the app on a NodePool Karpenter scales (e.g. `elastic`), so new pods get nodes instead of staying `Pending` (see [Schedule Pods](/docs/compute/schedule-pods/)).
- Add a [`PodDisruptionBudget`](https://kubernetes.io/docs/tasks/run-application/configure-pdb/), so Karpenter never evicts all your replicas at once (see [Scale Down and Disruption](/docs/compute/how-autoscaling-works/#scale-down-and-disruption)).

For the `PodDisruptionBudget`, set `maxUnavailable` to `1`, and `selector` to your app's pod labels:
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: <name>
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: <name>
```

Use `maxUnavailable`, not `minAvailable`: it follows the replicas the HPA sets. A `minAvailable` equal to `minReplicas` blocks every eviction while the app runs at its minimum, so Karpenter can't consolidate its node. The budget only protects an app from 2 replicas up: at 1, its single pod can still be evicted. It also only limits evictions, so it doesn't keep AWS from reclaiming a spot node.

## Check the Scale Out Under Load

Push and sync, as in [Test in Dev](/docs/applications/add-edit-or-remove-an-app/#test-in-dev). Then check that the autoscaler exists. An HPA shows its targets, and a `ScaledObject` shows `True` in its `READY` column:
```bash
kubectl get hpa <name> -n <namespace>
kubectl get scaledobject <name> -n <namespace>
```

In your k6 script, replace `options` with a [`ramping-arrival-rate`](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-arrival-rate/) scenario, which ramps the requests per second whatever the latency, so a slow scale out shows instead of slowing k6 down. Ramp its `stages` past the expected peak, as fast as real traffic ramps up (see [Define the Target](/docs/applications/load-testing/load-test-an-application/#define-the-target)), with each `target` in requests per second, and size `maxVUs` as in [Right-Size Under Load](/docs/applications/load-testing/load-test-an-application/#right-size-under-load):
```js
export const options = {
  scenarios: {
    past_the_peak: {
      executor: 'ramping-arrival-rate',
      startRate: 0,
      timeUnit: '1s',
      preAllocatedVUs: 20,
      maxVUs: 200,
      stages: [
        { duration: '2m', target: <peak> },
        { duration: '2m', target: <above the peak> },
        { duration: '2m', target: 0 },
      ],
    },
  },
};
```

Push and sync again. Then create a `Job` from the `CronJob`, replacing `<job>` with a new name for this run (e.g. `k6-loadtest-2`):
```bash
kubectl create job --from=cronjob/k6-loadtest <job> -n <namespace>
```

Follow k6's output. It ends with a summary of the run, including the share of failed requests (`http_req_failed`) and the response times (`http_req_duration`):
```bash
kubectl logs -f job/<job> -n <namespace>
```

In another terminal, watch the autoscaler add replicas as the load grows, then remove them. The removal comes well after k6 stops, once the metric has stayed low for the HPA's scale-down stabilization window (see [Scale Down and Disruption](/docs/compute/how-autoscaling-works/#scale-down-and-disruption)):

<Tabs groupId="autoscaler">
<TabItem value="hpa" label="HPA">

```bash
kubectl get hpa <name> -n <namespace> -w
```

If its `TARGETS` column keeps showing `<unknown>`, the HPA can't read the CPU usage. Its events say why, most often a container with no CPU `requests`:
```bash
kubectl describe hpa <name> -n <namespace>
```

</TabItem>
<TabItem value="keda" label="KEDA">

KEDA names the HPA it creates `keda-hpa-<name>`. Its `TARGETS` column shows the metric per pod against `threshold`:
```bash
kubectl get hpa keda-hpa-<name> -n <namespace> -w
```

If `TARGETS` shows `<unknown>`, or the `ScaledObject` shows `Fallback=True`, KEDA can't read the trigger's metric. The `ScaledObject`'s conditions say so, and the KEDA operator's logs hold the trigger's error (e.g. Prometheus unreachable):
```bash
kubectl describe scaledobject <name> -n <namespace>
kubectl logs -n keda -l app.kubernetes.io/name=keda-operator
```

</TabItem>
</Tabs>

If every request fails, a network policy is dropping them. See [Find Dropped Traffic](/docs/security/write-network-policies/#find-dropped-traffic).

Once the run ends, check the latency in k6's summary (`http_req_duration`) against the SLO. If the latency breaks the SLO, the app scaled too late: lower the target, raise `minReplicas`, or check what kept new pods from starting (see [What Caps a Scale Out](/docs/compute/how-autoscaling-works/#what-caps-a-scale-out)). Then run again, with a new `Job` name.

## Load Test Through the Load Balancer

Skip this section if your app has no SLO measured at its ALB (see [Measure at the Load Balancer](/docs/monitoring/paging/add-an-slo-and-page-alert/#measure-at-the-load-balancer)).

Run k6 from your machine against the app's public URL, with [`scripts/k6/alb-load-test.js`](../scripts/k6/alb-load-test.js). Its requests then go through the ALB, like a user's.

[Install k6](https://grafana.com/docs/k6/latest/set-up/install-k6/) on your machine.

k6 times each response from your machine, round trip to the ALB included. The script subtracts that round trip to approximate the ALB's `TargetResponseTime`. Measure it, replacing `<url>` with your app's public URL, like `https://podinfo.public.dev.<base_domain>/`:
```bash
for i in $(seq 10); do curl -s -o /dev/null -w '%{time_connect}\n' <url>; done
```

Each line is one TCP handshake, about one round trip, in seconds. Take a typical value in milliseconds as `<rtt>` (e.g. `0.045` gives `45`).

From the root of your app of apps fork, send a steady rate of requests, replacing `<peak>` with the expected peak from [Define the Target](/docs/applications/load-testing/load-test-an-application/#define-the-target):
```bash
k6 run -e BASE_URL=<url> -e RATE=<peak> -e DURATION=10m -e RTT_MS=<rtt> scripts/k6/alb-load-test.js
```

The script reads these inputs:

| Input | Default | What it sets |
|---|---|---|
| `BASE_URL` | none, required | The URL to request |
| `RATE` | `200` | Requests per second, whatever the response time |
| `DURATION` | `10m` | How long the run lasts |
| `RTT_MS` | `0` | The round trip to subtract, in milliseconds |
| `VUS` | `200` | Virtual users k6 starts with |
| `MAX_VUS` | `1000` | Virtual users k6 can add to keep up the rate |

k6's summary counts `server_fast` and `server_slow`, the requests in 100ms or less and over it, and `status_5xx`. The 100ms is podinfo's latency threshold, set in the script: change it to your SLO's. They're approximate, since the round trip varies during a run. The ALB's metrics are the reference.

During the run, watch your SLOs in Grafana's **SLO / Detail** dashboard and their alerts in Prometheus, as in [Check the SLOs](/docs/monitoring/paging/add-an-slo-and-page-alert/#check-the-slos). The ALB's metrics reach Prometheus 3 to 5 minutes late, so wait that long before reading the effect of a change in load. If the SLO breaks, change the autoscaler as in [Check the Scale Out Under Load](#check-the-scale-out-under-load), then run again.

## Promote to Prod

Open a pull request and merge it, as in [Open a Pull Request](/docs/applications/add-edit-or-remove-an-app/#open-a-pull-request). The autoscaler, the `PodDisruptionBudget`, and the `CronJob` ship to `staging` and `prod` with your next release (see [Release an App Change](/docs/applications/release-an-app-change/)). The `CronJob` stays suspended there until someone triggers it.

After the release, watch the app's dashboards and the SLO alerts under real traffic, and adjust the target if real requests cost more or less than the test's.

## Clean Up

Delete each `Job` once you've read its output:
```bash
kubectl delete job <job> -n <namespace>
```
