# Deployment Methods

This repository keeps [`deploy/helm/`](../deploy/helm/) as the **single source of truth** for deploying MetalLB on Kubernetes using **Docker Hardened Images (DHI)**.

## Overview

| Method | Path | Target Environment |
|---|---|---|
| **Helm Chart** | [`deploy/helm/`](../deploy/helm/) | Kubernetes homelab clusters enforcing `restricted` PSS |
| **Podman / Docker Compose** | [`compose.yml`](../compose.yml) | Local DHI `nginx` sample backend (MetalLB itself requires Kubernetes) |

---

## 1. Prerequisites (Restricted PSS Homelab)

### Create and Label the `metallb-system` Namespace

In a cluster enforcing the `restricted` Pod Security Standard globally, MetalLB must be isolated in its own dedicated infrastructure namespace (`metallb-system`) labeled with `privileged` so the `speaker` DaemonSet can use `hostNetwork` and `CAP_NET_RAW`:

```sh
kubectl create namespace metallb-system
kubectl label namespace metallb-system \
  pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/audit=privileged \
  pod-security.kubernetes.io/audit-version=latest \
  pod-security.kubernetes.io/warn=privileged \
  pod-security.kubernetes.io/warn-version=latest
```

> Alternatively, set `namespace.create=true` when rendering or applying the chart if you manage the namespace through Helm.

### Create the `dhi.io` Image Pull Secret

Docker Hardened Images (`dhi.io/metallb-controller` and `dhi.io/metallb-speaker`) require registry credentials in the `metallb-system` namespace:

```sh
kubectl create secret docker-registry dhi-pull-secret \
  --namespace metallb-system \
  --docker-server=dhi.io \
  --docker-username=<your-dhi-username> \
  --docker-password=<your-dhi-token>
```

---

## 2. Install MetalLB via Helm (`deploy/helm/`)

### Step 1: Install MetalLB Controller, Speaker, and CRDs

Keep `config.enabled=false` (the default) on the initial install so the MetalLB controller and its validating webhook become Ready before creating `IPAddressPool` and `L2Advertisement` resources:

```sh
mise run helm-d
helm upgrade --install metallb deploy/helm/ \
  --namespace metallb-system \
  --set "metallb.imagePullSecrets[0].name=dhi-pull-secret"
```

Wait for the controller and speakers to be ready:

```sh
kubectl -n metallb-system rollout status deployment/metallb-controller
kubectl -n metallb-system rollout status daemonset/metallb-speaker
```

### Step 2: Enable Homelab Layer 2 IP Pool & Advertisement

Override `config.ipAddressPools` with a free IP range on your homelab LAN (outside your router's DHCP range) and enable `config.enabled=true`:

```sh
helm upgrade --install metallb deploy/helm/ \
  --namespace metallb-system \
  --set "metallb.imagePullSecrets[0].name=dhi-pull-secret" \
  --set config.enabled=true \
  --set "config.ipAddressPools[0].name=homelab-pool" \
  --set "config.ipAddressPools[0].addresses[0]=192.168.1.240-192.168.1.250"
```

### Uninstall

```sh
mise run helm-u
```

For full cluster validation steps, see [Testing & Validation](testing.md).
