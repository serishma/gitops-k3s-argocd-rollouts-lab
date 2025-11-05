# GitOps K3s Argo CD Rollouts Lab

#### Requirements

##### 1. Cluster
- Deploy a local k3s cluster.  
- Document a minimal verification checklist (cluster reachable, core namespaces healthy).

##### 2. GitOps bootstrap
- Install Argo CD declaratively (managed by Git, not Helm commands after first apply).  
- Use the app-of-apps model: a single root Application manages all platform components.

##### 3. Platform components (all GitOps-managed)
- Ingress: NGINX (do not rely on the built-in k3s traefik; disable or replace).  
- Observability: kube-prometheus-stack (Prometheus/Grafana/Alertmanager).  
- Argo Rollouts.  
- Secrets management via encrypted manifests (Sealed Secrets or SOPS).

##### 4. Application deployment
- Deploy the podinfo app via Argo CD.  
- Expose it through ingress.  
- Ensure Prometheus scrapes podinfo metrics and they appear in Grafana.

##### 5. Progressive delivery
- Configure a canary rollout for podinfo with Argo Rollouts.  
- Gate promotion based on Prometheus metrics.  
- Demonstrate:  
  - a successful rollout to 100%  
  - a failed rollout that triggers automatic rollback

##### 6. Operations and reliability artefacts
- Define SLOs/SLIs for podinfo availability and latency.  
- Specify alert thresholds and justify them briefly.  
- Provide a short runbook for:  
  - pausing/aborting a rollout  
  - interpreting metrics  
  - restoring the application  
- Produce one short postmortem from your failed rollout test.

---

#### Deliverables
- Public Git repository with all platform and app manifests.  
- One-page “how to run” instructions to reproduce the lab from scratch on k3s.  
- Screenshots or exported evidence of:  
  - Argo CD sync status  
  - Grafana metrics  
  - Successful and failed canary history  
- One completed postmortem.
