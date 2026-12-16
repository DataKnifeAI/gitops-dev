# gitops-dev

![GitOps development tools for prd-apps](docs/assets/gitops-dev-hero.jpg)


Development tools deployed to the **prd-apps** Kubernetes cluster via GitOps.

## Overview

This repository contains GitOps configurations for developer-focused tools that run on the production applications cluster. Each tool is deployed using declarative manifests (Helm charts, Kustomize) and follows the same patterns used in [gitops-tools](https://github.com/DataKnifeAI/gitops-tools).

## Target Cluster

- **Cluster**: `prd-apps`
- **Context**: `kubectl config use-context prd-apps`

## Tools

### [Coder](https://coder.com) — Cloud Development Environments

Coder provides secure, on-demand development environments (workspaces) that run on your infrastructure. It integrates with Cursor, VS Code, JetBrains, and other IDEs.

- **Docs**: [Install Coder on Kubernetes](https://coder.com/docs/install/kubernetes)
- **Path**: `coder/`
- **PostgreSQL**: Deployed via [CloudNativePG](https://cloudnative-pg.io/) operator (same pattern as `high-command-postgres` in the cluster)
- **Storage**: TrueNAS CSI NFS — see [docs/](docs/README.md)

### [Inferge](https://github.com/DataKnifeAI/inferge) — Issue-webhook herald

Inferge receives GitHub/GitLab issue webhooks, triages with a cheap LLM, and berths a Coder `dkai-agent` workspace.

- **Path**: `inferge/`
- **Namespace**: `inferge`
- **Image**: `harbor.dataknife.net/library/inferge` (GitLab CI → Harbor `library`)
- **Ingress**: `inferge.dataknife.net` (webhooks)
- **Secrets**: [inferge/secrets/README.md](inferge/secrets/README.md)

### Hermes gateway — always-on agent (nprd-apps)

Upstream [hermes-agent-operator](https://github.com/hermeum/hermes-agent-operator) plus one `HermesAgent` Webapp. Desktop **Settings → Machines → Remote machine**. Not Coder.

- **Path**: `hermes/`
- **Cluster**: `nprd-apps`
- **Namespace**: `hermes`
- **Ingress**: `hermes.dataknife.net` (Traefik, port 9120)
- **Fleet**: `hermes/overlays/nprd-apps` via `fleet-gitrepo-hermes-nprd-apps.yaml`
- **Secrets**: [hermes/secrets/README.md](hermes/secrets/README.md)

## Prerequisites

- [CloudNativePG operator](https://cloudnative-pg.io/documentation/current/installation/) installed on the cluster
- [Helm](https://helm.sh/) 3.5+
- [Fleet](https://fleet.rancher.io/) or `kubectl` for deployment

## Structure

```
gitops-dev/
├── coder/
│   ├── base/                    # Base Coder + PostgreSQL manifests
│   │   ├── postgres-cluster.yaml # CloudNativePG Cluster for Coder DB
│   │   ├── coder-helmchart.yaml  # Coder Helm chart config
│   │   └── ...
│   └── overlays/
│       └── prd-apps/            # prd-apps cluster overlay
│           ├── fleet.yaml
│           └── kustomization.yaml
├── inferge/
│   ├── base/                    # Generic Inferge manifests
│   ├── overlays/
│   │   └── nprd-apps/           # Self-contained Fleet overlay
│   └── secrets/                 # Secret examples (not live values)
├── hermes/
│   ├── overlays/
│   │   └── nprd-apps/           # Operator HelmChart + HermesAgent gateway
│   └── secrets/
├── docs/                        # Deployment and operations documentation
│   └── truenas-csi/             # TrueNAS CSI driver patches and migration
└── README.md
```

## PostgreSQL (CloudNativePG)

Coder requires PostgreSQL. This repo uses the **CloudNativePG operator** (same as `high-command-postgres` in the cluster) to provision a managed PostgreSQL cluster.

Connection format for Coder:
```
postgres://{user}:{password}@{cluster}-rw.{namespace}:5432/{database}?sslmode=disable
```

## Deployment

### Manual (kubectl)

```bash
kubectl --context prd-apps apply -k coder/overlays/prd-apps/
kubectl --context nprd-apps apply -k inferge/overlays/nprd-apps/
kubectl --context nprd-apps apply -k hermes/overlays/nprd-apps/
```

Prefer Fleet. Hermes also needs `hermes-gateway-env` first — [hermes/secrets/README.md](hermes/secrets/README.md).

### Fleet (GitOps)

- `prd-apps`: `fleet-gitrepo.yaml` (Coder)
- `nprd-apps`: `fleet-gitrepo-nprd-apps.yaml` (Inferge), `fleet-gitrepo-hermes-nprd-apps.yaml` (Hermes gateway)

```bash
kubectl --context rancher apply -f fleet-gitrepo-hermes-nprd-apps.yaml
```

## Adding New Tools

1. Create a new directory (e.g., `tool-name/`)
2. Add `base/` and `overlays/prd-apps/` structure
3. Update this README with the new tool
4. Follow existing patterns from `coder/` and [gitops-tools](https://github.com/DataKnifeAI/gitops-tools)
