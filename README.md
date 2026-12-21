# Nurse Training App deployment (OpenShift)

Kustomize manifests for [It-depends-IT/nurse-training-app](https://github.com/It-depends-IT/nurse-training-app)
on the school OpenShift cluster. This is the OpenShift version of
[It-depends-IT/deployment](https://github.com/It-depends-IT/deployment) (k3s) and has the same layout.

| Component  | Kind                   | Image                                                  |
|------------|------------------------|--------------------------------------------------------|
| postgres   | CNPG Cluster (1 inst.) | `ghcr.io/cloudnative-pg/postgresql` (pinned in `postgres.yml`) |
| rabbitmq   | StatefulSet (1 inst.)  | `docker.io/library/rabbitmq` (pinned in `rabbitmq.yml`) |
| valkey     | Deployment (1 inst.)   | `docker.io/valkey/valkey` (pinned in `valkey.yml`)     |
| s3         | 2 ObjectBucketClaims   | none, the buckets are on the cluster's object storage  |
| db-manager | Job (Argo CD Sync hook)| `ghcr.io/it-depends-it/nurse-training-app-db-manager`  |
| auth       | Deployment + Service   | `ghcr.io/it-depends-it/nurse-training-app-auth`        |
| cms        | Deployment + Service   | `ghcr.io/it-depends-it/nurse-training-app-cms`         |
| courses    | Deployment + Service   | `ghcr.io/it-depends-it/nurse-training-app-courses`     |
| docs       | Deployment + Service   | `ghcr.io/it-depends-it/nurse-training-app-docs`        |
| queue-worker | Deployment           | `ghcr.io/it-depends-it/nurse-training-app-queue-worker` |
| frontend   | Deployment + Service   | `ghcr.io/it-depends-it/frontend-web` ([It-depends-IT/frontend](https://github.com/It-depends-IT/frontend)) |
| haproxy    | Deployment + Service   | `docker.io/library/haproxy` (pinned in `haproxy.yml`)  |

| Overlay            | Namespace         | URL                                                                            |
|--------------------|-------------------|--------------------------------------------------------------------------------|
| `overlays/test`    | `env-group1-test` | `https://nurse-training-app-env-group1-test.apps.inholland-minor.openshift.eu` |
| `overlays/prod`    | `env-group1-prod` | `https://nurse-training-app-env-group1-prod.apps.inholland-minor.openshift.eu` |

Each environment has a single Route (`base/haproxy/route.yml`, TLS terminated by the OpenShift router)
pointing at HAProxy, which routes by path (`base/haproxy/haproxy.cfg`): `/api/auth`, `/api/cms`,
`/api/courses` and `/api/docs` (Swagger UI) go to their service, `/cdn/` and pre-signed links to
the storage bucket go to the object storage (see [S3](#s3)), and everything else goes to `frontend`. The config is generated into a ConfigMap with a hash suffix, so editing `haproxy.cfg`
rolls the HAProxy pod automatically.

## Load balancing over the nodes

auth, cms, courses, docs, frontend and HAProxy each have a HorizontalPodAutoscaler that keeps 2
replicas and adds more when their CPU use averages over 75% of the request: up to 3 for auth, docs and
HAProxy, up to 6 for cms, courses and frontend. A `topologySpreadConstraints` entry puts the replicas
on different nodes (`DoNotSchedule`). It ignores nodes that are down or cordoned
(`nodeTaintsPolicy: Honor`), so their pods move to the other nodes. It only counts pods of the
current ReplicaSet (`matchLabelKeys: [pod-template-hash]`), so a rollout spreads too. Each has a
PodDisruptionBudget with `maxUnavailable: 1`, so a node drain evicts one replica at a time.

The OpenShift router sends requests to all HAProxy pods. HAProxy doesn't go through the app's
ClusterIP Service: kube-proxy picks a pod per TCP connection, and HAProxy reuses keep-alive
connections, so most requests would land on one pod. Each app has a second, headless Service
(`<app>-pods`) that resolves to the IPs of its ready pods. HAProxy fills up to 10 servers per backend
(3 for docs) from that name (`server-template`), re-resolves it every 10s and sends each request to the pod with
the fewest open connections (`balance leastconn`). It checks every pod over HTTP on the same path as
its readiness probe. If connecting to one fails, it retries the request on another
(`option redispatch`). docs still reaches the APIs through their normal Services.

queue-worker stays at 1 replica. RabbitMQ would split messages between several workers. But
`SendCertificate` checks `sent_at` before it mails and only sets it afterwards, so two workers
handling a duplicate message at the same time could both send the email.

## Differences from the k3s deployment

- **Route instead of Ingress**: `base/haproxy/route.yml` replaces `base/haproxy/ingress.yml`.
- **No fixed UIDs**: the `restricted-v2` SCC assigns the UID and fsGroup from the namespace's range and
  rejects pods that ask for others, so `runAsUser`, `runAsGroup` and `fsGroup` are left out. The same
  goes for the `podSecurityContext` (AppArmor) patch on the postgres Cluster.
- **Network policies**: HAProxy accepts traffic from the OpenShift router instead of Traefik in
  `kube-system`, and Prometheus is in `openshift-user-workload-monitoring`.
- **Storage**: every volume uses the `berry-storage-block` StorageClass.
- **S3**: two buckets on the cluster's object storage (`base/s3`) replace RustFS. The CDN bucket is
  made public by a bucket policy that cms sets, instead of by the RustFS setup hook.
- **Environments**: only test and prod, there is no staging.
- **Smaller**: 1 postgres instance instead of 3, and lower requests and limits, see [Quota](#quota).
  With no replica to read from, the apps don't get `DATABASE_READ_HOST` and read everything from
  `postgres-rw`, and the synchronous replication settings are left out.
- **Keycloak instead of authentik**: the platform provides the Keycloak operator, see [Keycloak](#keycloak).
- **No cluster-wide parts**: `monitoring` and `cluster-ingress` aren't deployed here. Argo CD, Prometheus
  and Grafana are provided by the platform, see [Grafana](#grafana).

## Quota

Test and prod share the quota of the `env-group1` Paas (`cluster/env-group1.yaml` in the bhr-paas
repo). Per environment at the minimum number of replicas, and with every autoscaler at its maximum:

|                    | Per environment | Both   | Both fully scaled out | Quota   |
|--------------------|-----------------|--------|-----------------------|---------|
| `requests.cpu`     | 1030m           | 2060m  | 3240m                 | 5000m   |
| `requests.memory`  | 1582Mi          | 3164Mi | 4956Mi                | 8192Mi  |
| `limits.memory`    | 3836Mi          | 7672Mi | 12024Mi               | 12288Mi |
| `requests.storage` | 3Gi             | 6Gi    | 6Gi                   | 30Gi    |

The table includes the `plugin-barman-cloud` backup sidecar that the platform adds to every postgres
pod. It isn't in these manifests and gets the namespace's default resources (150m CPU, 150Mi memory,
350Mi memory limit).

A rolling update starts the new pods before it stops the old ones, so roll out one environment at a
time. With both environments fully scaled out, `limits.memory` has no room left for that or for
db-manager: their pods are refused until the autoscalers scale back down. Don't lower the memory limit of auth or db-manager: hashing a password with argon2 takes 64 MiB.

## Prerequisites (per namespace)

The namespaces are created by the Paas operator. `ghcr-pull-secret` has to exist in each of them. The
other secrets are kept out of git too, and the pods won't start without them. `postgres-app` is
created by the CNPG operator.

```sh
for ns in env-group1-test env-group1-prod; do
  oc -n "$ns" create secret generic nurse-training-app \
    --from-literal=JWT_SECRET="$(openssl rand -base64 48)" \
    --from-literal=TURNSTILE_SECRET_KEY='<cloudflare-turnstile-secret-key>'
done
```

If `nurse-training-app` already exists with only a `JWT_SECRET`, add the Turnstile key to it:

```sh
oc -n env-group1-test patch secret nurse-training-app --type merge \
  -p '{"stringData":{"TURNSTILE_SECRET_KEY":"<cloudflare-turnstile-secret-key>"}}'
```

Postgres runs as a CloudNativePG `Cluster` named `postgres`. The operator creates the
`nurse_training` database owned by `nurse`, generates the password into the `postgres-app` secret,
and exposes the primary as the `postgres-rw` service. The apps and db-manager read their credentials
from `postgres-app`.

The Cluster has a single instance, to stay within the quota, so it has no PodDisruptionBudget
(`enablePDB: false`): with one instance that budget would block every node drain. While the pod is
restarted or moved, the apps can't reach the database.

The primary isn't always `postgres-1`. For a superuser shell on the current one:

```sh
oc -n env-group1-test exec -it \
  "$(oc -n env-group1-test get pod -l cnpg.io/cluster=postgres,cnpg.io/instanceRole=primary -o name)" \
  -- psql -U postgres
```

RabbitMQ (`base/rabbitmq`) is a single-node StatefulSet with a 1Gi volume, reachable as `rabbitmq:5672`.
cms and courses publish certificate jobs to it, and queue-worker consumes them. Its user is created on first start from the
`rabbitmq` secret, which is kept out of git and has to exist before RabbitMQ and the apps can
start. `default_user.conf` is mounted into RabbitMQ's `conf.d`, and the apps read `uri` through
`RABBITMQ_URL_FILE`. Create it per namespace, with a hex password so the URI needs no escaping:

```sh
for ns in env-group1-test env-group1-prod; do
  password="$(openssl rand -hex 32)"
  oc -n "$ns" create secret generic rabbitmq \
    --from-literal=default_user.conf="$(printf 'default_user = nurse\ndefault_pass = %s\n' "$password")" \
    --from-literal=uri="amqp://nurse:${password}@rabbitmq:5672/"
done
```

The user is only created when the volume is empty, so changing the password later means
`rabbitmqctl change_password nurse <new>` in the pod as well as updating the secret. For the
management UI, `oc -n env-group1-test port-forward rabbitmq-0 15672` and open `http://localhost:15672`.

The **RabbitMQ** dashboard in Grafana shows its health and alarms, every queue with its depth and
consumers, message and dead-letter rates, connections, and memory and disk against their alarm
levels. The per-queue panels come from a second scrape of `/metrics/detailed`. The **Nurse Training
App** dashboard has a Queue worker row: jobs waiting and in progress, failed jobs (in the `*.dead`
queues), the number of workers, their CPU, and what they call.

Valkey (`base/valkey`) is the cache shared by auth, cms, courses, queue-worker and db-manager,
reachable as `valkey:6379`. It holds API responses, checked sessions and permissions, and keeps
nothing on disk: a restart only empties the cache. While it is down the apps read everything from
postgres. Its eviction policy must stay `volatile-lru`: the apps keep the version of each kind of
data in keys without a TTL, and evicting those could make stale entries valid again. The password
comes from the `valkey` secret, which is kept out of git and has to exist before Valkey and the apps
can start: `valkey.conf` is passed to `valkey-server`, and the apps read `uri` through
`VALKEY_URL_FILE`. Create it per namespace, with a hex password so the URI needs no escaping:

```sh
for ns in env-group1-test env-group1-prod; do
  password="$(openssl rand -hex 32)"
  oc -n "$ns" create secret generic valkey \
    --from-literal=valkey.conf="requirepass ${password}" \
    --from-literal=uri="redis://:${password}@valkey:6379/0"
done
```

Valkey's metrics come from a [redis_exporter](https://github.com/oliver006/redis_exporter) sidecar
on port 9121. Its image has no shell, so an init container copies the password from `valkey.conf`
into the JSON password file the exporter reads (`REDIS_PASSWORD_FILE`, on an in-memory volume), which
keeps the secret out of its environment. A `hostAliases` entry points `valkey` at `127.0.0.1` inside
the pod, so it scrapes its own Valkey without going through the Service.

After changing the password, restart Valkey and the apps:
`oc -n env-group1-test rollout restart deploy/valkey deploy/auth deploy/cms deploy/courses deploy/queue-worker`.

### S3

Files are stored in two buckets on the cluster's object storage (NooBaa), each requested by an
`ObjectBucketClaim` (`base/s3/bucket.yml`) from the `grape-storage-object` StorageClass:

| Claim                | Holds                                | Written by   | Read by browsers through |
|----------------------|--------------------------------------|--------------|--------------------------|
| `nurse-training`     | course certificates (private)        | queue-worker | pre-signed links only: `https://<host>/<bucket>/<key>?X-Amz-Signature=...` |
| `nurse-training-cdn` | uploaded assets, like logos (public) | cms          | `https://<host>/cdn/<key>`, no token or signature |

For each claim the provisioner creates the bucket, a ConfigMap with its host and generated name, and
a Secret with its keys, all named after the claim, so there is nothing to create by hand. The pods
that use a bucket (and HAProxy, which needs the names and host) can't start until they exist. They
trust the S3 certificate through `openshift-service-ca.crt`, a ConfigMap that OpenShift puts in every
namespace.

At startup cms puts a bucket policy on the CDN bucket that lets anyone `s3:GetObject`, but not list
it (`CDN_S3_SET_PUBLIC_POLICY`). HAProxy maps `/cdn/<key>` onto the CDN bucket and sends it without
credentials, drops the query string, caches the files for 5 minutes and adds `nosniff` and a
sandboxing CSP. cms stores every file under a new key with `Cache-Control: public, max-age=31536000,
immutable`, so browsers keep them too. HAProxy only forwards requests for the storage bucket that carry
`X-Amz-Signature`, with the Host unchanged because it is part of the signature, and doesn't cache
them. The base URL of both is `PUBLIC_URL` in the `public-url` ConfigMap
(`base/nurse-training-app/kustomization.yml`), which each overlay sets to its Route host.

Deleting a claim deletes the bucket and every file in it. The claims are therefore annotated
with `Prune=false,Delete=false`, so Argo CD doesn't delete them, not even when they are removed from git.

To check that the buckets are ready (`Bound`), and that the CDN bucket is public:

```sh
oc -n env-group1-test get obc nurse-training nurse-training-cdn -o custom-columns=NAME:.metadata.name,PHASE:.status.phase
oc -n env-group1-test logs deploy/cms | grep -i cdn   # a warning means the policy couldn't be set
```

queue-worker (`base/nurse-training-app/queue-worker.yml`) takes certificate jobs from RabbitMQ,
renders the PDF with the company logo from the CDN bucket, stores it in the storage bucket and emails it. It has no HTTP server, so it has no Service
or probes. It connects to SMTP on port 587 with STARTTLS (`SMTP_PORT` and `SMTP_TLS` in the
Deployment). The server, login and sender address come from the `smtp` secret, which is kept out of
git and mounted as files (`SMTP_*_FILE`). The pod won't start until it exists. Create it per
namespace, e.g. for Gmail with an [app password](https://myaccount.google.com/apppasswords):

```sh
for ns in env-group1-test env-group1-prod; do
  oc -n "$ns" create secret generic smtp \
    --from-literal=host=smtp.gmail.com \
    --from-literal=username='<account>@gmail.com' \
    --from-literal=password='<app password>' \
    --from-literal=from='Nurse Training <<account>@gmail.com>' \
    --dry-run=client -o yaml | oc apply -f -
done
```

Changing it needs a restart of queue-worker.

## Startup order

Argo CD syncs in waves and waits for each wave to be healthy before starting the next:

1. `postgres` CNPG Cluster, `rabbitmq` StatefulSet, `valkey` and the `nurse-training` and `nurse-training-cdn` ObjectBucketClaims (wave -2)
2. `db-manager` Job (wave -1, Sync hook), which runs the schema migrations and has to complete
3. everything else (wave 0)

If db-manager fails, the sync stops and the apps keep running their previous version, so new
code never starts against a schema that hasn't been migrated. On top of that, `base/postgres/wait-for-postgres.yml`
is patched into auth, cms, courses, queue-worker and db-manager as an init container. It blocks each pod until
`postgres-rw` accepts connections, which also covers pod restarts outside of a sync. Its image is
copied from the Cluster's `imageName`.

## Keycloak

`keycloak/` runs one Keycloak in `env-group1-sso`, separate from test and prod, at
`https://keycloak-env-group1.apps.inholland-minor.openshift.eu`. It follows the
[Keycloak workshop](https://github.com/InHolland-Cloud-Minor-2627/workshop/blob/main/keycloak.md).
The namespace, its own quota and the Keycloak operator come from the `sso` capability of the Paas.

- `postgres.yml`: the `sso-pgdb` CNPG Cluster (1 instance) with the `keycloak` database. The CNPG
  operator generates the login into the `sso-pgdb-app` secret. It syncs first (wave -1).
- `keycloak.yml`: the `keycloak-env-group1` Keycloak, which reads that secret. The operator creates the
  pod, the Service and the Ingress, and OpenShift turns the Ingress into a Route.

There are no secrets to create by hand. The operator generates the first admin login:

```sh
oc -n env-group1-sso extract secret/keycloak-env-group1-initial-admin --to=-
```

That account is meant to be temporary: create your own admin user with it, then delete it. Realms,
clients and users are managed in Keycloak, not in this repo, and the app doesn't use Keycloak yet.

## Grafana

Grafana runs in `env-group1-grafana`, at
`https://grafana-route-env-group1-grafana.apps.inholland-minor.openshift.eu` (log in with GitHub). The
`grafana` capability of the Paas creates it, including the `env-group1-prometheus` datasource, as
described in the [Grafana workshop](https://github.com/InHolland-Cloud-Minor-2627/workshop/blob/main/grafana.md).
This repo adds:

- `base/pod-monitors`: lets OpenShift's Prometheus scrape postgres, HAProxy, RabbitMQ (port 15692,
  `/metrics` and per queue `/metrics/detailed`), Valkey (port 9121) and the Go services auth, cms, courses and queue-worker (port 9464, which is in no Service) in
  test and prod. The network policies only let `openshift-user-workload-monitoring` reach those ports.
- `grafana/`: the CloudNativePG, HAProxy, Nurse Training App, RabbitMQ and Valkey dashboards from the k3s
  deployment, limited to the `env-group1-*` namespaces and using the `env-group1-prometheus`
  datasource. The other k3s dashboards need Loki or cover the whole cluster. The k3s README describes
  the rows of the Nurse Training App dashboard. Its "pods reading from the primary" panel stays empty
  here, because the apps have no read replica.

The operator puts the dashboards in Grafana and overwrites changes made there, so edit them in
`grafana/dashboards`.

The Paas datasource sets the scrape interval to 5s, but everything is scraped every 30s. Grafana
then makes `$__rate_interval` too short for `rate()` and `increase()` to find two samples, and the
panel stays empty. Every panel that uses `$__rate_interval` therefore has a minimum interval of `1m`
(`interval` on the panel in `cnpg.json`, `queryOptions.interval` in `haproxy.json`). Give new panels
the same.

### Alerts

`grafana/alerting/` has the alert rules of the k3s deployment as Grafana operator resources. Grafana
evaluates them every minute for test and prod, and sends them to Discord:

| Rule                                | Severity           | Fires when                                                   |
|-------------------------------------|--------------------|--------------------------------------------------------------|
| Pod restarted                       | warning            | a container restarted in the last 10m                        |
| Pod crash looping                   | critical           | a container is in `CrashLoopBackOff` for 2m                  |
| Autoscaler scaled up                | info               | an HPA wants more replicas than its minimum                  |
| Autoscaler scaled up for 15 minutes | warning            | the same thing for 15m                                       |
| Autoscaler at max replicas          | critical           | an HPA wants its maximum for 5m                              |
| High 5xx rate / Very high 5xx rate  | warning / critical | more than 5% for 5m / 25% for 2m of an HAProxy backend's responses are 5xx, and more than 0.1 per second |

The k3s node rules are left out because the platform manages the nodes, and the rule for a promoted
postgres replica because there is only one instance. `policy.yml` replaces Grafana's whole
notification policy tree. The k3s README describes the messages.

The webhook URL is kept out of git, in the `grafana-discord` secret. The contact point isn't created
until it exists:

```sh
oc -n env-group1-grafana create secret generic grafana-discord \
  --from-literal=webhook-url='https://discord.com/api/webhooks/<id>/<token>'
```

## Argo CD

The Applications are in [It-depends-IT/argocd-openshift](https://github.com/It-depends-IT/argocd-openshift),
including the ones for Keycloak (`keycloak.yml`) and Grafana (`grafana.yml`).

Each environment needs its own Application, with its own name, in the `env-group1-argocd` namespace.
For prod:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nurse-training-app-prod
  namespace: env-group1-argocd
spec:
  destination:
    server: https://kubernetes.default.svc
    namespace: env-group1-prod
  project: paas-env-group1
  source:
    path: overlays/prod
    repoURL: https://github.com/It-depends-IT/deployment-openshift.git
    targetRevision: main
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Don't use `CreateNamespace=true` as on k3s: the namespaces belong to the Paas operator.

## Updating images

The app images are pinned by tag and digest in the `images:` list of `overlays/<env>/kustomization.yml`:
`develop` for test and `latest` for prod. Argo CD Image Updater only runs on the k3s cluster and only writes to the
`deployment` repo, so nothing updates them here automatically. To take over the versions that run on
k3s, with an up-to-date checkout of `deployment` next to this repo:

```sh
for env in test prod; do
  yq -i ".images = load(\"../deployment/overlays/$env/kustomization.yml\").images" "overlays/$env/kustomization.yml"
done
```

Don't replace the digests with only a tag. A restarted pod would then pull newer code without
db-manager having run its migrations. Postgres is pinned separately via `imageName` in
`base/postgres/postgres.yml`.

## Rendering

```sh
oc kustomize overlays/test
```

## Security scanning

`.github/workflows/checkov.yml` scans the manifests with [checkov](https://www.checkov.io/) on every
push to `main` and every PR, with one job per overlay. Any finding fails that job and is listed in its
job summary. `CKV_K8S_40` (run as a high UID) is skipped, because OpenShift assigns the UID.

All workloads run as non-root with a read-only root filesystem, no capabilities, the `RuntimeDefault`
seccomp profile and no service account token, and have a NetworkPolicy (`base/network-policies`) that
restricts ingress. Postgres is managed by the CNPG operator and has no NetworkPolicy. Secrets are
mounted as files, not passed as environment variables.

To run the same scan locally:

```sh
mkdir -p rendered
for env in test prod; do
  oc kustomize "overlays/$env" > "rendered/$env.yml"
done
docker run --rm -v "$PWD:/repo:z" -w /repo --entrypoint checkov ghcr.io/bridgecrewio/checkov:3.4.11 \
  -d rendered --framework kubernetes --skip-check CKV_K8S_40 --compact --quiet
rm -r rendered
```
