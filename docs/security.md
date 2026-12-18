# Security & Hardened Architecture

This repository deploys **MetalLB** in Kubernetes homelab clusters that enforce the **`restricted` Pod Security Standard (PSS)** cluster-wide, using **Docker Hardened Images (DHI)** and least-privilege defaults.

---

## Kubernetes PSS `restricted` & MetalLB Architecture

Kubernetes Pod Security Admission (PSA) `restricted` forbids `hostNetwork: true` and `CAP_NET_RAW`. Because MetalLB is a cluster-level network infrastructure component (like a CNI plugin), its two components have different privilege requirements:

1. **`metallb-controller` (Fully PSS `restricted` compliant)**:
   - Runs as non-root (`runAsNonRoot: true`, UID/GID `65532`).
   - Uses `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `seccompProfile.type: RuntimeDefault`, and drops `ALL` capabilities.
   - Uses `dhi.io/metallb-controller:0.16.2-debian13`.
2. **`metallb-speaker` (Minimal infrastructure privilege)**:
   - Requires `hostNetwork: true` and `CAP_NET_RAW` to respond to Layer 2 ARP/NDP requests on node interfaces.
   - Disables both `frrk8s` (`frrk8s.enabled: false`) and legacy FRR (`speaker.frr.enabled: false`) by default, eliminating non-DHI FRR images, `CAP_SYS_ADMIN`, and extra host volumes.
   - Enforces `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `seccompProfile.type: RuntimeDefault`, and drops `ALL` capabilities before adding only `NET_RAW`.
   - Uses `dhi.io/metallb-speaker:0.16.2-debian13`.

### Namespace Isolation Strategy

To preserve `restricted` PSS across all application namespaces while permitting the MetalLB speaker DaemonSet to run:

- Deploy MetalLB into a dedicated `metallb-system` namespace labeled with `pod-security.kubernetes.io/enforce: privileged`.
- Keep all workload namespaces at `pod-security.kubernetes.io/enforce: restricted`.
- Do not schedule application workloads inside `metallb-system`.

---

## Security Compliance Matrix

| Component | Image | `runAsNonRoot` | `readOnlyRootFilesystem` | `allowPrivilegeEscalation` | `seccompProfile` | Capabilities | `hostNetwork` |
|---|---|---|---|---|---|---|---|
| **Controller** | `dhi.io/metallb-controller:0.16.2-debian13` | `true` (`65532`) | `true` | `false` | `RuntimeDefault` | Drop `ALL` | `false` |
| **Speaker** | `dhi.io/metallb-speaker:0.16.2-debian13` | `false` (required for `CAP_NET_RAW`) | `true` | `false` | `RuntimeDefault` | Drop `ALL`, add `NET_RAW` | `true` |

---

## Docker Hardened Images (DHI)

Both MetalLB components use Docker Hardened Images from `dhi.io`:

- **Minimal attack surface**: Distroless/Debian 13 hardened base with zero-known CVEs and VEX metadata.
- **Supply chain security**: Signed provenance and SBOMs.
- **Private registry auth**: Configure `metallb.imagePullSecrets` with a `kubernetes.io/dockerconfigjson` secret for `dhi.io`.

---

## Trivy IaC Exceptions (`.trivyignore.yaml`)

`trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` scans the rendered Helm chart including the upstream `metallb` subchart. Three path-scoped exceptions are documented in [`.trivyignore.yaml`](../.trivyignore.yaml) (loaded automatically via [`trivy.yaml`](../trivy.yaml)):

| Rule ID | Severity | Scoped Path | Justification |
|---|---|---|---|
| `KSV-0114` | CRITICAL | `helm/charts/metallb/templates/rbac.yaml` | Controller ClusterRole manages its own `resourceNames`-scoped `metallb-webhook-configuration` for webhook CA bundle injection. |
| `KSV-0009` | HIGH | `helm/charts/metallb/templates/speaker.yaml` | Speaker DaemonSet requires `hostNetwork: true` to announce LoadBalancer IPs on node interfaces. |
| `KSV-0119` | HIGH | `helm/charts/metallb/templates/speaker.yaml` | Speaker requires `CAP_NET_RAW` to send L2 ARP/NDP responses. |
