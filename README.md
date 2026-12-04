# lab-metallb

Kubernetes-native lab repository for experimenting with MetalLB and hardened Kubernetes service deployments across local container runtimes and Kubernetes clusters.

> **Note**: This repository intentionally **does NOT include a Dockerfile**. If a custom image build is required, use an OCI image repository (such as `skeleton-oci`). Lab repositories focus on configuring, deploying, and testing upstream or pre-built services.

---

## Features

- **Helm Chart (`deploy/helm/`)**:
  - Single source of truth for Kubernetes deployments with PSS `restricted` defaults (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `RuntimeDefault` seccomp, `ALL` capabilities dropped).
- **Local Compose (`compose.yml`)**:
  - Spin up and test the lab service locally in seconds without requiring a cluster.
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory for deployment guides, GitOps, security standards, and testing workflows outside of the root README.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting (`deploy/helm/`), IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks.
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/`), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing the Helm chart to GHCR as an OCI artifact.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning and Helm chart packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Methods](docs/deployment.md) — Local Compose and Helm on Kubernetes.
- [GitOps (Flux CD)](docs/gitops.md) — Reconciling the published GHCR OCI chart via Flux `HelmRelease`.
- [Security & Hardened Architecture](docs/security.md) — Kubernetes PSS `restricted` compliance matrix and hardened Podman setup.
- [Testing & Validation](docs/testing.md) — 3-tier container/Kubernetes validation workflow.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Secret scanning, Trivy config scan, and workflow audits
│       ├── release.yml              # Semantic release and Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Helm chart definition
│       ├── values.yaml              # Default configuration values
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/               # Kubernetes manifests (Deployment, Service, Ingress)
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Helm and Compose deployment guides
│   ├── gitops.md                    # Flux CD GitOps reconciliation guide
│   ├── security.md                  # Hardened container, Podman, and PSS restricted security
│   └── testing.md                   # Validation and testing tiers
├── scripts/
│   └── template.sh                  # Helper script placeholder
├── compose.yml                      # Local lab service definition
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
| `compose` | Start local container stack with Podman Compose | `podman compose up -d` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `play` | Test Helm chart manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to current Kubernetes cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall test` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.1.0` -> `v0.2.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.1.0` -> `v0.1.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and runs a Helm packaging dry-run.

> [!IMPORTANT]
> **Helm Dry-Run Enabled**: Because `deploy/helm/` currently holds the placeholder `lab-service` chart, the `helm` job in [`.github/workflows/release.yml`](.github/workflows/release.yml) has `dry-run: true` so placeholder charts are not published to GHCR. Remove `dry-run: true` once a MetalLB chart is implemented and ready to publish.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
