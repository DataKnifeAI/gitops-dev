# Inferge secrets

Create these in namespace `inferge` on **prd-apps** before flipping `INFERGE_DRY_RUN` to `false`. Never commit filled secrets.

## 1. `inferge-secrets`

| Key | Purpose |
|-----|---------|
| `OPENAI_API_KEY` | Cheap-LLM triage. Empty → heuristic classifier |
| `CURSOR_API_KEY` | Injected into the Coder workspace as `cursor_api_key` |
| `CODER_TOKEN` | Coder API token that can create/start `dkai-agent` workspaces |
| `GITHUB_WEBHOOK_SECRET` | HMAC for `X-Hub-Signature-256` |
| `GITHUB_TOKEN` | Comments/labels on GitHub issues |
| `GITLAB_WEBHOOK_TOKEN` | Shared token for `X-Gitlab-Token` |
| `GITLAB_TOKEN` | Notes/labels on GitLab issues |

```bash
kubectl create namespace inferge --dry-run=client -o yaml | kubectl apply -f -

kubectl create secret generic inferge-secrets -n inferge \
  --from-literal=OPENAI_API_KEY='...' \
  --from-literal=CURSOR_API_KEY='...' \
  --from-literal=CODER_TOKEN='...' \
  --from-literal=GITHUB_WEBHOOK_SECRET='...' \
  --from-literal=GITHUB_TOKEN='...' \
  --from-literal=GITLAB_WEBHOOK_TOKEN='...' \
  --from-literal=GITLAB_TOKEN='...'
```

Or copy `inferge-secrets.yaml.example`, fill `stringData`, `kubectl apply -f` (keep the file out of git).

## 2. `harbor-registry-secret`

```bash
kubectl create secret docker-registry harbor-registry-secret \
  --docker-server=harbor.dataknife.net \
  --docker-username='robot$library+ci-builder' \
  --docker-password='...' \
  --namespace=inferge
```

Use the org Harbor robot account (see [gitops-tools Harbor docs](https://github.com/DataKnifeAI/gitops-tools/blob/main/docs/HARBOR.md)).

## Order

1. Namespace + both secrets. Leave `OPENAI_API_KEY` empty until someone approves which issue fields may be sent to OpenRouter. An empty key stays on heuristic triage. Keep `INFERGE_DRY_RUN=true` until that approval. This repo does not treat dry-run as the control that keeps issue text on the LAN.
2. Database, before any Inferge writer starts. `inferge-data` is a new claim in namespace `inferge`. It does not reference PVC `slashbay-data`, and the file is `/data/inferge.db`, not `/data/slashbay.db`. Scale the Slashbay Deployment to 0, then copy `/data/slashbay.db` onto `inferge-data` as `/data/inferge.db`. Start Inferge only after that copy. A fresh database is allowed only when an operator has recorded that reset. Do not delete `slashbay-data` until the copy or that recorded reset is done.
3. On the existing GitRepo `gitops-dev-prd-apps`, replace `slashbay/overlays/prd-apps` with `inferge/overlays/prd-apps`. Add the Inferge path only when the Slashbay path is absent. Do not create a second GitRepo.
4. Apply `inferge/overlays/prd-apps` only after step 2. Fleet then starts the Deployment on `inferge-data`.
5. Point GitHub and GitLab webhooks at `inferge.dataknife.net` only after an authenticated delivery reaches Inferge. `keepResources: true` leaves the old Slashbay Deployments, Services, Ingress, and workers with no GitOps owner. Delete those retained Slashbay workloads once Inferge owns delivery, including Ingress `slashbay` on `slashbay.dataknife.net`, so stale senders cannot still reach Slashbay. This cutover ends there; do not run both deployments.
6. Set `INFERGE_DRY_RUN=false` on ConfigMap `inferge-config` when ready to berth workspaces.
