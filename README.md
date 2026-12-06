# aws-eks-kubernetes-project

Kubernetes manifests and notes for deploying a containerized portfolio app on AWS EKS behind an AWS Application Load Balancer (ALB) Ingress.

## Overview

- **Status:** manifests + documented provisioning steps (cluster provisioning is manual via `eksctl`/`aws`/`helm`; no CI/CD in this repo).
- **App image:** `irfanjat/portfolio:latest` (port 80).
- **Deployable manifests:** `app.yaml` (Deployment + Service + Ingress) and `ingressclass.yaml` (ALB IngressClass). `broken-app.yaml` is an intentionally minimal sample for troubleshooting/scheduling demos, not the main app.

## Architecture

```mermaid
flowchart LR
  Internet((Internet)) --> ALB[AWS ALB\nprovisioned by AWS Load Balancer Controller]
  subgraph EKS[EKS cluster]
    Ingress[Ingress: portfolio\nalb, internet-facing, target-type: ip] --> Svc[Service: portfolio\nClusterIP :80]
    Svc --> P1[Pod: portfolio]
    Svc --> P2[Pod: portfolio]
    P1 --> C1[Container\nirfanjat/portfolio:latest :80]
    P2 --> C2[Container\nirfanjat/portfolio:latest :80]
  end
  ALB --> Ingress
```

## Repository contents

```text
.
├── app.yaml            # Deployment (2 replicas) + Service + Ingress (main app)
├── ingressclass.yaml   # ALB IngressClass
├── broken-app.yaml     # Optional broken/scheduling sample (not used by main deploy)
└── images/             # Reference screenshots
```

## Prerequisites

- AWS account and IAM permissions for EKS/EC2/ELB/IAM
- `aws`, `eksctl`, `kubectl`, and `helm` installed
- An EKS cluster with worker nodes and the AWS Load Balancer Controller installed

## Cluster / controller setup (example)

Create a cluster (example values; adjust for your account/region):

```bash
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2

aws eks update-kubeconfig --name my-cluster --region us-east-1
```

Install AWS Load Balancer Controller (requires OIDC provider + IAM policy/role). See AWS docs for the current IAM policy:

```bash
eksctl utils associate-iam-oidc-provider --cluster my-cluster --approve

eksctl create iamserviceaccount \
  --cluster my-cluster \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --attach-policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve

helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

## Deploy the app

```bash
kubectl apply -f ingressclass.yaml
kubectl apply -f app.yaml

kubectl get pods -l app=portfolio
kubectl get svc portfolio
kubectl get ingress portfolio
```

Get the ALB address once provisioned:

```bash
kubectl get ingress portfolio -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

## Verification

- Static (no cluster): `python3 -c "import yaml,glob; [list(yaml.safe_load_all(open(f))) for f in ['app.yaml','ingressclass.yaml','broken-app.yaml']]; print('ok')"`
- On cluster: `kubectl rollout status deployment/portfolio` and `curl http://<alb-hostname>/`.
- Optional sample only: `kubectl apply -f broken-app.yaml` (busybox sleep container; not the portfolio app).

## Notes / limitations

- **Costs:** EKS, nodes, and ALB incur AWS charges; delete the cluster/resources when done.
- **Ingress/ALB prerequisites:** subnets must be tagged correctly for ALB discovery and the controller must be running; otherwise the Ingress address will stay empty.
- **Security:** the example Ingress is HTTP-only (no TLS/ACM). Add TLS and restrict access for production use.
- **Images:** manifests reference a public Docker Hub image; no registry credentials are included.
- `broken-app.yaml` is kept intentionally as a separate troubleshooting sample.
