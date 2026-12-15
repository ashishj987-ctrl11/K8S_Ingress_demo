# Step-by-Step Kubernetes Ingress Setup & Lab Guide

This guide documents the complete end-to-end process used to set up a lightweight Kubernetes cluster (K3s) on an AWS EC2 Ubuntu instance, install the **NGINX Ingress Controller**, and test all Ingress routing patterns.

---

## Step 1: Prepare the Ubuntu Server (Swap, kubectl & K3s)
On a 1 GB RAM instance (`t2.micro` / `t3.micro`), adding 2 GB of swap prevents out-of-memory freezes while running Kubernetes components.

```bash
# 1. Create and enable a 2 GB swap file
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 2. Install kubectl and Helm
sudo snap install kubectl --classic
sudo snap install helm --classic

# 3. Install K3s with built-in Traefik disabled (so NGINX can own ports 80/443)
sudo mkdir -p /etc/rancher/k3s
echo "disable: traefik" | sudo tee /etc/rancher/k3s/config.yaml
curl -sfL https://k3s.io | sh -

# 4. Configure kubeconfig for the current user
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
kubectl get nodes
```

---

## Step 2: Install the NGINX Ingress Controller
Deploy the official NGINX Ingress Controller using Helm, setting the AppArmor annotation to `unconfined` so NGINX can reload configurations smoothly on Ubuntu.

```bash
helm repo add ingress-nginx https://github.io
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --version 4.12.1 \
  --set controller.podAnnotations."container\.apparmor\.security\.beta\.kubernetes\.io/controller"=unconfined

# Wait for the controller pod to become Ready (1/1)
kubectl rollout status deployment/ingress-nginx-controller -n ingress-nginx
```

---

## Step 3: Deploy Sample Backend Services
Create two lightweight NGINX deployments (`http-svc` and `http-svc-2`) and expose them internally on port 80 so Ingress has backend targets to route traffic to.

```bash
kubectl create deployment http-svc --image=nginx
kubectl expose deployment http-svc --port=80 --target-port=80

kubectl create deployment http-svc-2 --image=nginx
kubectl expose deployment http-svc-2 --port=80 --target-port=80

kubectl get pods,svc,endpoints
```

---

## Step 4: Test Traffic Routing (`no-auth/`)

### A. Single-Host Ingress (`ingress.yaml`)
Routes `foo.bar.com` to `http-svc`.
```bash
kubectl apply -f no-auth/ingress.yaml
kubectl get ing

# Test with Host header (returns 200 OK)
curl -H "Host: foo.bar.com" <NODE_IP>
```

### B. Wildcard Host Ingress (`wildcard-ingress.yml`)
Routes any single-level subdomain under `*.bar.com` to `http-svc`.
```bash
kubectl delete ing --all
kubectl apply -f no-auth/wildcard-ingress.yml

# Test with any subdomain (e.g., test.bar.com)
curl -H "Host: test.bar.com" <NODE_IP>
```

### C. Multi-Host & Path-Based Ingress
```bash
# Multi-Host (routes foo.bar.com and baz.bar.com in one manifest)
kubectl delete ing --all
kubectl apply -f no-auth/multi-host-ing.yml

# Path-Based (routes /v1 and /v2 under foo.bar.com)
kubectl delete ing --all
kubectl apply -f no-auth/path-based-ing.yml
```

---

## Step 5: Configure Basic Authentication (`basic-auth/`)
Protect an Ingress endpoint using an `htpasswd` credentials file stored in a Kubernetes `Secret`.

```bash
# 1. Install apache2-utils and generate credentials
sudo apt-get update && sudo apt-get install -y apache2-utils
htpasswd -bc basic-auth/auth admin password123

# 2. Create Kubernetes Secret and apply Ingress
kubectl create secret generic basic-auth --from-file=basic-auth/auth
kubectl delete ing --all
kubectl apply -f basic-auth/basic-auth-ing.yml

# 3. Verify authentication
curl -I -H "Host: foo.bar.com" <NODE_IP>                     # Returns 401 Unauthorized
curl -I -u admin:password123 -H "Host: foo.bar.com" <NODE_IP> # Returns 200 OK
```

---

## Step 6: Configure TLS / HTTPS Termination (`edge-termination/`)
Generate a self-signed X.509 certificate, store it in a `kubernetes.io/tls` Secret, and terminate HTTPS at the NGINX Ingress edge.

```bash
# 1. Generate self-signed certificate and private key
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout edge-termination/tls.key \
  -out edge-termination/tls.crt \
  -subj "/CN=foo.bar.com"

# 2. Create TLS Secret and apply Ingress
kubectl create secret tls example-tls \
  --key edge-termination/tls.key \
  --cert edge-termination/tls.crt
kubectl delete ing --all
kubectl apply -f edge-termination/tls-ingress.yml

# 3. Test HTTPS endpoint
curl -k -I --resolve "foo.bar.com:443:<NODE_IP>" "https://foo.bar.com"
```
