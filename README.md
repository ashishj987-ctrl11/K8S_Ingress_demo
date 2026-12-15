# Kubernetes NGINX Ingress Practicals

A complete hands-on collection of Kubernetes Ingress manifests demonstrating traffic routing, authentication, and TLS termination using the **NGINX Ingress Controller**.

---

## 1. What is Kubernetes Ingress?
**Kubernetes Ingress** is an API object that manages external HTTP and HTTPS access to internal services running inside a Kubernetes cluster.

By itself, an Ingress resource is only a set of routing rules (YAML). To enforce those rules, the cluster runs an **Ingress Controller** (such as NGINX, Traefik, or AWS ALB) that acts as a reverse proxy and single entry point at the edge of the cluster.

---

## 2. Architecture & Routing Diagrams

### Overall Ingress Traffic Flow
```text
                         [ External User / Browser ]
                                      │
                          HTTPS (Port 443 / Port 80)
                                      ▼
                     ┌─────────────────────────────────┐
                     │   Cloud Load Balancer (Single)  │
                     └────────────────┬────────────────┘
                                      │
                                      ▼
                     ┌─────────────────────────────────┐
                     │    NGINX Ingress Controller     │  ◄── Reads Ingress YAML Rules
                     │   (TLS Termination + Routing)   │      & K8s Secrets (SSL/Auth)
                     └───┬────────────┬────────────┬───┘
                         │            │            │
            ┌────────────┘            │            └────────────┐
            ▼                         ▼                         ▼
   ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
   │  Service: Auth  │       │  Service: Shop  │       │  Service: Pay   │
   └────────┬────────┘       └────────┬────────┘       └────────┬────────┘
            ▼                         ▼                         ▼
      [ Auth Pods ]             [ Shop Pods ]             [ Pay Pods ]
```

### Ingress Routing Patterns
```text
1. SINGLE-HOST ROUTING
   https://bar.com  ──────────────────────────────►  http-svc

2. WILDCARD HOST ROUTING
   *.bar.com (https://bar.com, https://bar.com)  ────►  http-svc

3. MULTI-HOST ROUTING
   https://bar.com  ──────────────────────────────►  http-svc-1
   https://bar.com  ──────────────────────────────►  http-svc-2

4. PATH-BASED ROUTING
   https://bar.com  ───────────────────────────►  http-svc-1
   https://bar.com  ───────────────────────────►  http-svc-2
```

---

## 3. Types of Ingress & When to Use Each

| Ingress Pattern | Folder / File | How It Routes Traffic | When to Use It |
| :--- | :--- | :--- | :--- |
| **Single-Host** | `no-auth/ingress.yaml` | Routes one exact domain to one backend service. | Standalone apps, dashboards, or single-service websites. |
| **Wildcard Host (`*`)** | `no-auth/wildcard-ingress.yml` | Matches any single-level subdomain (`*.bar.com`). | Multi-tenant SaaS apps with dynamic customer subdomains. |
| **Multi-Host** | `no-auth/multi-host-ing.yml` | Maps multiple distinct domains in one file to different services. | Hosting separate apps/APIs behind one Load Balancer IP. |
| **Path-Based** | `no-auth/path-based-ing.yml` | Splits traffic from one domain based on URL paths (`/v1`, `/v2`). | Microservices sharing one public domain (`https://shop.com`). |
| **Basic Auth** | `basic-auth/basic-auth-ing.yml` | Requires username/password via Annotations + `Secret`. | Protecting internal tools, staging sites, or admin UIs. |
| **TLS Edge Termination** | `edge-termination/tls-ingress.yml` | Decrypts HTTPS traffic at the Ingress edge using a TLS `Secret`. | Production websites and APIs requiring encrypted HTTPS. |

---

## 4. Why Ingress Is Used in Real-World Production
* **Massive Cloud Cost Savings:** Exposing 30 microservices via `type: LoadBalancer` provisions 30 separate cloud load balancers and public IPs. Ingress consolidates all 30 behind **one single Load Balancer**.
* **Centralized SSL/TLS Security:** SSL certificates are managed once at the Ingress layer instead of configuring HTTPS inside every individual microservice container.
* **Zero-Downtime Microservice Evolution:** Teams can split monoliths, version APIs (`/v1` -> `/v2`), or run canary rollouts without changing public URLs.
* **Edge Perimeter Protection:** Enforces authentication, rate limiting, IP allowlisting, and WAF policies before traffic ever reaches internal pods.

---

## 5. Step-by-Step Lab Walkthrough
For complete installation commands, cluster setup, and `curl` verification steps, see **[SETUP_GUIDE.md](./SETUP_GUIDE.md)**.
