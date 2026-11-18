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
