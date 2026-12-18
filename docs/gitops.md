# GitOps with Flux CD

This repository publishes its `lab-metallb` Helm chart ([`deploy/helm/`](../deploy/helm/)) to GitHub Container Registry (GHCR) as an OCI artifact on every semantic release so **Flux CD** can reconcile it declaratively.

```text
Git Repo (main) — deploy/helm/
  └── release.yml ──> GHCR OCI Chart ──> Flux OCIRepository + HelmRelease ──> Kubernetes Cluster
```

---

## Reconciling MetalLB via Flux `HelmRelease`

### 1. Namespace with Pod Security Admission Labels

Ensure `metallb-system` is labeled for `privileged` PSS (so application namespaces stay `restricted`) and contains your `dhi-pull-secret` (e.g., via External Secrets / SOPS):

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: metallb-system
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/audit: privileged
    pod-security.kubernetes.io/audit-version: latest
    pod-security.kubernetes.io/warn: privileged
    pod-security.kubernetes.io/warn-version: latest
```

### 2. Flux `OCIRepository` and `HelmRelease`

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: lab-metallb
  namespace: flux-system
spec:
  interval: 15m
  url: oci://ghcr.io/joeckr/charts/lab-metallb
  ref:
    semver: ">=0.2.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: metallb
  namespace: metallb-system
spec:
  interval: 15m
  chartRef:
    kind: OCIRepository
    name: lab-metallb
    namespace: flux-system
  values:
    metallb:
      imagePullSecrets:
        - name: dhi-pull-secret
    config:
      enabled: false
```

### 3. Enabling L2 Address Pools in GitOps

Because MetalLB validates `IPAddressPool` and `L2Advertisement` objects via a `ValidatingWebhookConfiguration` served by `metallb-controller`, either:

- Deploy `IPAddressPool` and `L2Advertisement` manifests in a separate Flux `Kustomization` with `dependsOn` pointing to the `metallb` `HelmRelease`, **or**
- Set `config.enabled: true` with your homelab IP range in `HelmRelease.spec.values` after the initial install completes (Flux will retry automatically if enabled from the start, though a `dependsOn` Kustomization avoids transient webhook errors).
