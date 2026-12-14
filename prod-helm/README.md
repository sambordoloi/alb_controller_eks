# Prod chart

This chart describes the controller already running in `proxy-sync-ms` on `prod-dc`. `prod-values.yaml` uses the live replicas, resources, node label, ingress class `alb`, and `--cluster-name=your-cluster-name`.

The EKS cluster name is `prod-dc`. The running container arg is still `your-cluster-name`. This chart keeps that arg so a dry-run does not change it.

## Dry-run

Run this on the prod host, with `kubectl` pointed at `prod-dc`. It prints the difference and does not apply anything.

From the repo root:

```bash
helm template aws-load-balancer-controller prod-helm \
  --namespace proxy-sync-ms \
  -f prod-helm/prod-values.yaml \
  | kubectl diff -f -
```

No output means the rendered objects match the cluster. A diff means applying the chart would change those fields. `kubectl diff` exits 1 when there is a difference.

Review that output before any install. Do not run `helm upgrade` or `kubectl apply` until the diff is acceptable.
