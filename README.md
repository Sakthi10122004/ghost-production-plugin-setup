# Ghost CMS — Production Kubernetes Setup

A production-ready Kubernetes deployment for [Ghost CMS](https://ghost.org/) backed by MySQL 8.0, with SMTP mail support and structured log rotation.

---

## Repository Structure

```
ghost-k8s/
├── ghost.yaml   # Ghost CMS Deployment + ClusterIP Service
├── mysql.yaml   # MySQL 8.0 Deployment + ClusterIP Service
└── README.md
```

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────┐
│                   Namespace: ghost                   │
│                                                      │
│  ┌──────────────────┐       ┌──────────────────┐     │
│  │  Ghost Deployment │       │ MySQL Deployment │     │
│  │  (1 replica)      │       │ (1 replica)      │     │
│  │                   │       │                  │     │
│  │  Image:           │       │  Image:          │     │
│  │  sakthidocker2004/│  TCP  │  mysql:8.0       │     │
│  │  ghost-mailconfig │──────▶│                  │     │
│  │  :latest          │ :3306 │  DB: ghost       │     │
│  │                   │       │                  │     │
│  │  Port: 2368       │       │  Port: 3306      │     │
│  └────────┬──────────┘       └──────────────────┘     │
│           │                                           │
│  ┌────────▼──────────┐       ┌──────────────────┐     │
│  │  ghost-service    │       │  mysql (Service)  │     │
│  │  ClusterIP        │       │  ClusterIP        │     │
│  │  80 → 2368        │       │  3306 → 3306      │     │
│  └───────────────────┘       └──────────────────┘     │
└──────────────────────────────────────────────────────┘
```

---

## Components

### MySQL (`mysql.yaml`)

| Resource   | Kind       | Details                        |
|------------|------------|--------------------------------|
| Deployment | `mysql`    | 1 replica, `mysql:8.0` image   |
| Service    | `mysql`    | ClusterIP, port `3306 → 3306`  |

**Environment Variables:**

| Variable              | Value      |
|-----------------------|------------|
| `MYSQL_ROOT_PASSWORD` | `root123`  |
| `MYSQL_DATABASE`      | `ghost`    |
| `MYSQL_USER`          | `ghost`    |
| `MYSQL_PASSWORD`      | `ghost123` |

### Ghost CMS (`ghost.yaml`)

| Resource   | Kind             | Details                                         |
|------------|------------------|-------------------------------------------------|
| Deployment | `ghost`          | 1 replica, custom image, `Recreate` strategy    |
| Service    | `ghost-service`  | ClusterIP, port `80 → 2368`                     |

**Custom Image:** `sakthidocker2004/ghost-mailconfig:latest`  
**Volume:** `ghost-content` — an `emptyDir` volume mounted at `/var/lib/ghost/content`

**Key Environment Variables:**

| Variable                            | Value                  | Purpose                          |
|-------------------------------------|------------------------|----------------------------------|
| `url`                               | `http://localhost:2368`| Ghost site URL                   |
| `NODE_ENV`                          | `production`           | Production mode                  |
| `mail__transport`                   | `SMTP`                 | Enables SMTP mail delivery       |
| `scheduling__active`               | `scheduling-default`   | Default Ghost scheduler          |
| `database__client`                  | `mysql`                | Use MySQL as the database        |
| `database__connection__host`        | `mysql`                | Points to the MySQL K8s Service  |
| `database__connection__user`        | `root`                 | MySQL connection user            |
| `database__connection__password`    | `root123`              | MySQL connection password        |
| `database__connection__database`    | `ghost123`             | Database name for Ghost data     |

**Log Rotation Configuration:**

| Variable                             | Value     | Purpose                                |
|--------------------------------------|-----------|----------------------------------------|
| `logging__transports`                | `["file"]`| Saves logs to disk (not just stdout)   |
| `logging__rotation__enabled`         | `true`    | Enables log rotation                   |
| `logging__rotation__useLibrary`      | `true`    | Uses built-in rotation library         |
| `logging__rotation__threshold`       | `1m`      | Rotate when log reaches 1 MB           |
| `logging__rotation__gzip`            | `true`    | Compress rotated log files             |
| `logging__rotation__rotateExisting`  | `true`    | Rotate pre-existing logs on startup    |
| `logging__rotation__maxFiles`        | `10`      | Keep a maximum of 10 rotated log files |

---

## Deployment

### Prerequisites

- A running Kubernetes cluster (Minikube, Kind, EKS, GKE, etc.)
- `kubectl` configured and authenticated

### Steps

**1. Create the namespace:**

```bash
kubectl create namespace ghost
```

**2. Deploy MySQL:**

```bash
kubectl apply -f mysql.yaml
```

**3. Deploy Ghost:**

```bash
kubectl apply -f ghost.yaml
```

**4. Verify pods are running:**

```bash
kubectl get pods -n ghost
```

**5. Access the Ghost service locally:**

```bash
kubectl port-forward svc/ghost-service -n ghost 2368:80
```

Then open [http://localhost:2368](http://localhost:2368) in your browser.  
Admin panel is available at [http://localhost:2368/ghost](http://localhost:2368/ghost).

---

## Important Notes

> **Database name mismatch:** The MySQL deployment creates a database named `ghost` (`MYSQL_DATABASE=ghost`), but the Ghost deployment connects to `ghost123` (`database__connection__database=ghost123`). This will cause a connection error at runtime. Align them to the same value.

> **Hardcoded credentials:** Database passwords are set as plain-text environment variables. For production use, migrate these to [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/).

> **Ephemeral storage:** The `ghost-content` volume uses `emptyDir`, meaning all uploaded content (images, themes, etc.) is lost when the pod restarts. For production, use a `PersistentVolumeClaim`.

> **MySQL storage:** The MySQL deployment has no persistent volume — data is lost on pod restart. Add a `PersistentVolumeClaim` for production.

> **Ghost URL:** `url` is set to `http://localhost:2368`. Update this to your actual domain when deploying behind an Ingress or LoadBalancer.

---

## Production Hardening Checklist

- [ ] Fix the database name mismatch (`ghost` vs `ghost123`)
- [ ] Move credentials to Kubernetes Secrets
- [ ] Add PersistentVolumeClaims for both MySQL data and Ghost content
- [ ] Configure an Ingress resource with TLS for external access
- [ ] Update the Ghost `url` env var to the real domain
- [ ] Add resource requests/limits to both deployments
- [ ] Add liveness and readiness probes
- [ ] Configure SMTP credentials via Secrets (for the mail plugin)

---

## License

This project is open source. See individual component licenses:  
- [Ghost CMS](https://ghost.org/) — MIT License  
- [MySQL](https://www.mysql.com/) — GPL v2
