# ☸️ Kubernetes Microservice Phonebook

> **A 3-tier microservice phonebook (web-server + result-server + MySQL) deployed on Kubernetes. Deployments with Horizontal Pod Autoscalers, Services, an Ingress, persistent storage for MySQL, and ConfigMap/Secret separation — provided both as raw manifests and as a packaged Helm chart.**

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)](https://helm.sh/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

---

## 📖 Engineering Notes — MALI GIBB Informatik HF

This project moves from running containers by hand to **orchestrating them with
Kubernetes**. The phonebook is split into microservices — a write-side
**web-server**, a read-side **result-server**, and a shared **MySQL** database —
each as its own Deployment, each independently scalable.

The engineering value is in the **Kubernetes object design**: Deployments
managed by Horizontal Pod Autoscalers, exposed through Services, routed by an
Ingress, with configuration cleanly split between ConfigMaps (non-secret) and
Secrets (credentials), and MySQL backed by a PersistentVolume so data survives
pod restarts. The same system is provided twice: as **raw manifests** (to show
the primitives) and as a **Helm chart** (to show packaging and templating).

### 🧩 Understanding the Architecture (the mental model)

Think of Kubernetes as a **fully automated container shipping port**.

- A **Pod** is a *single shipping container* — the smallest unit the port
  handles. Your app runs inside it.
- A **Deployment** is the *port's standing order*: "always keep N identical
  containers of this type on the dock." If one falls into the sea (crashes),
  the port immediately brings in a replacement — you never manage individual
  containers.
- The **Horizontal Pod Autoscaler (HPA)** is the *harbour master watching
  traffic*: when ships pile up (CPU rises), it orders more containers onto the
  dock; when it's quiet, it sends some away. Scaling is automatic.
- A **Service** is the *dock's fixed address*. Containers come and go with
  different positions, but the Service is a stable doorway — anything inside the
  port reaches "mysql-service" and the port routes it to a live container.
- The **Ingress** is the *port's main gate and traffic director* — the single
  public entrance that routes outside visitors to the right internal dock
  (web-server vs result-server) based on the path.
- A **ConfigMap** is the *public notice board* — non-secret settings (database
  name, host) posted openly for any container to read.
- A **Secret** is the *harbour master's locked key cabinet* — credentials kept
  separate from the notice board, handed to containers only as needed.
- A **PersistentVolume + PVC** is the *port's permanent warehouse* — even when
  the MySQL container is replaced, its data stays in the warehouse, not inside
  the disposable container.

The payoff: you declare the desired state ("3 web containers, autoscaling,
backed by a database with persistent storage") and the port continuously works
to make reality match — restarting, rescheduling, and rescaling on its own.

### 🎯 Project Goals

- Split the phonebook into **microservices** (web-server, result-server, MySQL)
- Deploy each as a **Deployment** with a **Horizontal Pod Autoscaler**
- Expose services internally and route external traffic with an **Ingress**
- Persist MySQL data with a **PersistentVolume / PersistentVolumeClaim**
- Separate **ConfigMap** (open config) from **Secret** (credentials)
- Package everything as a reusable **Helm chart** with templated values

### 🛠️ What I Built

| Kubernetes object | Count | Purpose |
|-------------------|-------|---------|
| **Deployment** | 3 | web-server, result-server, MySQL |
| **HorizontalPodAutoscaler** | 2 | Auto-scale web + result servers |
| **Service** | 3 | Stable internal addresses |
| **Ingress** | 1 | External routing |
| **ConfigMap** | 1 | Non-secret config (db name, host) |
| **Secret** | 2 | DB credentials (templated, not committed) |
| **PV + PVC** | 1 each | Persistent MySQL storage |
| **Helm chart** | 1 | Packaged, templated deployment |

### 🧠 Key Technical Learnings

- **Deployments vs Pods** — you never create Pods directly; a Deployment
  declares the desired replica count and self-heals
- **HPA** — scales replicas based on CPU; needs resource `requests` defined to
  have a baseline to measure against
- **Services give stable DNS** — pods are ephemeral with changing IPs; a Service
  name (`mysql-service`) is the stable address other pods use
- **ConfigMap vs Secret** — same mechanism (injected as env vars), but Secrets
  are meant for sensitive data and should never be committed with real values
- **PV/PVC** — a PVC *requests* storage; a PV *provides* it; MySQL mounts the
  PVC so data outlives the pod
- **Helm templating** — `{{ .Values.mysql.password | b64enc }}` pulls secrets
  from values at install time, so the chart itself carries no real credentials

### 🧩 Problems I Solved

| Problem | Root Cause | Solution |
|---------|-----------|----------|
| Secret manifests held real base64 passwords | Committed `Secret` with `Clarusway_1` | Replaced with `.example` manifests + Helm pulls from values at install |
| Base64 mistaken for encryption | `data:` fields are only encoded, not encrypted | Documented this; moved real values out of the repo entirely |
| MySQL data lost on pod restart | No persistent storage | Added PV + PVC mounted into the MySQL pod |
| Pods couldn't find the database | Hardcoded pod IPs | Used a Service (`mysql-service`) for stable DNS |
| Manual scaling under load | Fixed replica count | Added HPAs for web + result servers |
| Repeating config across deployments | Inline env vars | Centralized in a ConfigMap |

---

## 🗂️ Repository Structure

```
kubernetes-microservice-phonebook/
│
├── 📁 k8s/                              ← Raw Kubernetes manifests
│   ├── webserver-deploy.yaml / -svc.yaml / -hpa.yaml
│   ├── resultserver-deploy.yaml / -svc.yaml / -hpa.yaml
│   ├── mysql-deploy.yaml / -service.yaml / -pv.yaml / -pvc.yaml
│   ├── servers-cm.yaml                  ← ConfigMap
│   ├── mysql-secret.example.yaml        ← Secret template (no real values)
│   ├── servers-secret.example.yaml
│   └── ingress.yaml
│
├── 📁 helm/phonebook-chart/             ← Packaged Helm chart
│   ├── Chart.yaml
│   ├── values.yaml                      ← Configurable values (secrets overridable)
│   └── templates/                       ← Templated versions of all manifests
│
├── 📁 app/
│   ├── web-server/                      ← Write-side Flask service + Dockerfile
│   └── result-server/                   ← Read-side Flask service + Dockerfile
│
├── 📁 architecture/
│   ├── k8s-architecture.dot / .png / .svg   ← Graphviz cluster diagram
│   └── k8s-objects.dot / .png / .svg        ← Object relationships
│
├── 📁 docs/
│   └── lessons-learned.md
│
├── 📁 screenshots/
│   └── README.md
│
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md
```

---

## 🏗️ Cluster Architecture

![Kubernetes Architecture](./architecture/k8s-architecture.png)

```mermaid
graph TB
    User --> Ingress
    Ingress --> WebSvc[webserver-svc] --> WebPods[web pods]
    Ingress --> ResSvc[resultserver-svc] --> ResPods[result pods]
    WebPods --> DBSvc[mysql-service] --> DBPod[mysql pod] --> PVC[(PV/PVC)]
    ResPods --> DBSvc
    Secret -.->|env| DBPod
    ConfigMap -.->|env| WebPods
```

> Diagrams authored as **Graphviz DOT** (`architecture/*.dot`), rendered to PNG/SVG.

---

## 🧩 Object Relationships

![Kubernetes Objects](./architecture/k8s-objects.png)

---

## 🔐 Secret Management

No real credentials are committed. The repo contains only **templates**.

| Secret | How it's handled |
|--------|------------------|
| MySQL passwords | **Helm**: pulled from `values.yaml` at install (`{{ .Values.mysql.password \| b64enc }}`); override with `--set` |
| Raw manifests | `mysql-secret.example.yaml` / `servers-secret.example.yaml` — copy to the real name (gitignored) and fill in |
| App access | Credentials injected as **env vars** from the Secret; app reads via `os.getenv()` |

**Important:** Kubernetes `Secret` `data:` fields are **base64-encoded, not
encrypted**. Anyone with the manifest can decode them. That's exactly why the
real Secret manifests are gitignored and only `.example` templates are
committed. For production: **Sealed Secrets**, **External Secrets Operator**,
or a cloud secret store.

The `.gitignore` blocks `mysql-secret.yaml`, `servers-secret.yaml`, `*.pem`,
`*.key`, `.env`, and other sensitive files.

---

## ⚡ Quick Start

### Raw manifests
```bash
cp k8s/mysql-secret.example.yaml k8s/mysql-secret.yaml       # fill in base64 values
cp k8s/servers-secret.example.yaml k8s/servers-secret.yaml   # fill in password
kubectl apply -f k8s/
kubectl get pods,svc,hpa
```

### Helm
```bash
helm install phonebook ./helm/phonebook-chart \
  --set mysql.password='your-password' \
  --set mysql.rootPassword='your-root-password' \
  --set servers.password='your-password'
```

See [`docs/lessons-learned.md`](./docs/lessons-learned.md) for the deeper notes.

---

## 📜 Course Context

- **Topic:** Container orchestration with Kubernetes
- **Programme:** HF Informatik (Plattformentwicklung) @ GIBB Bern
- **Workshop:** DevOps practical training

---

## 👤 Author

**MALI GIBB Informatik HF**
HF Informatik (Plattformentwicklung) @ GIBB Bern

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.

---

> **Important note:** AI tools were used to support parts of the documentation and boilerplate, as is common in modern development workflows. All content has been reviewed, verified, and any unclear sections were worked through for full understanding.
