# Inferge

[Inferge](https://github.com/DataKnifeAI/inferge) — DataKnifeAI issue-webhook herald. Issues dock here, cheap-LLM triage decides if they are work, and a Coder workspace is berthed for a coding agent.

Image is built in GitLab CI (GitHub mirror) and pushed to Harbor. This repo only deploys it.

## Target

| Item | Value |
|------|--------|
| Cluster | `prd-apps` |
| Namespace | `inferge` |
| Image | `harbor.dataknife.net/library/inferge` |
| Fleet path | `inferge/overlays/prd-apps` |
| Ingress | `inferge.dataknife.net` (nginx; GitHub/GitLab webhooks) |
| Coder | `https://coder.dataknife.net` (`CODER_ACCESS_URL`) |

## Prerequisites

1. Harbor image exists (`library/inferge`) and `harbor-registry-secret` in namespace `inferge`
2. Application secret `inferge-secrets` — see [secrets/README.md](secrets/README.md)
3. DNS for `inferge.dataknife.net` if webhooks must reach the cluster from GitHub/GitLab.com

## Deployment

```bash
kubectl config use-context prd-apps
# secrets first — see secrets/README.md
kubectl apply -k overlays/prd-apps/
```

`overlays/prd-apps` is self-contained (no `../../base`) so Fleet can use that directory as the GitRepo path, same as Coder.

Leave `INFERGE_DRY_RUN=true` on the ConfigMap until secrets and Coder are ready. Pin the image tag after the first Harbor release (siblings pin `high-command-*:v0.N`).

App-repo copy of these manifests: [DataKnifeAI/inferge](https://github.com/DataKnifeAI/inferge) `deploy/`.
