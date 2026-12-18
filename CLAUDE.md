# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A DevOps learning project. `src/` and `protos/` are the unmodified application source of Google's Online Boutique (12 polyglot gRPC microservices, Apache 2.0 — `LICENSE-upstream`). All upstream DevOps tooling (Dockerfiles, k8s manifests, Helm, Terraform, Skaffold, Istio) was deliberately deleted; the point of the project is to author that tooling from scratch, phase by phase.

Consequences for how to work here:

- The deliverable is the tooling (Dockerfiles, compose, Terraform, workflows, Kustomize, ArgoCD), not application changes. Avoid editing the upstream source under `src/` unless a build genuinely requires it.
- Do not copy or restore the upstream Dockerfiles/manifests — they are written here by hand on purpose.
- `docs/phases.md` is the roadmap and the spec for each phase's requirements. The README's "Current status" table tracks progress; update it when a phase item lands (e.g. the Dockerfile count).
- `infra/`, `k8s/`, and `gitops/` currently hold only placeholder READMEs describing what is planned there.

## Current state

Phase 1 (Containerize) is done; Phase 2 (Infra as Code) is next. Dockerfiles exist for `cartservice`, `adservice`, `checkoutservice`, `currencyservice`, `emailservice`, `frontend`, `loadgenerator`, `paymentservice`, `productcatalogservice`, `recommendationservice`, and `shippingservice` (`shoppingassistantservice` is out of scope), and `compose.yaml` at the repo root runs the whole shop locally.

`.github/workflows/hello-ci.yml` is a starter that only lists `src/`. It runs on pushes to `master`, on PRs, and on manual dispatch.

## Commands

Build and run the existing images:

```sh
# cartservice — build context is src/cartservice/src (where the .csproj is), not the service root
docker build -t cartservice:dev src/cartservice/src
docker run --rm -p 7070:7070 cartservice:dev            # add -e REDIS_ADDR=<host>:6379 for Redis

docker build -t adservice:dev src/adservice
docker run --rm -p 9555:9555 -e DISABLE_STATS=1 -e DISABLE_TRACING=1 adservice:dev

# checkoutservice — needs all six *_SERVICE_ADDR vars; placeholders (localhost:1) are enough to start it
docker build -t checkoutservice:dev src/checkoutservice

# currencyservice — image sets PORT=7000 and DISABLE_PROFILER=1
docker build -t currencyservice:dev src/currencyservice
docker run --rm -p 7000:7000 currencyservice:dev

# paymentservice — image sets PORT=50051 and DISABLE_PROFILER=1; mock Charge returns a transaction ID
docker build -t paymentservice:dev src/paymentservice
docker run --rm -p 50051:50051 paymentservice:dev

# emailservice — image sets PORT=8080 and DISABLE_PROFILER=1; dummy mode, requests are only logged
docker build -t emailservice:dev src/emailservice
docker run --rm -p 8080:8080 emailservice:dev

# frontend — HTTP; needs all eight *_SERVICE_ADDR vars (incl. SHOPPING_ASSISTANT); placeholders are enough to start it
docker build -t frontend:dev src/frontend
docker run --rm -p 8080:8080 \
  -e PRODUCT_CATALOG_SERVICE_ADDR=localhost:1 -e CURRENCY_SERVICE_ADDR=localhost:1 \
  -e CART_SERVICE_ADDR=localhost:1 -e RECOMMENDATION_SERVICE_ADDR=localhost:1 \
  -e CHECKOUT_SERVICE_ADDR=localhost:1 -e SHIPPING_SERVICE_ADDR=localhost:1 \
  -e AD_SERVICE_ADDR=localhost:1 -e SHOPPING_ASSISTANT_SERVICE_ADDR=localhost:1 \
  frontend:dev
curl localhost:8080/_healthz

# loadgenerator — headless Locust, 10 users; needs LOCUST_HOST (a dead address is fine for a smoke test)
docker build -t loadgenerator:dev src/loadgenerator
docker run --rm -e LOCUST_HOST=http://localhost:1 -e LOCUST_RUN_TIME=5s loadgenerator:dev

# productcatalogservice — image sets PORT=3550 and DISABLE_PROFILER=1; fault injection via EXTRA_LATENCY and signals
docker build -t productcatalogservice:dev src/productcatalogservice
docker run --rm --name pcs -p 3550:3550 productcatalogservice:dev
docker kill --signal SIGUSR1 pcs    # reload-per-request mode on (SIGUSR2 turns it off)

# shippingservice — image sets PORT=50051 and DISABLE_PROFILER/TRACING/STATS=1; has gRPC reflection
docker build -t shippingservice:dev src/shippingservice
docker run --rm -p 50051:50051 shippingservice:dev
grpcurl -plaintext localhost:50051 list    # no -proto needed

# recommendationservice — image sets PORT=8080 and DISABLE_PROFILER=1; needs PRODUCT_CATALOG_SERVICE_ADDR
docker build -t recommendationservice:dev src/recommendationservice
docker network create boutique
docker run -d --rm --name productcatalogservice --network boutique productcatalogservice:dev
docker run -d --rm --name rec --network boutique -p 8080:8080 -e PRODUCT_CATALOG_SERVICE_ADDR=productcatalogservice:3550 recommendationservice:dev
```

Run the whole shop with compose (from the repo root):

```sh
docker compose config -q                    # validate; no output = OK
docker compose up --build -d                # shop at http://localhost:8080
docker compose --profile loadgen up -d      # add the Locust load generator
docker compose logs -f <service>
docker compose down
```

Smoke-test a gRPC service (no browser UI) against the shared proto:

```sh
grpcurl -plaintext -import-path protos -proto grpc/health/v1/health.proto \
  localhost:<port> grpc.health.v1.Health/Check        # any gRPC service
grpcurl -plaintext -import-path protos -proto demo.proto \
  -d '{"context_keys": ["clothing"]}' localhost:9555 hipstershop.AdService/GetAds
```

Unit tests — only the Go services and cartservice have any; each Go service is its own module, so run from its directory:

```sh
(cd src/frontend && go test ./...)                 # also: checkoutservice, productcatalogservice, shippingservice
(cd src/shippingservice && go test -run TestName ./...)    # single Go test
dotnet test src/cartservice/tests/cartservice.tests.csproj
dotnet test src/cartservice/tests/cartservice.tests.csproj --filter "FullyQualifiedName~TestName"
```

The Java, Node.js, and Python services have no tests (`npm test` is a stub that exits 1), and there is no lint configuration anywhere yet.

## Compose conventions

`compose.yaml` (project name `boutique`) follows these rules; keep them when changing it:

- Each service has `build:` (its Dockerfile's context — `src/cartservice/src` for cartservice) and `image: boutique/<service>:dev`.
- Services reach each other by compose service name on the default network (`productcatalogservice:3550`, `redis:6379`). Only `frontend` publishes a port (`8080:8080`).
- `depends_on` is always a list of service names (`[redis]`), never a bare string or `host:port` — compose rejects both. It orders startup only; it does not wait for readiness.
- `environment` is a mapping (`KEY: "value"`); quote numeric values. Only deployment config goes here — ports and `DISABLE_PROFILER` are already set in the images. `adservice` gets `DISABLE_TRACING`/`DISABLE_STATS` here because its image does not set them.
- `SHOPPING_ASSISTANT_SERVICE_ADDR` must be non-empty: the frontend's `mustMapEnv` panics on `""` as well as on unset.
- `redis` is a stock image pinned by index digest, no published port. `cartservice` uses it via `REDIS_ADDR: redis:6379`.
- `loadgenerator` is behind `profiles: [loadgen]` with `LOCUST_HOST: http://frontend:8080` (scheme required).
- `x-hardening` (`read_only`, `cap_drop: [ALL]`, `no-new-privileges`) is a YAML anchor merged with `<<: *hardening`; it mirrors the Kubernetes `securityContext` fields. It is currently applied only to `checkoutservice` — extending it is deferred. Redis and the Python services would need writable `tmpfs`/volumes under `read_only`.

## Dockerfile conventions

The eleven existing Dockerfiles set the pattern; follow it for any new image, starting from the one in the same language where there is one:

- Multi-stage: build stage with the SDK/compiler, minimal runtime stage carrying only the output. Go uses `gcr.io/distroless/static-debian12:nonroot` (static binary, `CGO_ENABLED=0`); Node.js uses `node:24-bookworm-slim` to install and `gcr.io/distroless/nodejs24-debian12:nonroot` to run (same libc in both stages). Python uses `python:3.11-slim-bookworm` to install and `gcr.io/distroless/python3-debian12:nonroot` to run. Both Node and Python images run under tini (see below): `ENTRYPOINT ["/tini", "--", "/nodejs/bin/node"]` or `["/tini", "--", "/usr/bin/python3"]`, with the script as `CMD`. The interpreter must be named by full path because this `ENTRYPOINT` replaces the distroless image's own.
- Base images pinned by digest (`image:tag@sha256:...`), not tag alone. Use the index digest — the top `Digest:` line of `docker buildx imagetools inspect <image>:<tag>`. The entries under `Manifests:` with platform `unknown/unknown` are attestations and fail the build.
- Dependency manifest copied and restored before the source, so the dependency layer stays cached (`cartservice.csproj` → `dotnet restore`; `build.gradle` → `./gradlew downloadRepos`, a task that exists in `build.gradle` for exactly this; `go.mod` + `go.sum` → `go mod download`; `package.json` + `package-lock.json` → `npm ci --omit=dev`; `requirements.txt` → `pip install --no-cache-dir --target=/app/deps -r requirements.txt`).
- Runtime runs as a non-root **numeric** UID (`USER 10001`, `USER 65532` on distroless, or `$APP_UID` on the .NET image) so Kubernetes `runAsNonRoot` can verify it.
- `EXPOSE` plus the matching port env var (`PORT`, `ASPNETCORE_URLS`) set in the image.
- A `.dockerignore` next to each Dockerfile, excluding build output, `node_modules/`, editor files, and the Dockerfile itself. It must not exclude files the service reads at runtime (`proto/`, `data/`).
- Distroless images have no shell: use exec-form `ENTRYPOINT`/`CMD`, and check the user with `docker inspect -f '{{.Config.User}}'` rather than `docker exec`.
- PID 1 and tini: a process running as PID 1 ignores signals it has no handler for. Go and Locust install SIGTERM handlers; plain Python and Node scripts do not, so without an init `docker stop` waits 10 s and SIGKILLs (exit 137). Every Python/Node service image (`loadgenerator` excepted) therefore runs under tini: `RUN apt-get update && apt-get install -y --no-install-recommends tini` in the build stage, placed before the dependency-manifest `COPY` so it stays cached, then `COPY --from=build /usr/bin/tini-static /tini` in the runtime stage (the static binary — the stage that installs it does not carry over by itself). Verify with `time docker stop <ctr>` (~0.3 s, exit 143) and `docker top <ctr>` (tini as parent of the interpreter). `docker run --init` / compose `init: true` would only cover Docker, not Kubernetes. tini removes the delay but does not make shutdown graceful — in-flight requests are cut off; drain with a `preStop` delay in the manifests.

Node-specific: `currencyservice` installs with `npm ci --omit=dev --ignore-scripts` and sets `ENV DISABLE_PROFILER=1` in the runtime stage. Its locked `pprof` 4.0.0 (a native module used only by Cloud Profiler) has no prebuilt binary for Node 24 and does not compile against it, so the install script is skipped; without `DISABLE_PROFILER` the container crashes at startup. `paymentservice` uses the same workaround: its `pprof` 5.0.0 (via `@google-cloud/profiler` 7.0.0) also fails `node-gyp rebuild` on Node 24. Unlike currencyservice it is split across `index.js` → `server.js` → `charge.js` + `logger.js`, and all four must be copied into the image.

Python-specific: `emailservice` installs with `pip install --target=/app/deps` and sets `ENV PYTHONPATH=/app/deps` in the runtime stage — a virtualenv breaks when copied, because its interpreter symlink points at `/usr/local/bin/python` and distroless has Python at `/usr/bin/python3`. Both stages must be the same Python minor (3.11, what distroless Debian 12 ships): `grpcio` and `markupsafe` are compiled per version, and a mismatch shows up as an `ImportError` at startup. Also set `PYTHONUNBUFFERED=1` so logs reach `docker logs` immediately. `WORKDIR` must be the directory holding `templates/` — the template path is relative to the working directory and is loaded at startup. `recommendationservice` uses the same layout without `templates/`; it requires `PRODUCT_CATALOG_SERVICE_ADDR` (raises at startup without it, connects lazily) and calls the catalog on every `ListRecommendations`, so test it with `productcatalogservice` on a shared user-defined Docker network.

Frontend-specific: besides the binary, the runtime stage copies `templates/` and `static/` into `/app` (the `WORKDIR`); both are opened by relative path. A missing `templates/` panics at startup, a missing `static/` silently serves an unstyled page — check `curl -I localhost:8080/static/styles/styles.css`. The `*_SERVICE_ADDR` values are deployment config and stay out of the image; only `PORT` is set. No `HEALTHCHECK` (distroless has no curl) — Kubernetes will probe `/_healthz`. Off GCP, startup logs a few harmless `Failed to fetch ...` errors from the GCP metadata lookup in `deployment_details.go`.

Loadgenerator-specific: same Python layout as `emailservice` (all its pinned packages, incl. `gevent`/`greenlet`/`pyzmq`, have cp311 wheels). It runs `CMD ["-m", "locust"]` — the console script in `deps/bin/` is not on `PATH` and its shebang points at `/usr/local/bin/python`. Distroless has no shell to expand `$VARS` in `CMD`, so configuration is entirely `LOCUST_*` env vars: the image sets `LOCUST_HEADLESS=true`, `LOCUST_USERS=10`, `LOCUST_SPAWN_RATE=1`; `LOCUST_HOST` is deployment config and stays out. Without a host it does not exit — it logs `You must specify the base host` and idles. No `EXPOSE` (headless has no web UI). Locust logs to stderr, so `PYTHONUNBUFFERED` makes no difference here. Intended for the dev overlay only.

Productcatalogservice-specific: the runtime stage copies `products.json` into `/app` next to the binary — it is read by relative path at startup (fatal if missing) and again per request in reload mode. Its profiler is **on by default** (`DISABLE_PROFILER == ""` starts it), unlike the other Go services where `ENABLE_PROFILER=1` turns it on, so the image sets `ENV DISABLE_PROFILER=1`. `EXTRA_LATENCY` is a runtime choice and stays out of the image. The `SIGUSR1`/`SIGUSR2` toggles need the binary as PID 1 (exec-form `ENTRYPOINT`); with no shell inside, send them with `docker kill --signal`.

Shippingservice-specific: binary only, no runtime files. The image sets `DISABLE_PROFILER=1` (the only switch with an effect — the profiler is on when it is empty) plus `DISABLE_TRACING=1` and `DISABLE_STATS=1`, which only change log lines: `initTracing`/`initStats` are empty TODOs. It is the only service that registers gRPC reflection, so `grpcurl` works without `-import-path`/`-proto`.

Before writing a service's Dockerfile, check its build file (`go.mod`, `package.json`, `requirements.txt`, `*.csproj`, `build.gradle`) for the runtime version.

## Application architecture

`frontend` (Go, HTTP :8080, health at `/_healthz`) is the only externally reachable service and calls nearly every backend. `checkoutservice` is the second orchestrator: cart → catalog → currency → shipping → payment → email. `recommendationservice` calls `productcatalogservice`; `cartservice` optionally talks to Redis. Everything else is a leaf. The README has the full call graph, per-service ports, and the complete env-var reference table — consult it when wiring compose or manifests.

Things that span multiple services and are easy to get wrong:

- **Proto contract.** `protos/demo.proto` is the source of truth, but each service carries its own copy or generated stubs, refreshed by its `genproto.sh` (run from the service directory; paths are relative `../../protos`). Go services commit generated code in `genproto/`; Python services commit `demo_pb2*.py`; Node services and adservice hold a copied `.proto` (without the `go_package` option) and compile/load it at build or run time; cartservice has its own `src/protos/Cart.proto`. Docker build contexts are per-service, so they cannot reach `protos/` — the in-service copy is what gets built.
- **Service wiring is env-var driven and strict.** Missing `*_SERVICE_ADDR` variables make `frontend` and `checkoutservice` exit at startup. `frontend` requires `SHOPPING_ASSISTANT_SERVICE_ADDR` to be set to *some* value even though the assistant is only used when `ENABLE_ASSISTANT=true`.
- **No default port on the Node services.** `currencyservice` and `paymentservice` require `PORT`. `emailservice`, `recommendationservice`, and `frontend` all default to 8080, which collides outside per-container network namespaces.
- **GCP defaults must be switched off.** The code assumes Google Cloud. Set `DISABLE_PROFILER=1` generally, plus `DISABLE_TRACING=1` / `DISABLE_STATS=1` for `shippingservice` and `adservice`, or services try to reach Cloud Profiler/Trace.
- **Health checks.** All gRPC services implement the standard gRPC health protocol (use gRPC probes); only `frontend` has an HTTP health endpoint.
- **Cart store selection.** `cartservice` chooses at startup: Redis if `REDIS_ADDR` is set, else Spanner/AlloyDB if configured, else in-memory (lost on restart, not shared across replicas).
- **`shoppingassistantservice` is out of scope.** It needs AlloyDB, Secret Manager, and Gemini on GCP; the target platforms are kubeadm (dev) and AWS EKS (prod).
- **Fault injection.** `productcatalogservice` honours `EXTRA_LATENCY` (e.g. `5.5s`) and toggles a slow reload-per-request mode on `SIGUSR1`/`SIGUSR2` — intended for later observability and canary phases.

## Target design (not built yet)

Two environments from one GitOps source: `dev` on a self-managed kubeadm cluster, `prod` on AWS EKS. Planned flow: path-filtered GitHub Actions per service (lint → test → build → Trivy → push → cosign), images to GHCR/local registry for dev and ECR for prod, Kustomize `k8s/base` patched by `k8s/overlays/{dev,prod}`, ArgoCD app-of-apps syncing each cluster to its overlay.
