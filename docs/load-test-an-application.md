{/* This doc is aggregated into the EKS Forge documentation site: https://eks-forge.readthedocs.io/latest/. It is not meant to be read directly in this repository. */}

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# How to Load Test an Application

This guide shows you how to find how much load one pod of an app handles within its SLO: send it load with [k6](https://grafana.com/docs/k6/latest/) from inside the cluster, right-size the pod under that load, then ramp past what it handles. It ends with one pod's capacity, in requests per second. You need it when you add an app that must scale with its traffic, or before a release changes how it handles load. It assumes you've created a branch in your app of apps fork, as in [Point Dev at Your Branch](/docs/applications/add-edit-or-remove-an-app/#point-dev-at-your-branch), and that your app runs in `dev` (if not, follow [Test in Dev](/docs/applications/add-edit-or-remove-an-app/#test-in-dev) first).

If you're new to load testing in EKS Forge, read [How Load Testing Works](/docs/applications/load-testing/how-load-testing-works/) first.

Every file below goes next to your app's files: in `manifests/<name>/` for plain manifests, or in `templates/` for a Helm chart.

## Define the Target

Write down two things before any test:
- **The SLO**: what users must get, e.g. 99% of requests in 100ms or less. If the app has SLOs already, use them (see [Add an SLO & Page Alert](/docs/monitoring/paging/add-an-slo-and-page-alert/)).
- **The traffic pattern**: the expected peak in requests per second, and how fast traffic ramps up to it. If the app already serves real traffic, read its current peak from its dashboards in Grafana (see [Explore Your Metrics](/docs/monitoring/get-started/metrics/)).

## Check What Scaling Can't Fix

More pods only help if the app is stateless: any pod can serve any request, and a pod can be removed at any time.

Then list what the app calls downstream (a database, a queue, another service). Adding pods doesn't scale them. Each new pod also opens its own connections, so a scale out can exhaust a database's connection limit. Note how many pods the slowest downstream dependency can serve: it caps the app's autoscaling.

## Add the Load Test

A load test is a k6 script, a suspended `CronJob` that runs it, and a network policy that lets k6 reach your app.

### Write the k6 Script

Add a `ConfigMap` named `k6-loadtest-script`, holding the script under its `script.js` key. In the script, set:
- The URL of your app's `Service`, as `http://<service>.<namespace>.svc.cluster.local:<port>/`, with the `Service` port.
- The `stages`: each one ramps the number of virtual users to its `target`, over its `duration`.

For example, [`manifests/podinfo/k6-loadtest-script.yaml`](../manifests/podinfo/k6-loadtest-script.yaml) ramps up to 50 virtual users, then back down:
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

    export default function () {
      http.get('http://podinfo.podinfo.svc.cluster.local:9898/');
    }
```

You run this ramp in [Find One Pod's Capacity](#find-one-pods-capacity). The next section swaps it for a steady load first, so keep a copy.

For another load shape, see k6's [Executors](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/).

### Add the CronJob

Copy [`manifests/podinfo/k6-loadtest-cronjob.yaml`](../manifests/podinfo/k6-loadtest-cronjob.yaml) next to your app's files, unchanged. It's suspended, so it never runs on its own, and it mounts the `k6-loadtest-script` `ConfigMap`:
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

It runs k6 on the `elastic` NodePool. To place it elsewhere, see [Schedule Pods](/docs/compute/schedule-pods/).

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

### Deploy to Dev

Deploy your change to `dev` by following [Test in Dev](/docs/applications/add-edit-or-remove-an-app/#test-in-dev), up to the sync. Then check that the `CronJob` exists, with `True` in its `SUSPEND` column, replacing `<namespace>` with your app's namespace:
```bash
kubectl get cronjob k6-loadtest -n <namespace>
```

## Right-Size Under Load

A pod's capacity depends on its CPU and memory: with a CPU limit, the CPU a pod gets caps the load it handles. So set its `requests` and `limits` first, from what it uses under realistic load. A recommendation read while the app is idle is too low, and so is a capacity measured on a pod sized from it.

In the `ConfigMap`, under `script.js`, replace `options` with a [`constant-arrival-rate`](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/) scenario, which sends a steady number of requests per second. Set `rate` so each pod gets its share of the peak from [Define the Target](#define-the-target): the peak divided by the pods your app runs in `prod` (`2` for a new app), times the pods your app runs in `dev`. Set `duration` longer than you expect to need, since you stop the run yourself:
```js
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
```

Push and sync, as in [Test in Dev](/docs/applications/add-edit-or-remove-an-app/#test-in-dev). Then create a `Job` from the `CronJob`, replacing `<job>` with a name for this run (e.g. `k6-steady-1`):
```bash
kubectl create job --from=cronjob/k6-loadtest <job> -n <namespace>
```

Each run needs a new name, unless you delete the previous `Job` first.

:::warning
This load isn't what your users send. k6 calls your app's `Service` directly, so its requests skip the gateway and its ALB, and an SLO measured at the ALB never sees them. To test such an SLO, see [Load Test Through the Load Balancer](/docs/applications/load-testing/autoscale-an-application/#load-test-through-the-load-balancer).
:::

Follow k6's output:
```bash
kubectl logs -f job/<job> -n <namespace>
```

If k6 warns of insufficient VUs or reports `dropped_iterations`, it can't keep up the `rate`: raise `maxVUs`.

Leave the load running, and check what the pods use under it:
```bash
kubectl top pod -n <namespace>
```

If the pods' CPU sits at their limit, the load is more than they can serve, and the recommendation stays capped below what it needs. Lower `rate` or run more pods, and start again.

Then open the app in Goldilocks, as in [Read the Recommendation](/docs/compute/right-size-a-workload/#read-the-recommendation). The recommendation comes from the pods' usage over the past days, weighted toward the most recent, so it catches up with the new load slowly. Memory usually catches up sooner, but CPU can take several hours: until then, its recommendation can stay at the idle value without changing. It's ready once the **Guaranteed QoS** CPU and memory reach what `kubectl top pod` shows under the load.

Once the recommendation is ready, stop k6 by deleting the `Job`:
```bash
kubectl delete job <job> -n <namespace>
```

Then set the requests and limits from the recommendation, by following [Set the Requests and Limits](/docs/compute/right-size-a-workload/#set-the-requests-and-limits). Push and sync.

## Find One Pod's Capacity

Run your app at one pod, so the whole load lands on it. If it has no autoscaler and its `Deployment` sets no `replicas`, it already runs one pod. If it sets more, set `replicas` to `1` in `dev` until the test is over.

If the app already has an autoscaler, pause it at one pod instead:

<Tabs groupId="autoscaler">
<TabItem value="hpa" label="HPA">

Set `minReplicas` and `maxReplicas` to `1` in your HPA, then push and sync.

</TabItem>
<TabItem value="keda" label="KEDA">

Annotate your `ScaledObject`. KEDA holds the replicas at the annotation's value until you remove it:
```bash
kubectl annotate scaledobject <name> -n <namespace> autoscaling.keda.sh/paused-replicas="1"
```

</TabItem>
</Tabs>

In the script, restore the `ramping-vus` scenario of [`manifests/podinfo/k6-loadtest-script.yaml`](../manifests/podinfo/k6-loadtest-script.yaml). Its `stages` must ramp past what one pod handles, so the latency breaks before the end of the run. If the requests per second still grow at the highest `target`, raise it and run again. Push, sync, then create a new `Job` and follow its output, as in [Right-Size Under Load](#right-size-under-load):
```bash
kubectl create job --from=cronjob/k6-loadtest <job> -n <namespace>
kubectl logs -f job/<job> -n <namespace>
```

Then, in Prometheus (see [Explore Your Metrics](/docs/monitoring/get-started/metrics/)), graph the pod's requests per second and the share of requests within the SLO's latency. For example, for podinfo's SLO of 100ms or less:
```promql
sum(rate(http_request_duration_seconds_count{namespace="podinfo", path!~"healthz|readyz|metrics"}[2m]))

sum(rate(http_request_duration_seconds_bucket{namespace="podinfo", path!~"healthz|readyz|metrics", le="0.1"}[2m]))
/
sum(rate(http_request_duration_seconds_count{namespace="podinfo", path!~"healthz|readyz|metrics"}[2m]))
```

The pod's capacity is the highest requests per second before either the second query drops below the SLO's objective (e.g. `0.99`), or the requests per second stop growing while k6 keeps adding virtual users.

For example, one podinfo pod plateaus at about 430 requests per second, its CPU pinned at its `50m` limit, while its own histogram still shows 99% of requests in 100ms or less.

That's why the plateau counts as much as the SLO query. The app's own histogram only times a request once its handler starts, so it misses the time requests wait in a saturated pod. k6 times each request from the client, wait included, so trust k6 where they disagree.

k6's summary covers the whole ramp, past saturation included, so confirm the capacity with a steady run at it. Switch the script back to the `constant-arrival-rate` scenario from [Right-Size Under Load](#right-size-under-load), with `rate` set to the capacity, `maxVUs` raised until k6 reports no `dropped_iterations`, a `duration` of a few minutes, and a [threshold](https://grafana.com/docs/k6/latest/using-k6/thresholds/) on the SLO's latency, e.g. for 99% in 100ms or less:
```js
export const options = {
  thresholds: {
    http_req_duration: ['p(99)<100'],
  },
  scenarios: {
    ...
  },
};
```

Push, sync, then create a new `Job` and follow its output, as above. If k6 reports the threshold as crossed, the capacity is too high: lower it and run again.

Once you have the capacity, put the app back as it was: restore the `Deployment`'s `replicas`, revert the HPA change, or remove the annotation with `kubectl annotate scaledobject <name> -n <namespace> autoscaling.keda.sh/paused-replicas-`.

## Decide Whether to Autoscale

If the expected peak stays under about 70% of the capacity times the pods the app runs in `prod`, it needs no autoscaler: open a pull request with the new requests and the load test, as in [Open a Pull Request](/docs/applications/add-edit-or-remove-an-app/#open-a-pull-request), and ship it with [Release an App Change](/docs/applications/release-an-app-change/). Otherwise, scale the app on its capacity by following [Autoscale an Application](/docs/applications/load-testing/autoscale-an-application/), which reuses this load test to check the scale out.

## Clean Up

Delete each `Job` once you've read its output:
```bash
kubectl delete job <job> -n <namespace>
```
