---
name: dockerfile-hardening
description: Build secure, minimal, signed container images for Java Spring Boot and React/Node services, compliant with org runtime policies on GKE and OpenShift.
---

# Dockerfile Hardening

Produce container images that are minimal, reproducible, signed, and safe to run as non-root on both GKE and OpenShift.

## When to invoke

- Adding a Dockerfile to a new service.
- Reviewing or refactoring an existing Dockerfile that has security or size findings.
- Migrating from an OS base to a distroless or jlink-built image.

## Mandatory rules (all images)

1. **Base from JFrog Artifactory virtual repo only** — `artifactory.<org>.com/docker-virtual/<base>`. Public registries are not allowed at runtime.
2. **Multi-stage builds** — build stage produces the artifact, final stage contains only runtime files.
3. **Pin base by digest** (`@sha256:...`), not tag. Renovate bumps the digest via PR.
4. **No `latest`** anywhere.
5. **Non-root user** baked into the image: `USER 10001`. UID > 10000 to avoid clashing with system accounts.
6. **No package manager in the final stage** (no `apt`, `apk`, `yum`).
7. **No secrets** at build time. Use `--mount=type=secret` for build-only credentials, never `--build-arg`.
8. **Reproducible** — `SOURCE_DATE_EPOCH` set, deterministic timestamps; `apt-get install --no-install-recommends` with pinned versions.
9. **Healthcheck** defined.
10. **Labels** for traceability (OCI annotations) — `org.opencontainers.image.source`, `revision`, `version`, `created`, `licenses`.

## Java (Spring Boot) reference Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.7
ARG TEMURIN_DIGEST=sha256:<pinned>
ARG JRE_DIGEST=sha256:<pinned>

FROM artifactory.<org>.com/docker-virtual/eclipse-temurin:21-jdk-jammy@${TEMURIN_DIGEST} AS build
WORKDIR /workspace
COPY --link mvnw pom.xml ./
COPY --link .mvn .mvn
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B dependency:go-offline
COPY --link src src
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -DskipTests package && \
    java -Djarmode=tools -jar target/*.jar extract --layers --destination /workspace/layers

FROM artifactory.<org>.com/docker-virtual/eclipse-temurin:21-jre-jammy@${JRE_DIGEST}
ARG UID=10001
RUN useradd --system --uid ${UID} --no-create-home app
USER ${UID}
WORKDIR /app
COPY --from=build --chown=${UID}:${UID} /workspace/layers/dependencies/ ./
COPY --from=build --chown=${UID}:${UID} /workspace/layers/spring-boot-loader/ ./
COPY --from=build --chown=${UID}:${UID} /workspace/layers/snapshot-dependencies/ ./
COPY --from=build --chown=${UID}:${UID} /workspace/layers/application/ ./
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s \
  CMD wget -qO- http://127.0.0.1:8080/actuator/health/liveness || exit 1
ENTRYPOINT ["java","-XX:MaxRAMPercentage=75","org.springframework.boot.loader.launch.JarLauncher"]
```

For ultra-small images, use **distroless** (`gcr.io/distroless/java21-debian12` mirrored into Artifactory). Trade-off: no shell for debugging — provide a sidecar for ad-hoc shell access if needed.

## Node / React reference Dockerfile

For an SPA served behind nginx:

```dockerfile
# syntax=docker/dockerfile:1.7
ARG NODE_DIGEST=sha256:<pinned>
ARG NGINX_DIGEST=sha256:<pinned>

FROM artifactory.<org>.com/docker-virtual/node:20-bookworm-slim@${NODE_DIGEST} AS build
WORKDIR /app
COPY --link package*.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci --no-audit --no-fund
COPY --link . .
RUN npm run build

FROM artifactory.<org>.com/docker-virtual/nginxinc/nginx-unprivileged:1.27-alpine@${NGINX_DIGEST}
USER 101
COPY --from=build --chown=101:101 /app/dist /usr/share/nginx/html
COPY --chown=101:101 nginx.conf /etc/nginx/nginx.conf
EXPOSE 8080
HEALTHCHECK CMD wget -qO- http://127.0.0.1:8080/healthz || exit 1
```

For an SSR Node app, swap nginx for `node:20-bookworm-slim` (or distroless `nodejs20`) and `USER 10001`. Disable `npm` in the final stage — only the runtime entry point should exist.

## Build invocation (CI)

```bash
docker buildx build \
  --provenance=mode=max \
  --sbom=true \
  --build-arg TEMURIN_DIGEST=sha256:<...> \
  --build-arg JRE_DIGEST=sha256:<...> \
  --secret id=npmrc,src=/tmp/npmrc \
  --tag artifactory.<org>.com/docker-images-local/<service>:${SHA} \
  --push \
  --label org.opencontainers.image.source=https://github.com/<org>/<repo> \
  --label org.opencontainers.image.revision=${SHA} \
  --label org.opencontainers.image.created=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
  .
```

Then sign and scan: see [[jfrog-artifactory-publish]] and [[dependency-vulnerability-scan]].

## OpenShift compatibility checks

- **Arbitrary UID** — OpenShift assigns a UID inside the namespace's range. The image must work when run as a user *not* matching the baked `USER` directive. Ensure:
  - All required files are group-owned by `0` and group-readable/writable as needed: `chgrp -R 0 /app && chmod -R g=u /app`.
  - No process relies on `/etc/passwd` entry for the running UID (or use `nss_wrapper`).
- **Read-only root filesystem** — write paths declared as `VOLUME` and mounted as `emptyDir` in the workload.
- **No `setuid`** binaries.

## Anti-patterns

- `FROM ubuntu:latest` (mutable tag, public registry, full distro).
- `RUN apt-get update && apt-get install -y something` in the final stage.
- `COPY . .` without `.dockerignore` — bloats image and leaks `.git`, `.env`, `node_modules`.
- `USER root` in the final stage.
- `ENV PASSWORD=...` — secrets in env at build time bake into the layer history.
- `ADD <url>` — opaque external dependency; use `RUN curl` with checksum verify, or pull through Artifactory.
- Single-stage Dockerfile that ships the JDK and Maven into prod.

## Validation

- `hadolint Dockerfile` clean.
- `docker scout cves` / `trivy image` — no HIGH/CRITICAL unpatched.
- `docker history <image>` — no secret strings; layers minimal.
- `dive <image>` — image efficiency > 95%, no obvious waste.
- Image runs successfully as a random UID (simulate OpenShift): `docker run --user 12345 <image>`.
- Cosign signature verifies.
- SBOM attached.
