# idp-gitops

Argo CD app-of-apps for the ithaca Internal Developer Platform. Terraform in [`idp-infra`](https://github.com/ithaca-lab-org/idp-infra) installs Argo CD on the GKE cluster and creates one **root Application** pointing at `apps/` here. Everything else is installed from this repo by Argo CD, in sync-wave order.

| Path | Purpose |
|---|---|
| `apps/` | One `Application` per add-on, ordered by `argocd.argoproj.io/sync-wave` |
| `platform/<name>/values.yaml` | Helm values for each add-on (referenced from its Application) |
| `scripts/check.sh` | Structural checks: sync-wave present, values file exists, chart version pinned |

## Sync waves

Each wave waits for the previous one to be Healthy. Gaps in the numbering are deliberate.

| Wave | Application | What it does |
|---|---|---|
| 1 | cert-manager | CRDs and controller; Workload Identity for Cloud DNS DNS-01 |
| 2 | tailscale-operator | Private tailnet access (OAuth Secret created by `make up` in idp-infra) |
| 2 | istio-prereqs | `istio-system` namespace and the GKE `system-node-critical` ResourceQuota |
| 3 | istio-base | Istio CRDs |
| 4 | istiod | Control plane, ambient profile |
| 5 | istio-cni, ztunnel | Node agents (ambient data plane) |
| 6 | ingress | Let's Encrypt issuers, wildcard certificate, ingress Gateway on the static IP |
| 7 | echo | Phase 0 test app at `https://echo.apps.ithaca-idp.com` |
| 7 | vault | Vault (1 Raft node, Cloud KMS auto-unseal, TLS listener from an in-cluster cert-manager CA, no injector) and its one-time `vault-config` Job; see `workloads/vault/README.md` |
| 8 | vault-secrets-operator | Vault Secrets Operator (CRDs, controller) |
| 8 | identity | `identity` namespace, lldap (LDAP) and the Keycloak Postgres; Secrets from `bootstrap-secrets.sh` |
| 9 | keycloak | Keycloak (official image, codecentric keycloakx chart), realm `ithaca` federated to lldap, `idp-portal` OIDC client |
| 10 | identity-admin-access | Tailscale Ingresses for the Keycloak admin console and lldap UI (needs MagicDNS and HTTPS certificates enabled on the tailnet) |
| 10 | vault-admin-access, vault-demo | Tailscale Ingress `vault-admin`; VSO demo syncing `kv/vault-demo/hello` into Secret `vault-demo/hello` |
| 11 | portal | portal-api (Keycloak OIDC login) in `idp-system` at `https://portal.apps.ithaca-idp.com`; image from Artifact Registry, built by the idp-portal repo. Secrets page: write-only Vault role `portal-secrets` (`workloads/vault/README.md` "Portal Secrets") |
| 12 | idp-operator | TeamNamespace operator: namespaces and guardrails (quota, default-deny, gateway allow), `WorkloadIdentity`, `ManagedSecret`, the tenant names in the `wildcard-apps` certificate. CRDs, RBAC and admission policies come from the idp-portal repo at the image commit (`apps/idp-operator.yaml`: bump the sources and the images together) |
| 12 | idp-broker (same app) | Resource broker: `BucketClaim` and `ResourceGrant` into Cloud Storage buckets and bucket-level IAM (idp-infra ADR 0010). Own Deployment and Google service account `idp-broker@`; switch `BROKER_ENABLED` in `workloads/idp-operator/idp-broker.yaml`; the portal page is `RESOURCES_ENABLED` in `workloads/portal/portal-api.yaml` |
| 14 | prometheus-operator-crds | Prometheus Operator CRDs on their own, so they are Established before the operator starts in wave 15 (chart version in step with the operator pinned by kube-prometheus-stack) |
| 15 | kube-prometheus-stack, monitoring-config | Prometheus, Grafana, kube-state-metrics and node-exporter in `monitoring` (idp-infra ADR 0013 phase 1; Alertmanager off, 6 h retention, no disk, operator webhooks off); default-deny ingress NetworkPolicies. Grafana admin Secret `grafana-admin` comes from `bootstrap-secrets.sh` |
| 16 | monitoring-admin-access | Tailscale Ingress `grafana-admin` (Grafana is never public) |
| 16 | monitoring-targets | ServiceMonitors and PodMonitors of the platform (ADR 0013 phase 2a): istiod, ztunnel, ingress gateway, cert-manager. Only objects labelled `release: kube-prometheus-stack` are scraped |
| 12 | idp-delivery (same app) | Delivery controller: `DeliveryPipeline` and `DeliveryRun` into a Spinnaker application, pipeline and executions via Gate (idp-infra ADR 0011). Own Deployment and ServiceAccount, no credentials; switch `DELIVERY_ENABLED` in `workloads/idp-operator/idp-delivery.yaml`; the only caller allowed into Gate (`platform/spinnaker/networkpolicy.yaml`) |

Istio 1.27.1 values are the ones proven by the ambient smoke test in `idp-infra` (`docs/smoke-ambient.md`, ADR 0002).

## Exposure

Hybrid: the public ingress carries only what end users need, admin surfaces are tailnet-only.

| Surface | Reached through | Notes |
|---|---|---|
| `https://auth.apps.ithaca-idp.com/realms/ithaca/*`, `/resources/*` | Istio ingress Gateway (HTTPRoute `keycloak-public`) | Allow-list: the admin console, `/admin`, the master realm (except the two static 3rd-party-cookie check pages the admin console iframes) and metrics have no route (404) |
| Keycloak admin console | Tailscale Ingress `keycloak-admin` | `https://keycloak-admin.<tailnet>.ts.net`, set as `KC_HOSTNAME_ADMIN` |
| lldap UI | Tailscale Ingress `lldap-admin` | `https://lldap-admin.<tailnet>.ts.net` |
| Vault UI and API | Tailscale Ingress `vault-admin` | `https://vault-admin.<tailnet>.ts.net` |
| Portal (later) | Istio ingress Gateway | `portal.apps.ithaca-idp.com`, route added with the portal Deployment |

## Seeded dev users

`workloads/identity/lldap-seed.yaml` is an Argo CD post-sync Job that creates three groups and seven fixture users in lldap on every rebuild (lldap's own bootstrap script, definitions in ConfigMaps). The password comes from Secret Manager through `idp-infra`, never from Git. It never deletes users you create by hand. Remove the file to stop seeding.

## TLS

The wildcard certificate for `*.apps.ithaca-idp.com` uses the **Let's Encrypt staging** issuer by default. Production allows only 5 duplicate certificates a week and every `make down` discards the Secret, so a few rebuilds would lock it out. Staging certificates are not trusted by browsers. For a demo, change `issuerRef.name` in `workloads/ingress/certificate.yaml` to `letsencrypt-prod`, merge, and switch back afterwards (see ADR 0006 in `idp-infra`).

## How a change reaches the cluster

PR to `main` -> checks pass -> squash merge -> Argo CD syncs (automated, prune, self-heal). There is no manual deploy step. See `CLAUDE.md` for the working rules.

## Repo hygiene

Same set as `idp-infra`: protected `main` (ruleset as code), conventional commits, SHA-pinned least-privilege workflows, zizmor + CodeQL, dependency review, OpenSSF Scorecard, gitleaks, release-please.
