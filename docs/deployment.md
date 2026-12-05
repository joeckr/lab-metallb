# Deployment Methods

This repository keeps [`deploy/helm/`](../deploy/helm/) as the **single source of truth** for the Kubernetes deployment, alongside a root [`compose.yml`](../compose.yml) for fast local iteration.

## Overview

| Method | Path | Target Environment |
|---|---|---|
| **Podman / Docker Compose** | [`compose.yml`](../compose.yml) | Local workstation / container runtime |
| **Helm Chart** | [`deploy/helm/`](../deploy/helm/) | Kubernetes clusters (PSS `restricted` defaults) |

---

## 1. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) for rapid local prototyping without a cluster:

```sh
# Start container in detached mode
mise run compose

# Follow logs
mise run logs

# Stop and remove container
mise run down
```

---

## 2. Kubernetes via Helm (`deploy/helm/`)

The Helm chart under [`deploy/helm/`](../deploy/helm/) provides hardened defaults for Kubernetes clusters enforcing the `restricted` Pod Security Standard:

- Parameterized upstream container image (`image:tag`), replica count, and ports.
- Standard Kubernetes Ingress (`networking.k8s.io/v1`).
- Non-root execution (`runAsNonRoot: true`), `readOnlyRootFilesystem: true` (with `emptyDir` mounts for `/tmp` and `/var/cache/nginx`), `RuntimeDefault` seccomp profile, and `ALL` capabilities dropped.
- Control-plane / master node tolerations for compact lab clusters.

```sh
# Lint and render templates
mise run helm-l
mise run helm-t

# Install to current kubectl context
mise run helm-i

# Uninstall release
mise run helm-u
```

For full cluster validation steps, see [Testing & Validation](testing.md).
