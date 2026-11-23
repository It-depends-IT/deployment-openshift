# Nurse Training App deployment

Kustomize manifests for [It-depends-IT/nurse-training-app](https://github.com/It-depends-IT/nurse-training-app).

| Component  | Kind                   | Image                                                  |
|------------|------------------------|--------------------------------------------------------|
| postgres   | CNPG Cluster (1 inst.) | `ghcr.io/cloudnative-pg/postgresql` (pinned in `postgres.yml`) |
| db-manager | Job (Argo CD Sync hook)| `ghcr.io/it-depends-it/nurse-training-app-db-manager`  |
| auth       | Deployment + Service   | `ghcr.io/it-depends-it/nurse-training-app-auth`        |
| cms        | Deployment + Service   | `ghcr.io/it-depends-it/nurse-training-app-cms`         |
| courses    | Deployment + Service   | `ghcr.io/it-depends-it/nurse-training-app-courses`     |
| docs       | Deployment + Service   | `ghcr.io/it-depends-it/nurse-training-app-docs`        |
| haproxy    | Deployment + Service   | `docker.io/library/haproxy` (pinned in `haproxy.yml`)  |

Each environment has a single Route (`base/route.yml`) pointing at HAProxy, which routes by path
(`base/haproxy.cfg`): `/api/auth`, `/api/cms` and `/api/courses` go to their service, and
everything else goes to `docs` (Swagger UI at `/api/docs`). The config is generated into a
ConfigMap with a hash suffix, so editing `haproxy.cfg` rolls the HAProxy pod automatically.
Example: `https://nurse-training-app-env-group1-test.apps.inholland-minor.openshift.eu/api/docs`.

## Prerequisites (per namespace)

`ghcr-pull-secret` has to exist already, as it did for fotoshow. The app secret is kept out of git:

```sh
oc -n env-group1-test create secret generic nurse-training-app \
  --from-literal=JWT_SECRET="$(openssl rand -base64 48)"
```

Postgres runs as a CloudNativePG `Cluster` named `postgres` (see `postgres.md`). The operator
creates the `nurse_training` database owned by `nurse`, generates the password into the
`postgres-app` secret, and exposes the primary as the `postgres-rw` service. The apps and
db-manager read their credentials from `postgres-app`. For a superuser shell:

```sh
oc -n env-group1-test exec -it postgres-1 -- psql -U postgres
```

## Startup order

Argo CD syncs in waves and waits for each wave to be healthy before starting the next:

1. `postgres` CNPG Cluster (wave -2)
2. `db-manager` Job (wave -1, Sync hook), which runs the schema migrations and has to complete
3. everything else (wave 0)

If db-manager fails, the sync stops and the apps keep running their previous version, so new
code never starts against a schema that hasn't been migrated. On top of that, `base/wait-for-postgres.yml`
is patched into auth, cms, courses and db-manager as an init container. It blocks each pod until
`postgres-rw` accepts connections, which also covers pod restarts outside of a sync. Its image is
copied from the Cluster's `imageName`.

## Updating images

All app images (auth, cms, courses, db-manager, docs) are pinned to the same tag. Set `tag` in
`base/image-tag.yml` to the commit SHA of a successful "Build and Push" run:

```sh
sed -i 's/^  tag: .*/  tag: <sha>/' base/image-tag.yml
```

A kustomize `replacements` rule copies it onto every Deployment and Job image. Postgres is pinned
separately via `imageName` in `base/postgres.yml`, because the CNPG `Cluster` isn't targeted.

## Rendering

```sh
oc kustomize overlays/test
```

## Monitoring (k3s only)

`base/prometheus` runs [kube-prometheus](https://github.com/prometheus-operator/kube-prometheus)
(Prometheus, Alertmanager, prometheus-operator, node-exporter, kube-state-metrics) in the app
namespace, minus its Grafana and prometheus-adapter, and `PodMonitor`s for CNPG and HAProxy.
Grafana comes from `base/grafana`. Both are only included by the k3s overlay, since kube-prometheus
needs cluster-admin. The CRDs are too large for client-side apply, so the Argo CD Application needs
the `ServerSideApply=true` sync option (by hand: `oc apply --server-side -k overlays/k3s`).

## authentik (k3s only)

[authentik](https://goauthentik.io) is deployed separately from the app, into its own `authentik`
namespace (as its own Argo CD Application, or by hand: `kubectl apply -k authentik`). It runs as an
`authentik-server` Deployment (web UI, API, OAuth endpoints) and an `authentik-worker` Deployment
(background tasks), both from the same image; since 2025.10 it no longer needs Redis. They share
the `authentik-data` PVC, mounted at `/data`, for uploaded files such as icons.

It has a dedicated CNPG `Cluster` named `postgres` in that namespace: the operator creates the
`authentik` database and the `postgres-app` secret authentik reads its credentials from. A
`wait-for-postgres` init container holds both pods until `postgres-rw` accepts connections. The
server is exposed as a NodePort on `30081` (HTTP, container port 9000) and expected to be reachable
at `https://cluster-authentik.homelabserver.dev`.

The secret key (used to sign sessions and tokens) is kept out of git and has to exist before the
pods can start. Don't change it after the first start:

```sh
kubectl -n authentik create secret generic authentik \
  --from-literal=secret-key="$(openssl rand -base64 60 | tr -d '\n')"
```

authentik sends email (password recovery, email verification, notifications) over SMTP. The port and
encryption are in the `authentik-env` ConfigMap (587 with STARTTLS); the server, login and sender
address come from the `authentik-email` secret, which is loaded into both pods as environment
variables and has to exist before they can start. For Gmail, use an
[app password](https://myaccount.google.com/apppasswords):

```sh
kubectl -n authentik create secret generic authentik-email \
  --from-literal=AUTHENTIK_EMAIL__HOST=smtp.gmail.com \
  --from-literal=AUTHENTIK_EMAIL__USERNAME='<account>@gmail.com' \
  --from-literal=AUTHENTIK_EMAIL__PASSWORD='<app password>' \
  --from-literal=AUTHENTIK_EMAIL__FROM='authentik <<account>@gmail.com>' \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n authentik rollout restart deployment authentik-server authentik-worker
```

Any other `AUTHENTIK_EMAIL__*` key in the secret overrides the ConfigMap, e.g. `AUTHENTIK_EMAIL__PORT=465`
with `AUTHENTIK_EMAIL__USE_TLS=false` and `AUTHENTIK_EMAIL__USE_SSL=true` for implicit TLS. To check
the settings, run `kubectl -n authentik exec deploy/authentik-worker -- ak test_email <address>`.

Then create the first admin account at
`https://cluster-authentik.homelabserver.dev/if/flow/initial-setup/` (the user is `akadmin`).

`rbac-cluster.yml` gives the listed users cluster-admin. It relies on the k3s API server
trusting authentik as its OIDC issuer (`--oidc-issuer-url=https://cluster-authentik.homelabserver.dev/application/o/<slug>/`,
`--oidc-username-claim=email`), which is configured on the nodes, not here.

### Grafana login via authentik

Grafana signs users in through authentik using generic OAuth
([authentik docs](https://integrations.goauthentik.io/monitoring/grafana/)). The settings are in
`base/grafana/grafana.ini`. The Grafana pod has to be able to reach the authentik URL. The local
`admin` login stays enabled as a fallback.

In authentik (Admin interface → Applications → **Create with provider**):

- **Application**: name `Grafana`, slug `grafana` (the slug is part of the sign-out URL in `grafana.ini`)
- **Provider**: OAuth2/OpenID, client type **Confidential**, Client ID `grafana`
- **Redirect URIs**: Strict, `https://cluster-grafana.homelabserver.dev/login/generic_oauth`
- **Advanced protocol settings → Scopes**: keep `email`, `openid`, `profile` and add `offline_access`,
  so Grafana gets a refresh token

Roles come from authentik groups, which the default `profile` scope puts in the `groups` claim.
Create these groups (Directory → Groups) and add users to them:

| Group                   | Grafana role                    |
|-------------------------|---------------------------------|
| `Grafana Server Admins` | Admin + Grafana server admin    |
| `Grafana Admins`        | Admin                           |
| `Grafana Editors`       | Editor                          |
| *(none of them)*        | Viewer                          |

Then put the client secret (shown on the provider) into the namespace and restart Grafana. The pod
won't start until this secret exists:

```sh
kubectl -n env-group1-test create secret generic grafana-oauth \
  --from-literal=client-secret='<secret from authentik>' \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n env-group1-test rollout restart deployment grafana
```
