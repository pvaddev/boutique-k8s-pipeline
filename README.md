# E-Commerce DevOps Learning Project

This repo starts from **only the source code** of Google's
[Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)
(12 polyglot microservices, Apache 2.0 licensed — see `LICENSE-upstream`).
Everything else — Dockerfiles, Kubernetes manifests, Helm chart, Terraform,
Skaffold/Cloud Build config, Istio manifests — has been deliberately removed.
The goal of this project is to rebuild all of that DevOps tooling from
scratch as a hands-on learning exercise: containers, infrastructure as code,
CI, Kubernetes manifests, GitOps delivery, and the platform layers on top.

## Contents

- [Current status](#current-status)
- [The application](#the-application)
- [Configuration reference](#configuration-reference)
- [Target architecture](#target-architecture)
- [Repo layout](#repo-layout)
- [Getting started](#getting-started)
- [Containerization conventions](#containerization-conventions)
- [Roadmap](#roadmap)
- [Further reading](#further-reading)
- [License and attribution](#license-and-attribution)

## Current status

Phase 1 (Containerize) is done: the whole shop runs locally with
`docker compose`. Next up is **Phase 2 (Infra as Code)**. Most directories
outside `src/` are placeholders that describe what will be built there.

| Phase | Topic | State |
|---|---|---|
| 0 | Repo hygiene | Done — source only, upstream tooling removed |
| 1 | Containerize | Done — 11 of 12 services have a Dockerfile (`cartservice`, `adservice`, `checkoutservice`, `currencyservice`, `emailservice`, `frontend`, `loadgenerator`, `paymentservice`, `productcatalogservice`, `recommendationservice`, `shippingservice`); `shoppingassistantservice` is out of scope; `compose.yaml` runs the whole shop plus Redis |
| 2 | Infra as Code | Not started — `infra/kubeadm-dev` and `infra/eks-prod` contain only a README |
| 3 | CI | Starter only — `.github/workflows/hello-ci.yml` checks out the repo and lists `src/` |
| 4 | Kubernetes manifests | Not started — `k8s/base` and `k8s/overlays/*` contain only a README |
| 5 | GitOps CD | Not started — `gitops/argocd` contains only a README |
| 6–9 | Mesh, observability, policy, progressive delivery | Not started |

## The application

Online Boutique is a demo web shop: users browse a product catalog, add items
to a cart, and check out. It is split into small services written in five
languages that talk to each other over gRPC, which makes it a realistic
subject for practising multi-service builds and deployments.

### Services

| Service | Language / runtime | Protocol | Default port | What it does |
|---|---|---|---|---|
| `frontend` | Go 1.25 | HTTP | 8080 | Serves the website and calls every backend service. Health endpoint: `/_healthz` |
| `cartservice` | C# / .NET 10 | gRPC | 7070 (set in its Dockerfile) | Stores and retrieves a user's cart, in Redis or in memory |
| `productcatalogservice` | Go 1.25 | gRPC | 3550 (set in its Dockerfile) | Lists, fetches, and searches products from `products.json` |
| `currencyservice` | Node.js 24 | gRPC | none in the source — `PORT` is required; its Dockerfile sets 7000 | Converts money between currencies using a static rates file |
| `paymentservice` | Node.js 24 | gRPC | none in the source — `PORT` is required; its Dockerfile sets 50051 | Mock-charges a credit card and returns a transaction ID |
| `shippingservice` | Go 1.25 | gRPC | 50051 (set in its Dockerfile) | Returns a shipping quote and a mock tracking ID |
| `emailservice` | Python 3.11 | gRPC | 8080 | Sends an order confirmation (runs in dummy mode: it only logs) |
| `checkoutservice` | Go 1.25 | gRPC | 5050 | Orchestrates an order: cart, pricing, payment, shipping, email |
| `recommendationservice` | Python 3.11 | gRPC | 8080 (set in its Dockerfile) | Suggests other products based on what is in the cart |
| `adservice` | Java 21 (Gradle 8) | gRPC | 9555 | Returns text ads matched to context keywords |
| `loadgenerator` | Python 3.11 (Locust) | HTTP client | — | Simulates shoppers hitting the frontend |
| `shoppingassistantservice` | Python (Flask) | HTTP | 8080 | AI shopping assistant; needs Google Cloud (see below) |

### How the services call each other

```mermaid
graph LR
  user([Browser]) --> frontend
  loadgenerator --> frontend

  frontend --> adservice
  frontend --> cartservice
  frontend --> checkoutservice
  frontend --> currencyservice
  frontend --> productcatalogservice
  frontend --> recommendationservice
  frontend --> shippingservice
  frontend -.optional.-> shoppingassistantservice

  checkoutservice --> cartservice
  checkoutservice --> currencyservice
  checkoutservice --> emailservice
  checkoutservice --> paymentservice
  checkoutservice --> productcatalogservice
  checkoutservice --> shippingservice

  recommendationservice --> productcatalogservice
  cartservice --> redis[(Redis)]
```

Only `frontend` needs to be reachable from outside the cluster. Everything
else is internal.

### Things worth knowing before deploying it

- **One shared contract.** `protos/demo.proto` defines every gRPC service and
  message. Each service keeps its own generated or copied stubs, and a
  `genproto.sh` script to regenerate them.
- **Health checks.** Every gRPC service implements the standard gRPC health
  protocol (`protos/grpc/health/v1/health.proto`), so Kubernetes can use gRPC
  probes. The frontend exposes `/_healthz` over HTTP instead.
- **Cart storage.** `cartservice` picks its store at startup: Redis if
  `REDIS_ADDR` is set, otherwise Spanner or AlloyDB if those are configured,
  otherwise an in-memory store. In-memory is fine for a first run, but carts
  are lost on restart and are not shared between replicas.
- **Google Cloud defaults.** The source was written for GCP. Several services
  turn on Cloud Profiler or tracing unless told not to — set
  `DISABLE_PROFILER=1` (and `DISABLE_TRACING=1` / `DISABLE_STATS=1` for
  `shippingservice` and `adservice`) when running anywhere else.
- **Shopping assistant.** `shoppingassistantservice` requires AlloyDB, Secret
  Manager, and Gemini on Google Cloud, so it is out of scope for the AWS
  target. The frontend only uses it when `ENABLE_ASSISTANT=true`, but it still
  refuses to start unless `SHOPPING_ASSISTANT_SERVICE_ADDR` is set to some
  value.
- **Built-in fault injection.** `productcatalogservice` accepts
  `EXTRA_LATENCY` (for example `5.5s`) and can be switched into a slow
  reload-on-every-request mode with `kill -USR1` / `-USR2`. This is useful
  later for testing dashboards, alerts, and canary analysis.

## Configuration reference

Services are configured through environment variables. "Required" means the
process exits at startup without it. Addresses are `host:port`.

| Service | Required | Optional |
|---|---|---|
| `frontend` | `PRODUCT_CATALOG_SERVICE_ADDR`, `CURRENCY_SERVICE_ADDR`, `CART_SERVICE_ADDR`, `RECOMMENDATION_SERVICE_ADDR`, `CHECKOUT_SERVICE_ADDR`, `SHIPPING_SERVICE_ADDR`, `AD_SERVICE_ADDR`, `SHOPPING_ASSISTANT_SERVICE_ADDR` | `PORT`, `LISTEN_ADDR`, `BASE_URL`, `ENABLE_ASSISTANT`, `ENABLE_TRACING`, `ENABLE_PROFILER`, `ENV_PLATFORM`, `FRONTEND_MESSAGE`, `BANNER_COLOR`, `CYMBAL_BRANDING`, `ENABLE_SINGLE_SHARED_SESSION`, `PACKAGING_SERVICE_URL` |
| `checkoutservice` | `SHIPPING_SERVICE_ADDR`, `PRODUCT_CATALOG_SERVICE_ADDR`, `CART_SERVICE_ADDR`, `CURRENCY_SERVICE_ADDR`, `EMAIL_SERVICE_ADDR`, `PAYMENT_SERVICE_ADDR` | `PORT`, `ENABLE_TRACING`, `ENABLE_PROFILER` |
| `recommendationservice` | `PRODUCT_CATALOG_SERVICE_ADDR` | `PORT`, `ENABLE_TRACING`, `DISABLE_PROFILER` |
| `currencyservice` | `PORT` | `ENABLE_TRACING`, `DISABLE_PROFILER`, `OTEL_SERVICE_NAME` |
| `paymentservice` | `PORT` | `ENABLE_TRACING`, `DISABLE_PROFILER`, `OTEL_SERVICE_NAME` |
| `cartservice` | — | `REDIS_ADDR`, `SPANNER_PROJECT`, `SPANNER_CONNECTION_STRING`, `ALLOYDB_PRIMARY_IP` |
| `productcatalogservice` | — | `PORT`, `EXTRA_LATENCY`, `ENABLE_TRACING`, `DISABLE_PROFILER`, AlloyDB settings |
| `shippingservice` | — | `PORT`, `DISABLE_TRACING`, `DISABLE_PROFILER`, `DISABLE_STATS` |
| `emailservice` | — | `PORT`, `ENABLE_TRACING`, `DISABLE_PROFILER` |
| `adservice` | — | `PORT`, `DISABLE_TRACING`, `DISABLE_STATS` |
| `loadgenerator` | — (but without `LOCUST_HOST` it only logs errors and sends no traffic) | `LOCUST_HOST`, `LOCUST_USERS`, `LOCUST_SPAWN_RATE`, `LOCUST_HEADLESS`, `LOCUST_RUN_TIME`, and any other Locust option as `LOCUST_*` |
| `shoppingassistantservice` | `PROJECT_ID`, `REGION`, `ALLOYDB_DATABASE_NAME`, `ALLOYDB_TABLE_NAME`, `ALLOYDB_CLUSTER_NAME`, `ALLOYDB_INSTANCE_NAME`, `ALLOYDB_SECRET_NAME` | — |

Tracing: when `ENABLE_TRACING=1`, services export OpenTelemetry spans to
`COLLECTOR_SERVICE_ADDR`. The Go and Node services have no default for that
address; the Python services fall back to `localhost:4317`.

## Target architecture

This is where the project is heading, not what exists today.

| Environment | Cluster | Purpose |
|---|---|---|
| `dev` | Self-managed `kubeadm` cluster (local/on-prem) | Fast iteration, cheap, full control over the control plane |
| `prod` | AWS EKS | Managed control plane, IAM integration, realistic cloud patterns |

Both environments are driven by the same GitOps source of truth (`gitops/`),
just pointed at different clusters/contexts.

Planned delivery flow:

1. A change is pushed or opened as a pull request.
2. GitHub Actions runs only for the services whose paths changed: lint, unit
   test, build the image, scan it with Trivy, push it, sign it with cosign.
3. Images go to GHCR or a local registry for `dev`, and to ECR for `prod`.
4. Kustomize manifests in `k8s/base` are patched per environment by
   `k8s/overlays/dev` and `k8s/overlays/prod`.
5. ArgoCD watches this repo and syncs each cluster to its overlay. Merging is
   the only way to change cluster state.

## Repo layout

```
src/                   Application source from upstream, plus the Dockerfiles written here
  adservice/Dockerfile          Java service image
  cartservice/src/Dockerfile    .NET service image (build context is cartservice/src)
  checkoutservice/Dockerfile    Go service image
  currencyservice/Dockerfile    Node.js service image
  emailservice/Dockerfile       Python service image
  frontend/Dockerfile           Go web frontend image (binary plus templates/ and static/)
  loadgenerator/Dockerfile      Python Locust image (headless traffic generator)
  paymentservice/Dockerfile     Node.js service image
  productcatalogservice/Dockerfile  Go service image (binary plus products.json)
  recommendationservice/Dockerfile  Python service image
  shippingservice/Dockerfile    Go service image
protos/                gRPC service definitions (needed to build src/*)
compose.yaml           Runs the whole shop locally (11 services + Redis; loadgenerator opt-in)
infra/
  kubeadm-dev/         Scripts/Ansible to stand up the dev cluster with kubeadm   (planned)
  eks-prod/            Terraform for the AWS EKS prod cluster                     (planned)
k8s/
  base/                Kustomize base manifests (shared across envs)              (planned)
  overlays/dev/        Dev-specific patches (1 replica, relaxed limits, etc.)     (planned)
  overlays/prod/       Prod-specific patches (HPA, PodDisruptionBudgets, etc.)    (planned)
gitops/
  argocd/              ArgoCD Application / AppProject manifests                  (planned)
.github/workflows/     CI pipelines (see docs/github-actions-basics.md)           (starter only)
docs/                  Learning notes and the phase-by-phase roadmap
LICENSE-upstream       Apache 2.0 license of the original application source
```

## Getting started

You need Docker (or Podman) to build the images. Language toolchains are only
needed if you want to run tests or a service outside a container.

### Build and run the existing images

`cartservice` — note that the build context is `src/cartservice/src`, where
the `.csproj` lives, not the service root:

```sh
docker build -t cartservice:dev src/cartservice/src
docker run --rm -p 7070:7070 cartservice:dev
```

With no `REDIS_ADDR` it starts with the in-memory cart store. To use Redis,
add `-e REDIS_ADDR=<host>:6379`.

`adservice`:

```sh
docker build -t adservice:dev src/adservice
docker run --rm -p 9555:9555 -e DISABLE_STATS=1 -e DISABLE_TRACING=1 adservice:dev
```

`checkoutservice` — it exits at startup unless all six backend addresses are
set. It only connects when an order is placed, so placeholders are enough to
start it on its own:

```sh
docker build -t checkoutservice:dev src/checkoutservice
docker run --rm -p 5050:5050 \
  -e SHIPPING_SERVICE_ADDR=localhost:1 -e PRODUCT_CATALOG_SERVICE_ADDR=localhost:1 \
  -e CART_SERVICE_ADDR=localhost:1 -e CURRENCY_SERVICE_ADDR=localhost:1 \
  -e EMAIL_SERVICE_ADDR=localhost:1 -e PAYMENT_SERVICE_ADDR=localhost:1 \
  checkoutservice:dev
```

`currencyservice` — the image sets `PORT=7000` and `DISABLE_PROFILER=1`:

```sh
docker build -t currencyservice:dev src/currencyservice
docker run --rm -p 7000:7000 currencyservice:dev
```

`emailservice` — the image sets `PORT=8080` and `DISABLE_PROFILER=1`. It runs
in dummy mode: a request is logged, no email is sent:

```sh
docker build -t emailservice:dev src/emailservice
docker run --rm -p 8080:8080 emailservice:dev
```

All of these speak gRPC only, so a browser will not show anything. Check
them with [`grpcurl`](https://github.com/fullstorydev/grpcurl) against the
shared protos:

```sh
# health check, works for every gRPC service (change the port)
grpcurl -plaintext -import-path protos -proto grpc/health/v1/health.proto \
  localhost:5050 grpc.health.v1.Health/Check

grpcurl -plaintext -import-path protos -proto demo.proto \
  -d '{"context_keys": ["clothing"]}' localhost:9555 hipstershop.AdService/GetAds

grpcurl -plaintext -import-path protos -proto demo.proto \
  -d '{"from": {"currency_code": "USD", "units": 10}, "to_code": "EUR"}' \
  localhost:7000 hipstershop.CurrencyService/Convert

grpcurl -plaintext -import-path protos -proto demo.proto \
  -d '{"email": "someone@example.com", "order": {"order_id": "1"}}' \
  localhost:8080 hipstershop.EmailService/SendOrderConfirmation
```

`frontend` — the only HTTP service. It exits at startup unless all eight
backend addresses are set. They are deployment config, so the image only sets
`PORT=8080`. Connections are made on the first request, so placeholders are
enough to start it:

```sh
docker build -t frontend:dev src/frontend
docker run --rm -p 8080:8080 \
  -e PRODUCT_CATALOG_SERVICE_ADDR=localhost:1 -e CURRENCY_SERVICE_ADDR=localhost:1 \
  -e CART_SERVICE_ADDR=localhost:1 -e RECOMMENDATION_SERVICE_ADDR=localhost:1 \
  -e CHECKOUT_SERVICE_ADDR=localhost:1 -e SHIPPING_SERVICE_ADDR=localhost:1 \
  -e AD_SERVICE_ADDR=localhost:1 -e SHOPPING_ASSISTANT_SERVICE_ADDR=localhost:1 \
  frontend:dev

curl localhost:8080/_healthz                          # ok
curl -I localhost:8080/static/styles/styles.css      # 200: static files are in the image
```

Without the backends, `/` returns the shop's error page (HTTP 500). Off GCP it
also logs a few `Failed to fetch ...` errors at startup while looking up
cluster details from the GCP metadata server; they are harmless.

`loadgenerator` — runs Locust headless with 10 users (spawned 1 per second)
until stopped. The target is deployment config, so the image does not set it;
pass `LOCUST_HOST`. Against a dead address it prints a table of
`ConnectionRefusedError`s, which is enough to check the image:

```sh
docker build -t loadgenerator:dev src/loadgenerator
docker run --rm -e LOCUST_HOST=http://localhost:1 -e LOCUST_RUN_TIME=5s loadgenerator:dev

# against a frontend running on the host
docker run --rm --network host -e LOCUST_HOST=http://localhost:8080 loadgenerator:dev
```

`productcatalogservice` — the image sets `PORT=3550` and `DISABLE_PROFILER=1`
(its profiler is on unless that variable is set). It serves the catalog from
`products.json`, copied next to the binary. Fault injection for later phases:

```sh
docker build -t productcatalogservice:dev src/productcatalogservice
docker run --rm --name pcs -p 3550:3550 productcatalogservice:dev

grpcurl -plaintext -import-path protos -proto demo.proto \
  localhost:3550 hipstershop.ProductCatalogService/ListProducts

docker run --rm -p 3550:3550 -e EXTRA_LATENCY=2s productcatalogservice:dev  # every response ~2s slower
docker kill --signal SIGUSR1 pcs    # re-read products.json on every request (slow mode)
docker kill --signal SIGUSR2 pcs    # back to normal
```

`shippingservice` — the image sets `PORT=50051` and `DISABLE_PROFILER`,
`DISABLE_TRACING`, `DISABLE_STATS` to `1`. Only the profiler switch has an
effect; tracing and stats are unimplemented stubs, and the other two just keep
the startup logs accurate. It registers gRPC reflection, so `grpcurl` needs no
proto files:

```sh
docker build -t shippingservice:dev src/shippingservice
docker run --rm -p 50051:50051 shippingservice:dev

grpcurl -plaintext localhost:50051 list
grpcurl -plaintext -d '{"address": {"street_address": "1 Main St", "city": "Springfield", "state": "IL"}}' \
  localhost:50051 hipstershop.ShippingService/ShipOrder
```

`recommendationservice` — the image sets `PORT=8080` and `DISABLE_PROFILER=1`.
It exits at startup without `PRODUCT_CATALOG_SERVICE_ADDR`, and every
`ListRecommendations` call fetches the catalog from `productcatalogservice`, so
a real test runs both on a shared Docker network, where containers reach each
other by name:

```sh
docker build -t recommendationservice:dev src/recommendationservice
docker network create boutique
docker run -d --rm --name productcatalogservice --network boutique productcatalogservice:dev
docker run -d --rm --name rec --network boutique -p 8080:8080 \
  -e PRODUCT_CATALOG_SERVICE_ADDR=productcatalogservice:3550 recommendationservice:dev

grpcurl -plaintext -import-path protos -proto demo.proto \
  -d '{"user_id": "u1", "product_ids": ["OLJCESPC7Z"]}' \
  localhost:8080 hipstershop.RecommendationService/ListRecommendations

docker stop rec productcatalogservice && docker network rm boutique
```

### Run the unit tests

```sh
# Go services
(cd src/frontend && go test ./...)
(cd src/checkoutservice && go test ./...)
(cd src/productcatalogservice && go test ./...)
(cd src/shippingservice && go test ./...)

# .NET
dotnet test src/cartservice/tests/cartservice.tests.csproj
```

The Java, Node.js, and Python services ship without unit tests.

### Running the whole shop

`compose.yaml` builds every image and wires the services together on one
Docker network, using the addresses from the
[configuration reference](#configuration-reference):

```sh
docker compose up --build -d          # build and start the shop
docker compose ps                     # every service should be running
curl localhost:8080/_healthz          # frontend health
# open http://localhost:8080 and place an order: checkout touches every backend

docker compose --profile loadgen up -d    # also start the Locust load generator
docker compose logs -f <service>          # follow one service's logs
docker compose down                       # stop and remove everything
```

Only the frontend is published to the host (port 8080). Services reach each
other by compose service name (`productcatalogservice:3550`, `redis:6379`, …).
`cartservice` uses the `redis` service, pinned by digest like the base
images; drop `REDIS_ADDR` to fall back to the in-memory cart. The
`loadgenerator` sits behind the `loadgen` profile, so a plain `up` does not
start it. `SHOPPING_ASSISTANT_SERVICE_ADDR` is set to a placeholder only
because the frontend refuses to start with it empty. An optional
`x-hardening` block (read-only filesystem, all capabilities dropped,
`no-new-privileges`) is defined in the file and currently applied only to
`checkoutservice`.

## Containerization conventions

The eleven existing Dockerfiles set the pattern for the rest:

- **Multi-stage builds** — a build stage with the SDK or compiler, and a
  smaller runtime stage that carries only the output: `aspnet` and `jre` for
  .NET and Java, distroless for Go (`static-debian12`), Node.js
  (`nodejs24-debian12`) and Python (`python3-debian12`).
- **Base images pinned by digest** — `image:tag@sha256:...`, using the digest
  of the multi-platform index (the top `Digest:` line of
  `docker buildx imagetools inspect <image>:<tag>`).
- **Dependencies before source** — the dependency manifest (`cartservice.csproj`,
  `build.gradle`, `go.mod` + `go.sum`, `package.json` + `package-lock.json`,
  `requirements.txt`)
  is copied and restored first, so that layer stays cached until dependencies
  actually change.
- **Non-root numeric user** — `USER 10001`, `USER 65532` on distroless, or
  `$APP_UID` on the .NET image.
- **A `.dockerignore` per service** — keeps build output, `node_modules/`, and
  editor files out of the build context.
- **Port declared in the image** — `EXPOSE` plus the matching env var
  (`ASPNETCORE_URLS`, `PORT`).

One deviation: `currencyservice` installs with `npm ci --ignore-scripts`. Its
locked `pprof` 4.0.0 native module (used only by Google Cloud Profiler) does
not compile on Node 24, so the build is skipped and the image sets
`DISABLE_PROFILER=1`. Unsetting that variable makes the container crash at
startup.

Python: `emailservice` and `recommendationservice` install with `pip install --target=/app/deps` and the
runtime stage sets `PYTHONPATH=/app/deps`, because a virtualenv does not
survive the copy into distroless (Python lives at a different path there).
Both stages must use the same Python minor version — 3.11, the one distroless
Debian 12 ships — since `grpcio` and `markupsafe` are compiled per version.

Runtime files: `frontend` and `emailservice` read `templates/` (and the
frontend also `static/`) by paths relative to the working directory, so those
folders are copied next to the program and `WORKDIR` points there. A missing
`templates/` crashes at startup; a missing `static/` only shows up as an
unstyled page.

Configuration without a shell: distroless cannot expand `$VARS` in `CMD`, so
`loadgenerator` runs `CMD ["-m", "locust"]` and is configured entirely through
the `LOCUST_*` environment variables that Locust reads itself. The image sets
`LOCUST_HEADLESS=true` and default user counts; `LOCUST_HOST` comes from the
deployment.

Signals: `productcatalogservice` switches its slow reload mode on `SIGUSR1` and
`SIGUSR2`, so its `ENTRYPOINT` is exec form and the binary runs as PID 1 —
`docker kill --signal` reaches it directly. The same applies to every image:
with a shell in between, `docker stop` (and Kubernetes pod shutdown) would
send SIGTERM to the shell instead of the service.

tini in the Python and Node images: a program running as PID 1 ignores any
signal it has not installed a handler for. Go and Locust install a SIGTERM
handler; plain Python and Node scripts do not, so `docker stop` waited the full
10 seconds and then sent SIGKILL (exit code 137) — in Kubernetes that would be
30 seconds per pod on every rollout. `currencyservice`, `emailservice` and
`recommendationservice` therefore run under [tini](https://github.com/krallin/tini):
the build stage installs Debian's `tini` package, the runtime stage copies
`/usr/bin/tini-static` (no library dependencies) to `/tini`, and

```dockerfile
ENTRYPOINT ["/tini", "--", "/usr/bin/python3"]   # "/nodejs/bin/node" for Node
CMD ["recommendation_server.py"]
```

tini is PID 1 and forwards signals, and the interpreter runs as an ordinary
child that SIGTERM terminates — `docker stop` now takes ~0.3 s (exit code 143).
It does not make the shutdown graceful: in-flight requests are cut off, which
the Kubernetes manifests will handle with a `preStop` delay.

## Roadmap

Full detail is in [`docs/phases.md`](docs/phases.md).

| Phase | Goal |
|---|---|
| 0 — Repo hygiene | Source code only, upstream license kept for attribution |
| 1 — Containerize | A Dockerfile and `.dockerignore` per service, plus a compose file to run the app locally |
| 2 — Infra as Code | `kubeadm` bootstrap scripts for dev; Terraform for VPC, EKS, IRSA, and ECR for prod |
| 3 — CI | Path-filtered GitHub Actions: lint, test, build, Trivy scan, push, cosign sign |
| 4 — Kubernetes manifests | Kustomize base with Deployment, Service, ServiceAccount, and resources; dev and prod overlays |
| 5 — GitOps CD | ArgoCD with one root Application per environment; no manual `kubectl apply` |
| 6 — Service mesh | Istio mTLS, ingress Gateway, traffic splitting |
| 7 — Observability | kube-prometheus-stack, Loki, Tempo, and an OpenTelemetry collector |
| 8 — Secrets and policy | External Secrets Operator; Kyverno or Gatekeeper admission policies |
| 9 — Progressive delivery | Argo Rollouts canary/blue-green gated on Prometheus metrics |

## Further reading

- [`docs/phases.md`](docs/phases.md) — the roadmap in detail
- [`docs/github-actions-basics.md`](docs/github-actions-basics.md) — GitHub
  Actions concepts, path filtering, and OIDC authentication to AWS
- [`infra/kubeadm-dev/README.md`](infra/kubeadm-dev/README.md) and
  [`infra/eks-prod/README.md`](infra/eks-prod/README.md) — planned cluster
  provisioning
- [`k8s/base/README.md`](k8s/base/README.md) and
  [`gitops/argocd/README.md`](gitops/argocd/README.md) — planned manifest and
  GitOps structure
- Per-service notes in `src/<service>/README.md` where upstream provided one.
  Check each service's build file (`go.mod`, `build.gradle`, `package.json`,
  `*.csproj`, `requirements.txt`) for its language and runtime before writing
  its Dockerfile.

## License and attribution

The application source under `src/` and `protos/` comes from Google's
[Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)
and is licensed under Apache 2.0; the original license is preserved in
[`LICENSE-upstream`](LICENSE-upstream). The DevOps tooling in this repo is
written from scratch for learning purposes.
