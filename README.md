# Microservices on Kubernetes (Minikube)

Deployment of four containerized Node.js/Express microservices to a local Minikube cluster, including
service discovery via ClusterIP Services, validation with `curl`/`kubectl port-forward`, and an optional
NGINX Ingress (bonus).

## Table of Contents
1. [Architecture](#1-architecture)
2. [Repository Structure](#2-repository-structure)
3. [Prerequisites](#3-prerequisites)
4. [Minikube Setup](#4-minikube-setup)
5. [Build the Container Images](#5-build-the-container-images)
6. [Deploy to Kubernetes](#6-deploy-to-kubernetes)
7. [Testing and Validation](#7-testing-and-validation)
8. [Ingress Configuration](#8-ingress-configuration)
9. [Design Decisions](#9-design-decisions)
10. [Troubleshooting](#10-troubleshooting)
11. [Cleanup](#11-cleanup)
12. [Screenshot Index](#12-screenshot-index)

---

## 1. Architecture

| Service | Port | Endpoints | Kubernetes Service | Replicas |
|---------|------|-----------|--------------------|----------|
| User    | 3000 | `GET /health`, `GET /users` | `user-service` (ClusterIP) | 2 |
| Product | 3001 | `GET /health`, `GET /products` | `product-service` (ClusterIP) | 2 |
| Order   | 3002 | `GET /health`, `GET /orders`, `POST /orders` | `order-service` (ClusterIP) | 1 |
| Gateway | 3003 | `GET /health`, `GET /api/users`, `GET /api/products`, `GET/POST /api/orders` | `gateway-service` (ClusterIP) | 2 |

```
 client / curl
      |
      v
 [Ingress (bonus)] or [kubectl port-forward]
      |
      v
 gateway-service:3003 ----> user-service:3000      (/users)
                      ----> product-service:3001   (/products)
                      ----> order-service:3002     (/orders)
```

The gateway reaches the other services by **Kubernetes DNS name** (`http://user-service:3000`,
`http://product-service:3001`, `http://order-service:3002`). These hostnames and ports are hardcoded in the
gateway source, so **the Service names and ports must not be changed.**

## 2. Repository Structure

```
submission/
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── ingress/
│   └── ingress.yaml                 # bonus
├── microservices/                   # application source + Dockerfiles
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   └── gateway-service/
├── screenshots/
│   ├── minikube.png.png
│   ├── pods_svc.png
│   ├── testing_validation.png
│   ├── logs.png
│   ├── service_discovery_inside_the_cluster.png
│   ├── port-forward.png
│   ├── ingress1.png
│   ├── ingress2.png
│   ├── ingress-test.png
│   └── cleanup.png
└── README.md
```

The `Dockerfile` and `.dockerignore` in each `microservices/<name>/` folder were added because the provided
source contained none. `app.js` and `package.json` are unchanged.

## 3. Prerequisites

- Ubuntu (or any Linux/macOS host) with Docker running
- `kubectl`
- `minikube`
- Internet access (to pull `node:18-alpine`, the `npm` packages and `curlimages/curl`)

Verify:
```bash
docker --version
kubectl version --client
minikube version
```

## 4. Minikube Setup

```bash
minikube start --driver=docker --cpus=2 --memory=4096
kubectl get nodes
```

Expected: the node `minikube` reaches `Ready`. Right after start it can be `NotReady` for 30-90 seconds while
the network plugin (CNI) starts; watch with `kubectl get nodes -w`.

![Running pods and services](screenshots/minikube_setup.png)

**Screenshot: `screenshots/minikube_setup.png`** shows the output of `minikube start`.

> **Note:** this Minikube uses the **containerd** runtime. Because of that, images are built with
> `minikube image build` (next section) instead of pointing the host Docker at Minikube with
> `docker-env`, which is experimental on containerd.

## 5. Build the Container Images

The Deployments reference local images (`<service>:1.0`, `imagePullPolicy: Never`), so the images must exist
inside the Minikube node. Run from the repository root (the folder that contains `microservices/`):

```bash
for s in user-service product-service order-service gateway-service; do
  minikube image build -t $s:1.0 microservices/$s
done

minikube image ls | grep service
```

Expected: `docker.io/library/{user,product,order,gateway}-service:1.0` are listed.

Each image uses `node:18-alpine`, installs production dependencies with `npm install --omit=dev`, copies
`app.js`, and runs as the non-root `node` user.

## 6. Deploy to Kubernetes

```bash
kubectl apply -f deployments/
kubectl apply -f services/

kubectl rollout status deployment/user-service
kubectl rollout status deployment/product-service
kubectl rollout status deployment/order-service
kubectl rollout status deployment/gateway-service

kubectl get pods,svc
```

Expected result: 7 pods in `1/1 Running` (user 2, product 2, gateway 2, order 1) and four `ClusterIP`
services exposing ports 3000, 3001, 3002 and 3003.

📸 **Screenshot: `screenshots/pods_svc.png`** shows the output of `kubectl get pods,svc`.

![Running pods and services](screenshots/pods_svc.png)

### What each Deployment contains

| Requirement | Implementation |
|-------------|----------------|
| Image reference | `<service>:1.0` with `imagePullPolicy: Never` (image built inside Minikube) |
| Resources | requests: `100m` CPU / `64Mi`; limits: `250m` CPU / `128Mi` |
| Environment variables | `NODE_ENV`, `PORT`, `SERVICE_NAME`; gateway additionally has `USER_SERVICE_URL`, `PRODUCT_SERVICE_URL`, `ORDER_SERVICE_URL` |
| Liveness probe | `GET /health` on the service port, every 10 s, initial delay 10 s |
| Readiness probe | `GET /health` on the service port, every 5 s, initial delay 5 s |
| Labels / selectors | `app: <service-name>` and `tier: backend`; the Service selector matches `app: <service-name>` |
| Rollout strategy | `RollingUpdate` with `maxUnavailable: 0`, `maxSurge: 1` |

### What each Service contains

- `type: ClusterIP` for cluster-internal service discovery (DNS name = Service name)
- `port` = `targetPort` = the application port (3000 / 3001 / 3002 / 3003)
- Selector `app: <service-name>`, matching the Deployment's pod labels

The gateway Service is also `ClusterIP`; it is reached from outside the cluster through `kubectl port-forward`
or the Ingress.

## 7. Testing and Validation

### 7.1 Test through the gateway with `kubectl port-forward`

Terminal 1 (leave running):
```bash
kubectl port-forward svc/gateway-service 3003:3003
```

Terminal 2:
```bash
curl localhost:3003/health
curl localhost:3003/api/users
curl localhost:3003/api/products
curl -X POST localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"productId":2}'
curl localhost:3003/api/orders
```

Expected:

| Request | Expected response |
|---------|-------------------|
| `GET /health` | `{"status":"Gateway Service is healthy"}` |
| `GET /api/users` | John Doe, Jane Smith |
| `GET /api/products` | Laptop (999), Phone (699) |
| `POST /api/orders` | New order with `id: 1`, `userId: 1`, `productId: 2` and a timestamp |
| `GET /api/orders` | List containing the created order |

Every `/api/*` call is the gateway calling a backend service over the cluster network, so a successful
response proves inter-service communication. If a backend were unreachable the gateway would return HTTP 500
(`Error fetching ...`).

📸 **Screenshot: `screenshots/service-test.png`** shows the port-forward and the `curl` results above.

![Port-forward test results](screenshots/testing_validation.png)

Individual services can be tested the same way, for example:
```bash
kubectl port-forward svc/user-service 3000:3000
curl localhost:3000/users
```

### 7.2 Test service discovery from inside the cluster

Start a temporary pod and call the Services by name (this uses CoreDNS):
```bash
kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl -- sh
```
Inside the pod:
```sh
curl http://user-service:3000/users
curl http://product-service:3001/products
curl http://order-service:3002/orders
curl http://gateway-service:3003/api/users
exit
```
The last command goes client -> gateway -> user-service, confirming discovery by service name.

![Logs and service communication](screenshots/service_discovery_inside_the_cluster.png)

### 7.3 Logs

```bash
kubectl logs deploy/gateway-service
kubectl logs deploy/user-service
```

The services only log their start-up line (for example `Gateway service running on port 3003`), so the
screenshot combines these logs with the in-cluster `curl` calls from 7.2, which show the services answering
each other.

📸 **Screenshot: `screenshots/logs.png`** shows the in-cluster `curl` calls and the service logs.

![Logs and service communication](screenshots/logs.png)

## 8. Ingress Configuration

### 8.1 Enable the controller and apply the rules

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx        # wait for ingress-nginx-controller to be 1/1 Running

kubectl apply -f ingress/
kubectl get ingress
```

![Logs and service communication](screenshots/ingress1.png)

![Logs and service communication](screenshots/ingress2.png)

### 8.2 Routing rules

Host: `microservices.local`

| Path | Backend service | Notes |
|------|-----------------|-------|
| `/api/users`    | `user-service:3000`    | rewritten to `/users` |
| `/api/products` | `product-service:3001` | rewritten to `/products` |
| `/api/orders`   | `order-service:3002`   | rewritten to `/orders` |
| `/`             | `gateway-service:3003` | no rewrite |

The backend services expose `/users`, `/products` and `/orders` without an `/api` prefix, so the three API paths
use a regex path plus `nginx.ingress.kubernetes.io/rewrite-target`. The rewrite annotation applies to a whole
Ingress object, so `ingress.yaml` contains **two** Ingress resources: one with the rewrite for the three API
paths and one without it for `/` (the gateway already serves `/api/*` and `/health`).

### 8.3 Test

Port-forward the ingress controller and send the host header manually (no `sudo` or `/etc/hosts` change needed):

Terminal 1:
```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

![Logs and service communication](screenshots/port-forward.png)

Terminal 2:
```bash
curl -H "Host: microservices.local" http://localhost:8080/api/users
curl -H "Host: microservices.local" http://localhost:8080/api/products
curl -H "Host: microservices.local" http://localhost:8080/api/orders
curl -H "Host: microservices.local" http://localhost:8080/health
```

Alternative with a real host name: run `minikube tunnel` (needs `sudo`), add `127.0.0.1 microservices.local` to
`/etc/hosts`, then use `curl http://microservices.local/api/users` and so on.

Expected: the user list, the product list, the order list, and `{"status":"Gateway Service is healthy"}`.

📸 **Screenshot: `screenshots/ingress-test.png`** shows the four Ingress `curl` tests.

![Ingress test results](screenshots/ingress-test.png)

## 9. Design Decisions

- **One replica for order-service.** Orders are stored in process memory. With several replicas each pod would
  hold different data and `GET /orders` would return inconsistent results. Persisting orders in a database
  would allow scaling it out.
- **Two replicas for stateless services**, giving availability during rolling updates (`maxUnavailable: 0`).
- **Probes use `/health`**, which every service implements, so unhealthy pods are restarted (liveness) and
  kept out of Service endpoints until ready (readiness).
- **ClusterIP everywhere.** All traffic is cluster-internal; external access is deliberately explicit
  (port-forward or Ingress).
- **Gateway environment variables.** `USER_SERVICE_URL`, `PRODUCT_SERVICE_URL` and `ORDER_SERVICE_URL` document
  the upstreams. The provided gateway code currently hardcodes the same URLs. To make them configurable,
  change for example `'http://user-service:3000'` to
  `process.env.USER_SERVICE_URL || 'http://user-service:3000'`.
- **Local images.** `imagePullPolicy: Never` avoids needing a registry; for a real cluster, push to a registry
  and remove this setting.

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Pods in `ErrImageNeverPull` / `ImagePullBackOff` | Images are not present in Minikube | Run the build loop in section 5, check `minikube image ls \| grep service`, then `kubectl rollout restart deployment/<name>` |
| `docker images` does not show the service images | They were built into Minikube's containerd, not the host Docker | Use `minikube image ls` instead |
| Node `NotReady` right after start | CNI still starting | Wait 1-2 minutes: `kubectl get nodes -w` |
| `rollout status` waits for a long time | Pods not ready | `kubectl get pods`, `kubectl describe pod <pod>`, `kubectl logs <pod>` |
| Pod `Running` but `0/1` | Readiness probe failing | Check `/health` and the port in `kubectl describe pod` |
| `CrashLoopBackOff` | Application crash | `kubectl logs <pod> --previous` |
| Gateway returns `Error fetching users` | Backend Service missing, renamed or has no endpoints | `kubectl get svc,endpoints`; names must be `user-service`, `product-service`, `order-service`; empty endpoints mean selector/labels mismatch |
| `port-forward` fails with "address already in use" | Port is taken | Use another local port, e.g. `8080:3003` |
| `minikube start` hangs / SSH handshake errors after a restart | Stale Minikube container state | `minikube stop` then `minikube start`; if it persists, `minikube delete` and start again (this removes images and deployments, so rebuild and re-apply) |
| `minikube tunnel` asks for a password | It needs `sudo` to bind port 80 | Enter your Ubuntu login password, or use the ingress port-forward in section 8.3 |
| Ingress returns 404 | Wrong host header, controller not ready, or class mismatch | Send `Host: microservices.local`; check `kubectl get pods -n ingress-nginx` and `kubectl describe ingress` |
| `/api/users` through Ingress gives 404 from the service | Rewrite annotation missing | Re-apply `ingress/ingress.yaml` |
| Orders disappear | Order pod restarted (in-memory storage) | Expected behaviour of the provided code |

Useful commands: `kubectl get all`, `kubectl describe <resource>`, `kubectl get events --sort-by=.lastTimestamp`,
`minikube logs`.

## 11. Cleanup

```bash
kubectl delete -f ingress/
kubectl delete -f services/
kubectl delete -f deployments/
minikube stop            # keep the cluster for later
# minikube delete        # remove the cluster completely
```

![Logs and service communication](screenshots/cleanup.png)

## 12. Screenshot Index

| File | What it shows | Section |
|------|---------------|---------|
| `screenshots/minikube_setup.png`
| `screenshots/pods_svc.png`
| `screenshots/testing_validation.png`
| `screenshots/logs.png`
| `screenshots/ingress1.png`
| `screenshots/ingress2.png`
| `screenshots/ingress-test.png`
| `screenshots/ingress-test.png`
| `service_discovery_inside_the_cluster.png`
| `screenshots/cleanup.png`
