# Hermes secrets (nprd-apps)

Create these in namespace `hermes` on **nprd-apps** before the Webapp listener will start. Never commit filled secrets.

`webapp.public_url` is `https://hermes.dataknife.net`, so the gateway **fails closed** unless a sign-in provider is configured. Slice 0 uses the [deployment session token](https://hermesagent.com/docs/user-guide/features/webapp-auth) (`HERMES_DASHBOARD_SESSION_TOKEN`). That token is full access to this instance.

## 1. Namespace

```bash
kubectl --context nprd-apps create namespace hermes --dry-run=client -o yaml | kubectl --context nprd-apps apply -f -
```

## 2. `hermes-gateway-env`

| Key | Required | Purpose |
|-----|----------|---------|
| `HERMES_DASHBOARD_SESSION_TOKEN` | yes | Desktop Remote + Webapp gate |
| `XAI_API_KEY` | no | Model (this desktop's default provider) |
| `CURSOR_API_KEY` | no | Slice 1 Cursor plugin; omit until then |
| `OPENAI_API_KEY` | no | Optional OpenAI-compatible providers |

Generate a token (do not paste it into git, chat, or tickets):

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
```

```bash
kubectl --context nprd-apps create secret generic hermes-gateway-env -n hermes \
  --from-literal=HERMES_DASHBOARD_SESSION_TOKEN='...' \
  --from-literal=XAI_API_KEY='...'
```

Rotate by recreating the secret and restarting the StatefulSet the operator owns (`gateway`).

## Order

1. Namespace + secret.
2. Merge this overlay to `main`.
3. `kubectl --context rancher apply -f fleet-gitrepo-hermes-nprd-apps.yaml`
4. Wait for `HermesAgent/gateway` Ready, then Desktop Test.
