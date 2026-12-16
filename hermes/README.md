# Hermes gateway (nprd-apps)

Slice 0: always-on [Hermes Agent](https://hermesagent.com/docs) gateway on **nprd-apps**, provisioned by the upstream [hermes-agent-operator](https://github.com/hermeum/hermes-agent-operator). Bolster does not replace this operator.

This is not Coder and not `dkai-agent`. Desktop / laptop / phone reconnect via **Settings → Machines → Remote machine**.

| Item | Value |
|------|--------|
| Cluster | `nprd-apps` |
| Namespace | `hermes` |
| Operator chart | `oci://ghcr.io/hermeum/charts/hermes-agent-operator` `0.6.0` |
| CR | `HermesAgent/gateway` |
| Ingress | `hermes.dataknife.net` (Traefik; Webapp port **9120**) |
| Fleet path | `hermes/overlays/nprd-apps` |
| GitRepo | `gitops-dev-hermes-nprd-apps` |
| Secrets | [secrets/README.md](secrets/README.md) |

## Prerequisites

1. Secret `hermes-gateway-env` in namespace `hermes` (session token + model keys).
2. DNS for `hermes.dataknife.net` covered by the Traefik default wildcard (`wildcard-dataknife-net-tls`), same as Inferge / Sayagaki.
3. After merge to `main`, apply the GitRepo on Rancher:

```bash
kubectl --context rancher apply -f fleet-gitrepo-hermes-nprd-apps.yaml
```

The first Fleet pass may fail the `HermesAgent` until the operator installs CRDs; Fleet retries.

## Desktop attach

1. Open Hermes Desktop → **Settings → Machines → Add connection → Remote machine**.
2. URL: `https://hermes.dataknife.net`
3. Auth: **Session token** (value of `HERMES_DASHBOARD_SESSION_TOKEN` in `hermes-gateway-env`).
4. **Test** must pass HTTP **and** WebSocket (`/api/ws`).

Success: close the laptop; cron / chat on the gateway keep running.

## Out of scope (later slices)

- Slice 1: Inferge claims this gateway; Cursor `CURSOR_API_KEY` + `cursor-subscription-directsdk`
- Authentik OIDC instead of session token
- Bolster `runtime: hermes` child CRs (M3)
- prd-apps overlay
