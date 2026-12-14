# Apply the simple install

One AWS Load Balancer Controller per cluster. Many apps share it. Each app gets its own ALB from its own Ingress and a distinct `alb.ingress.kubernetes.io/group.name`.

## Prod cluster

The prod cluster already runs `aws-load-balancer-controller` in `proxy-sync-ms`, and that controller watches the class `alb`. Do not apply these files there. `controller.yaml` would replace that controller's permissions and webhook, and Ingresses with class `uat-alb-one` are not reconciled by the prod controller.

## New cluster

cert-manager must already be installed. It issues the webhook certificate.

In `simple/controller.yaml` replace `CLUSTER_NAME` in the container args. The ServiceAccount already uses `arn:aws:iam::231322554539:role/AmazonEKSLoadBalancerControllerRole`.

The controller must use an IAM role that can manage Elastic Load Balancing, EC2, and ACM in this cluster. Region and VPC are discovered from the node. Uncomment `--aws-region` and `--aws-vpc-id` in the same args list only if discovery fails.

From the repo root:

```bash
kubectl apply -f simple/crds.yaml
kubectl apply -f simple/controller.yaml
kubectl apply -f simple/ingressclass.yaml
```

`crds.yaml` is installed once per cluster. The Deployment runs 2 replicas in `kube-system`. One pod leads and reconciles Ingresses. The other is a standby.

Check the controller:

```bash
kubectl -n kube-system rollout status deploy/aws-load-balancer-controller
kubectl -n kube-system logs deploy/aws-load-balancer-controller
```

After the app Services exist, edit the namespace, host, Service name, and `group.name` in `examples/multiple-albs.yaml`, then apply it:

```bash
kubectl apply -f simple/examples/multiple-albs.yaml
```

Use a different `alb.ingress.kubernetes.io/group.name` for each ALB. Ingresses that share a group name share one ALB. Every Ingress uses `ingressClassName: uat-alb-one`.
