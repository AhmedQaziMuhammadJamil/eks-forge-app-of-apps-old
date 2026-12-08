{/* This doc is aggregated into the EKS Forge documentation site: https://eks-forge.readthedocs.io/latest/. It is not meant to be read directly in this repository. */}

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# How to Load Test an Application

This guide shows you how to measure the requests per second one pod of an HTTP app handles while meeting its SLOs: send it load with [k6](https://grafana.com/docs/k6/latest/) from inside the cluster, right-size the pod under that load, then ramp past what it handles. You need it when you add an app that must scale with its traffic, or before a release changes how it handles load.

It assumes that:
- You've created a branch in your app of apps fork, as in [Point Dev at Your Branch](/docs/applications/add-edit-or-remove-an-app/#point-dev-at-your-branch).
- Your app runs in `dev`. If not, follow [Test in Dev](/docs/applications/add-edit-or-remove-an-app/#test-in-dev) first.
- Prometheus scrapes the app metrics its SLOs need, such as a request count and a latency histogram. If not, follow [Monitor a New App](/docs/monitoring/monitor-a-new-app/) first.

If you're new to load testing in EKS Forge, read [How Load Testing Works](/docs/applications/load-testing/how-load-testing-works/) first.

Every file below goes next to your app's files: in `manifests/<name>/` for plain manifests, or in `templates/` for a Helm chart.

## Define the Target

Write down two things before any test:
- **The SLOs**: each sets the share of requests that must meet a condition, such as a maximum latency or a status code that isn't an error. Most HTTP apps have a latency SLO and an availability SLO. podinfo, the example on this page, has both: 99% of requests in 100ms or less, and 99% of requests without a 5xx status. If the app has SLOs already, use them (see [Add an SLO & Page Alert](/docs/monitoring/paging/add-an-slo-and-page-alert/)).
- **The traffic pattern**: the expected peak in requests per second, and how fast traffic ramps up to it. Take both from the app's live traffic if it serves any, read from its dashboards in Grafana (see [Explore Your Metrics](/docs/monitoring/get-started/metrics/)). Otherwise, take them from your capacity planning.

:::warning
This load test calls your app's `Service` directly, so its requests never reach the ALB. An SLO measured at the ALB, like podinfo's, doesn't see them (see [Measure at the Load Balancer](/docs/monitoring/paging/add-an-slo-and-page-alert/#measure-at-the-load-balancer)). The test still finds one pod's capacity. To check such an SLO under load, follow [Load Test Through the Load Balancer](/docs/applications/load-testing/autoscale-an-application/#load-test-through-the-load-balancer) after this guide.
:::

## Add the Load Test

A load test is a k6 script, a suspended `CronJob` that runs it, and network policies that let k6 reach your app.

### Write the k6 Script

Copy [`manifests/podinfo/k6-loadtest-script.yaml`](../manifests/podinfo/k6-loadtest-script.yaml) next to your app's files: a `ConfigMap` named `k6-loadtest-script`, holding the script under its `script.js` key. Replace its `options` so the script first sends a steady load, with a [`constant-arrival-rate`](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/) scenario: a fixed number of requests per second. In the script, set:
- The URL of your app's `Service`, as `http://<service>.<namespace>.svc.cluster.local:<port>/`, with the `Service` port.
- `rate`: the peak from [Define the Target](#define-the-target), divided by the fewest pods you plan to run in `prod` (at least `2`, so the app keeps serving requests when one pod fails). The test runs your app at one pod (see [Run One Replica](#run-one-replica)), so that pod receives the share of the peak one pod receives in `prod`.
- `duration`: longer than you expect to need, since you stop the run yourself.

For example, for podinfo:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: k6-loadtest-script
data:
  script.js: |
    import http from 'k6/http';

    export const options = {
      scenarios: {
        steady_load: {
          executor: 'constant-arrival-rate',
          rate: 100,        // requests per second
          timeUnit: '1s',
          duration: '24h',  // stopped by deleting the Job
          preAllocatedVUs: 20,
          maxVUs: 100,
        },
      },
    };

    export default function () {
      http.get('http://podinfo.podinfo.svc.cluster.local:9898/');
    }
```

For another load shape, see k6's [Executors](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/).

### Add the CronJob

Copy [`manifests/podinfo/k6-loadtest-cronjob.yaml`](../manifests/podinfo/k6-loadtest-cronjob.yaml) next to your app's files. It needs no change, unless you run k6 outside the `elastic` NodePool (see [Schedule Pods](/docs/compute/schedule-pods/)). The `CronJob` is suspended, so it never runs on its own. It mounts the `k6-loadtest-script` `ConfigMap`:
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: k6-loadtest
spec:
  schedule: "0 0 1 1 *"
  suspend: true
  jobTemplate:
    spec:
      backoffLimit: 0
      template:
        metadata:
          labels:
            app.kubernetes.io/name: k6-loadtest
        spec:
          ...
          containers:
            - name: k6
              image: grafana/k6
              command: ["k6", "run", "/script/script.js"]
              ...
          volumes:
            - name: script
              configMap:
                name: k6-loadtest-script
            ...
```

For its other fields, see Kubernetes' [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) docs.

### Allow the Traffic

Your namespace denies all traffic by default, so allow k6's requests at both ends. If your app has no network policy yet, follow [Write Network Policies](/docs/security/write-network-policies/) first.

Copy [`manifests/podinfo/k6-loadtest-network-policy.yaml`](../manifests/podinfo/k6-loadtest-network-policy.yaml) next to your app's files. Under `egress`, set your app's pod labels and its container port, not the `Service` port:
```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: k6-loadtest
spec:
  endpointSelector:
    matchLabels:
      app.kubernetes.io/name: k6-loadtest
  egress:
    - toEndpoints:
        - matchLabels:
            app: podinfo
      toPorts:
        - ports:
            - port: "9898"
              protocol: TCP
```

Then, in your app's own policy, allow ingress from k6 on the same port. For example, in [`manifests/podinfo/podinfo-network-policy.yaml`](../manifests/podinfo/podinfo-network-policy.yaml):
```yaml
  ingress:
    ...
    - fromEndpoints:
        - matchLabels:
            app.kubernetes.io/name: k6-loadtest
      toPorts:
        - ports:
            - port: "9898"
              protocol: TCP
```

## Prepare the App

Run your app at one pod, without a CPU limit, so that pod receives the whole load and nothing caps its CPU usage.

### Run One Replica

Run your app at one pod while you test, so that pod receives the whole `rate`. You undo this change in [Restore the Replicas](#restore-the-replicas).

<Tabs groupId="autoscaler">
<TabItem value="hpa" label="HPA">

Set `minReplicas` and `maxReplicas` to `1` in your HPA.

</TabItem>
<TabItem value="keda" label="KEDA">

Add the `paused-replicas` annotation to your `ScaledObject`. KEDA holds the replicas at its value until you remove it:
```yaml
metadata:
  annotations:
    autoscaling.keda.sh/paused-replicas: "1"
```

</TabItem>
<TabItem value="none" label="No autoscaler">

If your `Deployment` sets `replicas` above `1`, set it to `1`.

</TabItem>
</Tabs>

### Remove the CPU Limit

Remove the CPU limit from your app's containers, and keep the memory limit. A CPU limit caps what the pods can use, so the Goldilocks recommendation you set the requests from could never rise above it. You set the CPU limit again at the end of [Right-Size Under Load](#right-size-under-load).

## Deploy to Dev

Deploy your change to `dev` by following [Test in Dev](/docs/applications/add-edit-or-remove-an-app/#test-in-dev), up to the sync. Then check that the `CronJob` exists, with `True` in its `SUSPEND` column, replacing `<namespace>` with your app's namespace:
```bash
kubectl get cronjob k6-loadtest -n <namespace>
```

## Right-Size Under Load

A pod's resources cap the load it handles, so size it first, from what it uses under realistic load. An idle app uses little CPU and memory, so its recommendation is low. A pod sized from it handles less load, and the capacity you measure on it is too low.

Start the steady load from [Write the k6 Script](#write-the-k6-script) by creating a `Job` from the `CronJob`. Replace `<job>` with a name for this run (e.g. `k6-steady-1`):
```bash
kubectl create job --from=cronjob/k6-loadtest <job> -n <namespace>
```

Each run needs a new name, unless you delete the previous `Job` first.

Follow k6's output:
```bash
kubectl logs -f job/<job> -n <namespace>
```

If every request fails, a network policy is dropping them: see [Find Dropped Traffic](/docs/security/write-network-policies/#find-dropped-traffic).

If k6 warns of insufficient VUs or reports `dropped_iterations`, k6 can't sustain the `rate`. Raise `maxVUs` in the script, push and sync, then delete the `Job` and start a new one.

Leave the load running, and check what the pods use under it:
```bash
kubectl top pod -n <namespace>
```

In Grafana, the **Kubernetes / Compute Resources / Pod** dashboard shows the same over time, in its **CPU Usage** and **Memory Usage** panels (see [Open a Dashboard](/docs/monitoring/get-started/metrics/#open-a-dashboard)).

Then open the app in Goldilocks, as in [Read the Recommendation](/docs/compute/right-size-a-workload/#read-the-recommendation). Wait until the **Guaranteed QoS** CPU and memory reach what `kubectl top pod` shows under the load, plus about 15%. Memory gets there within minutes. CPU can take several hours, since the recommendation also counts the past days of idle usage.

Once the recommendation is ready, stop k6 by deleting the `Job`:
```bash
kubectl delete job <job> -n <namespace>
```

Then set the requests from the recommendation, and the limits from your workload's shape, by following [Set the Requests and Limits](/docs/compute/right-size-a-workload/#set-the-requests-and-limits). Push and sync.

## Find One Pod's Capacity

Your app still runs one pod, from [Run One Replica](#run-one-replica), so that pod receives the whole load.

In the script, replace `options` with a [`ramping-vus`](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-vus/) scenario. Each of its `stages` ramps the number of virtual users to its `target`, over its `duration`. For example, the scenario in [`manifests/podinfo/k6-loadtest-script.yaml`](../manifests/podinfo/k6-loadtest-script.yaml) ramps up to 50 virtual users, then back down:
```js
export const options = {
  scenarios: {
    gaussian_load: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '45s', target: 2 },
        ...
        { duration: '45s', target: 50 },
        ...
        { duration: '45s', target: 2 },
      ],
      gracefulRampDown: '15s',
    },
  },
};
```

The `stages` must ramp past what one pod handles, so the share of requests that meets an SLO's condition drops below its objective before the run ends. Push, sync, then create a new `Job` and follow its output, as in [Right-Size Under Load](#right-size-under-load):
```bash
kubectl create job --from=cronjob/k6-loadtest <job> -n <namespace>
kubectl logs -f job/<job> -n <namespace>
```

Then, in Prometheus, as in [Run a Query in Prometheus](/docs/monitoring/get-started/metrics/#run-a-query-in-prometheus), graph the pod's requests per second, and for each SLO, the share of requests that meets its condition, from your app's own metrics. For example, for podinfo's requests per second, then the share of its requests in 100ms or less:
```promql
sum(rate(http_request_duration_seconds_count{namespace="podinfo", path!~"healthz|readyz|metrics"}[2m]))

sum(rate(http_request_duration_seconds_bucket{namespace="podinfo", path!~"healthz|readyz|metrics", le="0.1"}[2m]))
/
sum(rate(http_request_duration_seconds_count{namespace="podinfo", path!~"healthz|readyz|metrics"}[2m]))
```

For an availability SLO, graph the share of requests without a 5xx status the same way, from your app's request counter.

If the requests per second still grow at the highest `target`, one pod isn't saturated yet: raise the `target`s and run again.

The pod's capacity is the highest requests per second before either one of those shares drops below its SLO's objective (e.g. `0.99`), or the requests per second stop growing while k6 keeps adding virtual users. Check both: the app's own metrics only time a request once its handler starts, so they miss the time requests wait in a saturated pod. For example, one podinfo pod plateaus at about 430 requests per second, its CPU usage at its `50m` limit, while its histogram still shows 99% of requests in 100ms or less.

Once you've read the graphs, delete the `Job`:
```bash
kubectl delete job <job> -n <namespace>
```

k6's summary covers the whole ramp, past saturation included, so confirm the capacity with a steady run at that rate. Switch the script back to the `constant-arrival-rate` scenario from [Write the k6 Script](#write-the-k6-script), and set:
- `rate` to the capacity.
- `maxVUs` high enough that k6 reports no `dropped_iterations`.
- `duration` to a few minutes.
- A [threshold](https://grafana.com/docs/k6/latest/using-k6/thresholds/) per SLO: on `http_req_duration` for a latency SLO, and on `http_req_failed` for an availability SLO. By default, k6 counts a request as failed unless its status is between 200 and 399, so a 4xx counts too. For example, for podinfo's two SLOs:
```js
export const options = {
  thresholds: {
    http_req_duration: ['p(99)<100'],  // 99% of requests in 100ms or less
    http_req_failed: ['rate<0.01'],    // under 1% of requests fail
  },
  scenarios: {
    ...
  },
};
```

Push, sync, then create a new `Job` and follow its output, as above. k6 times each request from the client, wait included, so judge the capacity from k6's thresholds, not from the app's metrics. If k6 reports that a threshold failed, the capacity is too high: lower it and run again. Once every threshold passes, delete the `Job`.

## Restore the Replicas

Once you have the capacity, undo the change from [Run One Replica](#run-one-replica), then push and sync.

:::warning
The change is on your branch. If you merge it without undoing it, your app runs one pod in `staging` and `prod` after the next release.
:::

<Tabs groupId="autoscaler">
<TabItem value="hpa" label="HPA">

Restore `minReplicas` and `maxReplicas` in your HPA.

</TabItem>
<TabItem value="keda" label="KEDA">

Remove the `autoscaling.keda.sh/paused-replicas` annotation from your `ScaledObject`.

</TabItem>
<TabItem value="none" label="No autoscaler">

Restore your `Deployment`'s `replicas`.

</TabItem>
</Tabs>

## Decide Whether to Autoscale

The `rate` you right-sized the app at is a first guess: once the app serves real traffic in `prod`, right-size it again from that usage, by following [Right-Size a Workload](/docs/compute/right-size-a-workload/).

If your app already has an autoscaler, set its target from this capacity, as in [Pick the Scaling Metric](/docs/applications/load-testing/autoscale-an-application/#pick-the-scaling-metric). Otherwise, compare the expected peak with about 70% of one pod's capacity times the pods the app runs in `prod`:
- **The peak stays under it**: the app needs no autoscaler.
- **The peak goes above it**: either raise the app's `replicas` until the peak stays under it, or follow [Autoscale an Application](/docs/applications/load-testing/autoscale-an-application/), which sizes the autoscaler from this capacity and reuses this load test to check the scale out. A fixed number of pods reserves the CPU and memory of the peak at all times, while an autoscaler adds pods only under load.

Without an autoscaler, open a pull request with the new resource requests, the load test, and any change to `replicas`, and merge it, as in [Open a Pull Request](/docs/applications/add-edit-or-remove-an-app/#open-a-pull-request) and [Merge](/docs/applications/add-edit-or-remove-an-app/#merge). To ship it to `staging` and `prod`, see [Release an App Change](/docs/applications/release-an-app-change/).