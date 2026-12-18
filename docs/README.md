# Documentation

Detailed documentation for `lab-metallb` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Methods](deployment.md) — Local Compose and Kubernetes deployment via Helm (`deploy/helm/`).
- [GitOps (Flux CD)](gitops.md) — Reconciling the published GHCR OCI Helm chart via Flux `OCIRepository` and `HelmRelease`.
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`) compliance matrix and hardened local Podman setup.
- [Testing & Validation](testing.md) — 3-tier validation workflow across Compose, Podman Play Kube, and live Kubernetes clusters.
