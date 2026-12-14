# Apply the simple install

One AWS Load Balancer Controller per cluster. Environment settings are in `values.yaml`. The templates read the cluster name, region, VPC, IAM role, namespace, and ingress class from that file.

`values.yaml` is the UAT environment: cluster `eks-uat`, region `us-east-2`, VPC `vpc-08d130cfb5cb2cf93`, ingress class `uat-alb-one`, and role `AmazonEKSLoadBalancerControllerRole`.

For another environment, copy `values.yaml`, change those fields, and pass the copy with `-f`.

## Prod cluster

The prod cluster already runs `aws-load-balancer-controller` in `proxy-sync-ms`, and that controller watches the class `alb`. Do not install this chart there. It would replace that controller's permissions and webhook.

## Install on UAT

cert-manager must already be installed. It issues the webhook certificate.

From the repo root:

```bash
helm upgrade --install aws-load-balancer-controller simple \
  --namespace kube-system \
  -f simple/values.yaml
```

Helm installs `crds/` once, then the ServiceAccount, RBAC, Deployment, webhook, and IngressClass. The Deployment runs 2 replicas. One pod leads and reconciles Ingresses. The other is a standby.

Check the controller:

```bash
kubectl -n kube-system rollout status deploy/aws-load-balancer-controller
kubectl -n kube-system logs deploy/aws-load-balancer-controller
```

After the app Services exist, set `ingresses.enabled: true` in `values.yaml` and run the same `helm upgrade` command. Each Ingress uses `ingressClassName` from `values.yaml`. A different `alb.ingress.kubernetes.io/group.name` creates a different ALB. The same group name shares one ALB.
