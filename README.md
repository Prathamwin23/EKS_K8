# Production EKS Cluster Setup - Complete DevOps Guide

![EKS Banner](https://img.shields.io/badge/AWS-EKS-orange?style=for-the-badge&logo=amazon-aws)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.33-blue?style=for-the-badge&logo=kubernetes)
![Terraform](https://img.shields.io/badge/Terraform-1.0+-purple?style=for-the-badge&logo=terraform)

## 📋 Table of Contents

- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Terraform Infrastructure](#terraform-infrastructure)
- [Kubernetes Manifests](#kubernetes-manifests)
- [Daily DevOps Commands](#daily-devops-commands)
- [Monitoring & Observability](#monitoring--observability)
- [Troubleshooting](#troubleshooting)

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                         Internet                            │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
            ┌────────────────┐
            │   Route 53     │
            │    (DNS)       │
            └────────┬───────┘
                     │
                     ▼
            ┌────────────────┐
            │   WAF + Shield │
            └────────┬───────┘
                     │
                     ▼
            ┌────────────────┐
            │   ALB/NLB      │
            │  (Ingress)     │
            └────────┬───────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
┌───────────────┐         ┌───────────────┐
│  EKS Cluster  │         │  EKS Cluster  │
│   (AZ-1)      │         │   (AZ-2)      │
│               │         │               │
│ ┌───────────┐ │         │ ┌───────────┐ │
│ │   Pods    │ │         │ │   Pods    │ │
│ │  + HPA    │ │         │ │  + HPA    │ │
│ │  + VPA    │ │         │ │  + VPA    │ │
│ └───────────┘ │         │ └───────────┘ │
│               │         │               │
│ ┌───────────┐ │         │ ┌───────────┐ │
│ │Prometheus │ │         │ │Prometheus │ │
│ │  + Grafana│ │         │ │  + Grafana│ │
│ └───────────┘ │         │ └───────────┘ │
└───────┬───────┘         └───────┬───────┘
        │                         │
        └────────────┬────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │    Amazon RDS          │
        │    ElastiCache         │
        │    DynamoDB            │
        └────────────────────────┘
```

## 📦 Prerequisites

### Required Tools

| Tool | Version | Installation |
|------|---------|-------------|
| **AWS CLI** | v2+ | `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" && unzip awscliv2.zip && sudo ./aws/install` |
| **eksctl** | v0.150+ | `curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \| tar xz -C /tmp && sudo mv /tmp/eksctl /usr/local/bin` |
| **kubectl** | v1.33+ | `curl -LO "https://dl.k8s.io/release/v1.33.0/bin/linux/amd64/kubectl" && chmod +x kubectl && sudo mv kubectl /usr/local/bin/` |
| **Terraform** | v1.0+ | `wget https://releases.hashicorp.com/terraform/1.7.0/terraform_1.7.0_linux_amd64.zip && unzip terraform_1.7.0_linux_amd64.zip && sudo mv terraform /usr/local/bin/` |
| **Helm** | v3.0+ | `curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \| bash` |
| **k9s** | Latest | `curl -sS https://webinstall.dev/k9s \| bash` |
| **kubectx** | Latest | `sudo apt install kubectx` |

### One-Click Installation Script

```bash
#!/bin/bash
# install-tools.sh

echo "🚀 Installing DevOps Tools..."

# AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip

# eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# kubectl
curl -LO "https://dl.k8s.io/release/v1.33.0/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Terraform
wget https://releases.hashicorp.com/terraform/1.7.0/terraform_1.7.0_linux_amd64.zip
unzip terraform_1.7.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/
rm terraform_1.7.0_linux_amd64.zip

# Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# k9s
curl -sS https://webinstall.dev/k9s | bash

echo "✅ All tools installed successfully!"
echo "Verifying installations..."
aws --version
eksctl version
kubectl version --client
terraform --version
helm version
k9s version
```

## 🚀 Quick Start

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/eks-production-setup.git
cd eks-production-setup
```

### Step 2: Configure AWS

```bash
aws configure
# AWS Access Key ID: YOUR_ACCESS_KEY
# AWS Secret Access Key: YOUR_SECRET_KEY
# Default region: us-west-2
# Default output format: json
```

### Step 3: Deploy Infrastructure

```bash
cd terraform
terraform init
terraform plan
terraform apply -auto-approve
```

### Step 4: Configure kubectl

```bash
aws eks update-kubeconfig --name production-eks --region us-west-2
kubectl get nodes
```

### Step 5: Deploy Applications

```bash
cd ../k8s-manifests
kubectl apply -f namespace/
kubectl apply -f configmaps/
kubectl apply -f secrets/
kubectl apply -f deployments/
kubectl apply -f services/
kubectl apply -f hpa/
kubectl apply -f vpa/
kubectl apply -f ingress/
```

## 📁 Project Structure

```
eks-production-setup/
├── terraform/
│   ├── main.tf                    # Core infrastructure
│   ├── variables.tf               # Input variables
│   ├── outputs.tf                 # Output values
│   ├── versions.tf                # Provider versions
│   ├── vpc.tf                     # VPC configuration
│   ├── eks.tf                     # EKS cluster
│   ├── node-groups.tf             # Managed node groups
│   ├── addons.tf                  # EKS add-ons
│   ├── security.tf                # Security groups
│   ├── iam.tf                     # IAM roles
│   ├── monitoring.tf              # CloudWatch
│   └── terraform.tfvars.example   # Example variables
│
├── k8s-manifests/
│   ├── namespace/
│   │   └── namespaces.yaml
│   ├── configmaps/
│   │   ├── app-config.yaml
│   │   └── nginx-config.yaml
│   ├── secrets/
│   │   ├── db-secret.yaml
│   │   └── tls-secret.yaml
│   ├── deployments/
│   │   ├── frontend-deployment.yaml
│   │   ├── backend-deployment.yaml
│   │   └── worker-deployment.yaml
│   ├── services/
│   │   ├── frontend-service.yaml
│   │   └── backend-service.yaml
│   ├── hpa/
│   │   ├── frontend-hpa.yaml
│   │   └── backend-hpa.yaml
│   ├── vpa/
│   │   ├── frontend-vpa.yaml
│   │   └── backend-vpa.yaml
│   ├── ingress/
│   │   ├── nginx-ingress-controller.yaml
│   │   ├── app-ingress.yaml
│   │   └── cert-manager.yaml
│   ├── rbac/
│   │   ├── roles.yaml
│   │   └── rolebindings.yaml
│   ├── monitoring/
│   │   ├── prometheus-stack.yaml
│   │   └── grafana-dashboard.yaml
│   └── network-policies/
│       └── default-deny.yaml
│
├── scripts/
│   ├── install-tools.sh           # Install prerequisites
│   ├── create-cluster-eksctl.sh   # CLI cluster creation
│   ├── deploy-app.sh              # Deploy applications
│   ├── setup-monitoring.sh        # Setup monitoring
│   └── daily-checks.sh            # Daily health checks
│
├── helm-charts/
│   ├── app/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   └── monitoring/
│       ├── Chart.yaml
│       └── values.yaml
│
├── docs/
│   ├── architecture.md
│   ├── deployment-guide.md
│   ├── troubleshooting.md
│   └── daily-commands.md
│
└── README.md
```

## 🔧 Daily DevOps Commands

### Cluster Management

```bash
# Get cluster info
kubectl cluster-info

# Get nodes
kubectl get nodes -o wide

# Describe node
kubectl describe node <node-name>

# Cordon node (prevent scheduling)
kubectl cordon <node-name>

# Drain node (for maintenance)
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# Uncordon node
kubectl uncordon <node-name>

# Get cluster events
kubectl get events --all-namespaces --sort-by='.lastTimestamp'

# Check API server health
kubectl get --raw='/readyz?verbose'
```

### Pod Management

```bash
# Get pods in all namespaces
kubectl get pods -A

# Get pods with labels
kubectl get pods -l app=frontend -n production

# Describe pod
kubectl describe pod <pod-name> -n production

# Get pod logs
kubectl logs <pod-name> -n production

# Follow logs
kubectl logs -f <pod-name> -n production

# Previous logs (crashed container)
kubectl logs <pod-name> -n production --previous

# Exec into pod
kubectl exec -it <pod-name> -n production -- /bin/bash

# Port forward
kubectl port-forward <pod-name> 8080:80 -n production

# Copy files to/from pod
kubectl cp <pod-name>:/path/to/file ./local-file -n production
kubectl cp ./local-file <pod-name>:/path/to/file -n production

# Delete pod
kubectl delete pod <pod-name> -n production

# Force delete
kubectl delete pod <pod-name> -n production --grace-period=0 --force
```

### Deployment Management

```bash
# Get deployments
kubectl get deployments -n production

# Describe deployment
kubectl describe deployment <deployment-name> -n production

# Scale deployment
kubectl scale deployment <deployment-name> --replicas=5 -n production

# Update image
kubectl set image deployment/<deployment-name> container-name=image:tag -n production

# Rollout status
kubectl rollout status deployment/<deployment-name> -n production

# Rollout history
kubectl rollout history deployment/<deployment-name> -n production

# Rollback to previous version
kubectl rollout undo deployment/<deployment-name> -n production

# Rollback to specific revision
kubectl rollout undo deployment/<deployment-name> --to-revision=2 -n production

# Pause rollout
kubectl rollout pause deployment/<deployment-name> -n production

# Resume rollout
kubectl rollout resume deployment/<deployment-name> -n production

# Restart deployment
kubectl rollout restart deployment/<deployment-name> -n production
```

### Service & Ingress

```bash
# Get services
kubectl get svc -A

# Describe service
kubectl describe svc <service-name> -n production

# Get endpoints
kubectl get endpoints <service-name> -n production

# Get ingress
kubectl get ingress -n production

# Describe ingress
kubectl describe ingress <ingress-name> -n production

# Get ingress controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

### ConfigMaps & Secrets

```bash
# Get configmaps
kubectl get configmaps -n production

# Describe configmap
kubectl describe configmap <configmap-name> -n production

# Edit configmap
kubectl edit configmap <configmap-name> -n production

# Get secrets
kubectl get secrets -n production

# Describe secret (data hidden)
kubectl describe secret <secret-name> -n production

# View secret data
kubectl get secret <secret-name> -n production -o jsonpath='{.data}' | base64 -d

# Create secret from literal
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secret123 \
  -n production

# Create secret from file
kubectl create secret generic tls-secret \
  --from-file=tls.crt=./tls.crt \
  --from-file=tls.key=./tls.key \
  -n production
```

### Resource Monitoring

```bash
# Top nodes
kubectl top nodes

# Top pods
kubectl top pods -n production

# Top pods with sorting
kubectl top pods -n production --sort-by=cpu
kubectl top pods -n production --sort-by=memory

# Get resource usage for all containers
kubectl top pods -n production --containers

# HPA status
kubectl get hpa -n production

# Describe HPA
kubectl describe hpa <hpa-name> -n production

# VPA status
kubectl get vpa -n production

# Describe VPA
kubectl describe vpa <vpa-name> -n production
```

### Debugging & Troubleshooting

```bash
# Debug pod (ephemeral container)
kubectl debug <pod-name> -n production --image=busybox

# Run temporary pod
kubectl run debug --rm -it --image=busybox -- /bin/sh

# Test DNS
kubectl run dns-test --rm -it --image=busybox -- nslookup kubernetes.default

# Test connectivity
kubectl run net-test --rm -it --image=nicolaka/netshoot -- bash

# Get pod in JSON
kubectl get pod <pod-name> -n production -o json

# Get pod events
kubectl get events --field-selector involvedObject.name=<pod-name> -n production

# Check pod resource limits
kubectl get pods -n production -o custom-columns=NAME:.metadata.name,CPU-REQUEST:.spec.containers[*].resources.requests.cpu,MEMORY-REQUEST:.spec.containers[*].resources.requests.memory

# Find crashlooping pods
kubectl get pods -A --field-selector status.phase=Failed

# Find not ready pods
kubectl get pods -A --field-selector status.phase!=Running,status.phase!=Succeeded
```

### Context & Namespace Management

```bash
# Get contexts
kubectl config get-contexts

# Switch context
kubectl config use-context <context-name>

# Set default namespace
kubectl config set-context --current --namespace=production

# Get current context
kubectl config current-context

# View kubeconfig
kubectl config view
```

### RBAC Management

```bash
# Get roles
kubectl get roles -n production

# Get cluster roles
kubectl get clusterroles

# Describe role
kubectl describe role <role-name> -n production

# Get role bindings
kubectl get rolebindings -n production

# Check permissions
kubectl auth can-i create pods -n production
kubectl auth can-i delete deployments -n production --as=user@example.com

# Create role
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n production

# Create role binding
kubectl create rolebinding pod-reader-binding --role=pod-reader --user=jane -n production
```

### Label & Annotation Management

```bash
# Add label
kubectl label pods <pod-name> environment=production -n production

# Remove label
kubectl label pods <pod-name> environment- -n production

# Update label
kubectl label pods <pod-name> environment=staging --overwrite -n production

# Add annotation
kubectl annotate pods <pod-name> description="Frontend pod" -n production

# Get pods with labels
kubectl get pods -l environment=production -n production
```

### Advanced Queries

```bash
# Get all resources in namespace
kubectl get all -n production

# Get resources across all namespaces
kubectl get pods,svc,ingress -A

# Custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName

# JSONPath queries
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods -o jsonpath='{.items[*].spec.containers[*].image}'

# Get pod IPs
kubectl get pods -o wide -n production

# Get node capacity
kubectl get nodes -o jsonpath='{.items[*].status.capacity}'
```

## 📊 Monitoring Commands

```bash
# Prometheus queries (if using kube-prometheus-stack)
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090

# Grafana access
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80

# Get Grafana admin password
kubectl get secret -n monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 -d

# Check metrics server
kubectl top nodes
kubectl top pods -A

# Get cluster metrics
kubectl get --raw /metrics

# Check controller manager metrics
kubectl get --raw /metrics | grep controller_manager
```

## 🔄 CI/CD Integration Commands

```bash
# Apply manifest from URL
kubectl apply -f https://raw.githubusercontent.com/user/repo/main/deployment.yaml

# Diff before apply
kubectl diff -f deployment.yaml

# Dry run
kubectl apply -f deployment.yaml --dry-run=client

# Server-side dry run
kubectl apply -f deployment.yaml --dry-run=server

# Validate manifests
kubectl apply -f deployment.yaml --validate=true --dry-run=client

# Wait for rollout
kubectl wait --for=condition=available --timeout=600s deployment/<deployment-name> -n production
```

## 🛡️ Security Commands

```bash
# Scan for security issues
kubectl get pods -A -o json | jq '.items[] | select(.spec.securityContext.runAsUser == 0)'

# Check pod security policies
kubectl get psp

# Check network policies
kubectl get networkpolicies -A

# Describe network policy
kubectl describe networkpolicy <policy-name> -n production

# Check service accounts
kubectl get serviceaccounts -n production

# Get service account token
kubectl create token <service-account-name> -n production
```

## 💾 Backup & Restore

```bash
# Backup all resources in namespace
kubectl get all -n production -o yaml > backup-production.yaml

# Backup specific resources
kubectl get deployment,service,configmap,secret -n production -o yaml > backup-production.yaml

# Restore from backup
kubectl apply -f backup-production.yaml

# Backup with Velero (if installed)
velero backup create production-backup --include-namespaces production

# Restore with Velero
velero restore create --from-backup production-backup
```

## 🧹 Cleanup Commands

```bash
# Delete completed jobs
kubectl delete jobs --field-selector status.successful=1 -n production

# Delete evicted pods
kubectl get pods -A --field-selector status.phase=Failed -o json | kubectl delete -f -

# Delete pods in ImagePullBackOff
kubectl delete pods --field-selector status.phase=Pending -n production

# Force delete namespace
kubectl delete namespace <namespace> --force --grace-period=0

# Cleanup old replica sets
kubectl delete replicasets $(kubectl get rs -n production -o jsonpath='{.items[?(@.spec.replicas==0)].metadata.name}') -n production
```

## 📈 Performance Testing

```bash
# Load test with hey
hey -z 30s -c 50 http://your-service.production.svc.cluster.local

# Stress test pod
kubectl exec -it <pod-name> -n production -- stress --cpu 2 --timeout 60s

# Network performance test
kubectl run iperf3-server --image=networkstatic/iperf3 -- -s
kubectl run iperf3-client --rm -it --image=networkstatic/iperf3 -- -c iperf3-server
```

This is part 1 of the guide. The complete implementation with Terraform files and Kubernetes manifests will follow in the next artifacts.
