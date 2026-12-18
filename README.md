# lab-metallb

Kubernetes-native lab repository for deploying **MetalLB** (`v0.16.2`) using **Docker Hardened Images (DHI)** in a Kubernetes homelab that enforces the **`restricted` Pod Security Standard (PSS)**.

> **Note**: This repository intentionally **does NOT include a Dockerfile**. It wraps the official upstream MetalLB Helm chart with hardened homelab defaults, DHI container images, and declarative Layer 2 (`IPAddressPool` / `L2Advertisement`) templates.

---

## Features

- **Hardened MetalLB Umbrella Helm Chart (`deploy/helm/`)**:
  - Wraps the upstream [`metallb`](https://metallb.github.io/metallb) chart (`0.16.2`) using **Docker Hardened Images**:
    - `dhi.io/metallb-controller:0.16.2-debian13`
    - `dhi.io/metallb-speaker:0.16.2-debian13`
  - **Restricted PSS Homelab Architecture**:
    - Controller runs fully compliant with PSS `restricted` (`runAsNonRoot: true`, UID/GID `65532`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `RuntimeDefault` seccomp, `ALL` capabilities dropped).
    - Speaker disables FRR and `frr-k8s` by default (eliminating non-DHI FRR images and `CAP_SYS_ADMIN`), enforces `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `RuntimeDefault` seccomp, and adds only `CAP_NET_RAW` alongside `hostNetwork: true` for L2 ARP/NDP.
    - Optional `Namespace` template (`namespace.create: true`) configures Pod Security Admission (`privileged`) on `metallb-system` so all application namespaces remain at `restricted`.
  - Declarative `IPAddressPool` and `L2Advertisement` templates (`config.enabled: true`) for homelab Layer 2 load balancing.
  - Control-plane / master node tolerations enabled by default for compact homelab clusters.
- **Local Sample Compose (`compose.yml`)**:
  - Lightweight DHI `nginx` sample service for local container verification (MetalLB itself requires a Kubernetes cluster).
- **Structured Documentation (`docs/`)**:
  - Dedicated guides for deployment, Flux CD GitOps, PSS `restricted` security architecture, and cluster validation.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting (`deploy/helm/`), IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks.
  - `trivy.yaml` & `.trivyignore.yaml`: Path-scoped, documented Trivy exceptions for the three unavoidable MetalLB infrastructure requirements (`hostNetwork`, `CAP_NET_RAW`, and controller webhook RBAC).
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.26.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/`), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing the `lab-metallb` Helm chart to GHCR as an OCI artifact.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning and Helm chart packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Methods](docs/deployment.md) — Preparing `metallb-system`, `dhi.io` pull secrets, Helm installation, and L2 pool configuration.
- [GitOps (Flux CD)](docs/gitops.md) — Reconciling the published GHCR OCI chart via Flux `OCIRepository` and `HelmRelease`.
- [Security & Hardened Architecture](docs/security.md) — Kubernetes PSS `restricted` compliance matrix, DHI images, and Trivy exception rationale.
- [Testing & Validation](docs/testing.md) — Static checks, manifest rendering, and live cluster `LoadBalancer` verification.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Secret scanning, Trivy config scan, and workflow audits
│       ├── release.yml              # Semantic release and Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # lab-metallb umbrella chart (depends on upstream metallb 0.16.2)
│       ├── Chart.lock               # Locked Helm dependency versions
│       ├── values.yaml              # Hardened DHI & homelab L2 defaults
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/               # Optional Namespace (PSA labels), IPAddressPool, L2Advertisement
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Helm and L2 pool deployment guide
│   ├── gitops.md                    # Flux CD GitOps reconciliation guide
│   ├── security.md                  # PSS restricted architecture, DHI, and Trivy exceptions
│   └── testing.md                   # Validation and cluster testing workflow
├── scripts/
│   └── template.sh                  # Helper script placeholder
├── .trivyignore.yaml                # Path-scoped Trivy exceptions for MetalLB speaker & webhook RBAC
├── trivy.yaml                       # Trivy config loading .trivyignore.yaml automatically
├── compose.yml                      # Local DHI nginx sample workload
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```bash
# Install tools and git hooks
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `compose` | Start local sample container with Podman Compose | `podman compose up -d` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template metallb deploy/helm/ --namespace metallb-system > rendered.yaml` |
| `helm-i` | Install/upgrade MetalLB chart in `metallb-system` | `helm upgrade --install metallb deploy/helm/ --namespace metallb-system` |
| `helm-u` | Uninstall MetalLB release from `metallb-system` | `helm uninstall metallb --namespace metallb-system` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.2.1` -> `v0.3.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.2.1` -> `v0.2.2`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and pushes the packaged `lab-metallb` Helm chart to GHCR (`oci://ghcr.io/joeckr/charts/lab-metallb`).

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
