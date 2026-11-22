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

## Keycloak (k3s only)

`keycloak` is deployed separately from the app, into its own `keycloak` namespace
(as its own Argo CD Application, or by hand: `kubectl apply -k keycloak`). It has a
dedicated CNPG `Cluster` named `postgres` in that namespace: the operator creates the
`keycloak` database and the `postgres-app` secret Keycloak reads its credentials from, so no
secret needs to be created manually. A `wait-for-postgres` init container holds Keycloak until
`postgres-rw` accepts connections. Keycloak is exposed as a NodePort on `30081`.

### Grafana login via Keycloak

Grafana signs users in through the Keycloak `master` realm using generic OAuth
([Grafana docs](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/keycloak/)).
The settings are in `base/grafana/grafana.ini`. Replace the placeholder URLs `grafana.example.com`
and `keycloak.example.com` in that file with the real public URLs; the Grafana pod also has to be
able to reach the Keycloak URL. The local `admin` login stays enabled as a fallback.

In Keycloak (`master` realm), create a client:

- **Client ID** `grafana-oauth`, OpenID Connect, **Client authentication** on, **Standard flow** on
- **Root URL / Home URL** `https://grafana.example.com`
- **Valid redirect URIs** `https://grafana.example.com/login/generic_oauth`
- **Valid post logout redirect URIs** `https://grafana.example.com/login`
- **Web origins** `https://grafana.example.com`
- **Client roles** (Roles tab): `grafanaadmin`, `admin`, `editor`. Users with none of them get Viewer,
  and `grafanaadmin` also makes them Grafana server admin
- **Client scopes → grafana-oauth-dedicated → Add mapper → By configuration → User Client Role**:
  Client ID `grafana-oauth`, Token Claim Name `roles`, Multivalued on, Add to ID token on,
  Add to userinfo on

Client roles are used instead of realm roles because the `master` realm already has an `admin`
realm role that means Keycloak admin. Assign the roles under Users → *user* → Role mapping →
Assign role → Filter by clients.

Then put the client secret (Credentials tab) into the namespace and restart Grafana. The pod won't
start until this secret exists:

```sh
kubectl -n env-group1-test create secret generic grafana-oauth \
  --from-literal=client-secret='<secret from Keycloak>'
kubectl -n env-group1-test rollout restart deployment grafana
```
