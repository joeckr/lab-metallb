# GitOps with Flux CD

This repository publishes its Kubernetes Helm chart ([`deploy/helm/`](../deploy/helm/)) to GitHub Container Registry (GHCR) as an OCI artifact on every semantic release so **Flux CD** can reconcile it declaratively.

```text
Git Repo (main) — deploy/helm/
  └── release.yml ──> GHCR OCI Chart ──> Flux OCIRepository + HelmRelease ──> Kubernetes Cluster
```

---

## Reconciling Kubernetes via Flux `HelmRelease`

Point a Flux `OCIRepository` and `HelmRelease` at the published OCI chart from GHCR:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: lab-metallb
  namespace: flux-system
spec:
  interval: 15m
  url: oci://ghcr.io/joeckr/charts/lab-service
  ref:
    semver: ">=0.2.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: lab-metallb
  namespace: default
spec:
  interval: 15m
  chartRef:
    kind: OCIRepository
    name: lab-metallb
    namespace: flux-system
```
