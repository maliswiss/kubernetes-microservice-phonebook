# Lessons Learned

## What worked well

### Deployments self-heal
Declaring a Deployment with `replicas: 2` means Kubernetes keeps two pods alive.
Killing a pod (`kubectl delete pod ...`) immediately triggers a replacement.
You manage the desired state, not individual pods.

### Services for stable addressing
Pods get new IPs every time they restart. A Service (`mysql-service`) gives a
stable DNS name that always routes to a live pod, so the web tier never needs
to know pod IPs.

### ConfigMap / Secret separation
Non-secret config (database name, host) went in a ConfigMap; credentials went
in Secrets. Same injection mechanism (env vars), but the separation makes it
clear what's sensitive.

### Helm templating for secrets
The Helm chart pulls secret values from `values.yaml` at install time
(`{{ .Values.mysql.password | b64enc }}`), so the chart itself carries no real
credentials — they're supplied with `--set` or a private values file.

### PV/PVC for MySQL persistence
Mounting a PersistentVolumeClaim into the MySQL pod means the database survives
pod restarts and rescheduling. Without it, every restart wiped the data.

---

## What didn't work the first time

### Secret manifest had a real password
The starting project committed `mysql-secret.yaml` with
`MYSQL_PASSWORD: Q2xhcnVzd2F5XzE=` — which is just base64 for a real password.

**Fix:** Removed the real Secret manifests. Committed only
`*-secret.example.yaml` templates; the real ones are gitignored. The Helm chart
templates secrets from values.

### I thought base64 meant "encrypted"
Kubernetes Secret `data:` fields are base64-**encoded**, not encrypted. Anyone
with the YAML can `base64 -d` it.

**Fix:** Treat Secret manifests as sensitive, keep them out of git, and note
that production needs Sealed Secrets / External Secrets / a cloud secret store.

### MySQL lost data on restart
First version had no persistent storage; restarting the MySQL pod wiped
everything.

**Fix:** Added a PV + PVC mounted at the MySQL data directory.

### HPA did nothing
The autoscaler reported `<unknown>/50%` and never scaled.

**Fix:** HPA needs resource `requests` defined on the containers to have a
baseline; added CPU requests to the Deployments.

### Pods couldn't resolve the database
Early manifests referenced a pod IP that changed on restart.

**Fix:** Reference the Service name (`mysql-service`), which is stable.

---

## What I'd do differently

### Use StatefulSet for MySQL
A Deployment works for a single MySQL pod, but databases are stateful.
A StatefulSet gives stable network identity and ordered, graceful scaling —
the right primitive for databases.

### Resource limits, not just requests
I set requests (for HPA). Production should also set limits to prevent a
runaway pod from starving others.

### Sealed Secrets
For GitOps, Sealed Secrets let you commit an *encrypted* secret safely; the
controller decrypts it in-cluster. That would let secrets live in git securely.

### Liveness and readiness probes
The pods have no health probes. Adding them lets Kubernetes restart hung pods
and keep traffic off pods that aren't ready yet.

### Namespaces
Everything is in `default`. Separating tiers (or environments) into namespaces
would improve isolation and RBAC.

---

## Surprises

### Declarative everything
You never tell Kubernetes "start this pod." You declare "I want 3 of these" and
the control loop continuously reconciles reality toward that. It's a mindset
shift from imperative ops.

### Services are just label selectors
A Service finds its pods by matching labels, not by being explicitly wired.
Change a pod's labels and it silently leaves/joins the Service.

### Helm is templated YAML
At its core Helm is Go templates over Kubernetes YAML plus a values file.
Once that clicks, the chart structure makes sense.

### The same app, two ways
Providing both raw manifests and a Helm chart showed the trade-off: manifests
are explicit and easy to read; Helm is reusable and configurable but adds a
templating layer.

---

## Skills practiced

- [x] Kubernetes Deployments + self-healing
- [x] Horizontal Pod Autoscalers
- [x] Services (ClusterIP) for stable addressing
- [x] Ingress for external routing
- [x] ConfigMap vs Secret separation
- [x] PersistentVolume + PersistentVolumeClaim
- [x] Multi-service (microservice) architecture
- [x] Helm chart authoring + templating
- [x] Helm values for secret injection
- [x] kubectl apply / get / describe workflow
- [x] Understanding base64 ≠ encryption
