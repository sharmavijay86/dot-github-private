---
name: spring-boot-scaffold
description: Bootstrap a new Java 21 Spring Boot 3 microservice from the org golden template, wired for JFrog, GSM, observability, Helm, and GitHub Actions out of the box.
---

# Spring Boot Microservice Scaffold

Use this skill to stamp out a new Spring Boot microservice that complies with org standards from minute one. Saves a service team about a week of plumbing.

## When to invoke

- New service approved by the architecture review board.
- Extracting a bounded context from an existing monolith into its own service.

## Inputs needed from the requester

| Input | Example |
|---|---|
| Service name (kebab) | `orders-svc` |
| Owning team | `orders` |
| GitHub repo | `<org>/orders-svc` |
| Bounded context (Java package suffix) | `orders` |
| Database | `postgres` / `none` |
| Messaging | `kafka` / `pubsub` / `none` |
| Target runtimes | `gke`, `openshift`, or both |

## What this skill produces

```
orders-svc/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                  # → uses pr-quality-gate.yml@v1
│   │   ├── release.yml             # → uses build-java-service.yml@v1
│   │   └── deploy.yml              # → uses deploy-gke.yml@v1 + deploy-openshift.yml@v1
│   └── CODEOWNERS
├── deploy/
│   └── helm/orders-svc/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-gke-dev.yaml
│       ├── values-gke-prod.yaml
│       └── values-ocp-prod.yaml
├── src/
│   ├── main/
│   │   ├── java/com/<org>/orders/
│   │   │   ├── OrdersApplication.java
│   │   │   ├── api/                 # controllers + DTOs
│   │   │   ├── domain/              # entities + services
│   │   │   ├── infra/               # JPA repos, Kafka adapters
│   │   │   └── config/              # Spring config
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── logback-spring.xml   # JSON encoder
│   │       ├── db/migration/        # Flyway
│   │       └── openapi/orders-svc.yaml
│   └── test/
│       └── java/com/<org>/orders/
│           ├── domain/              # unit tests
│           └── integration/         # Testcontainers
├── Dockerfile                       # multi-stage, non-root, distroless-ready
├── .dockerignore
├── pom.xml                          # parent: org-parent-pom
├── README.md                        # service template
├── CHANGELOG.md
├── ADR/0001-record-architecture-decisions.md
├── dependency-check-suppressions.xml
└── renovate.json                    # base digest bumps + dep updates
```

## Conventions baked in

- **Parent POM** — `com.<org>:org-parent-pom:<version>` providing org-wide plugin versions, dependency BOMs (Spring Boot, Spring Cloud GCP, Resilience4j, Micrometer/OTel), license header check, Checkstyle, SpotBugs, JaCoCo, Surefire/Failsafe.
- **Settings.xml** — Maven resolves through Artifactory; no Central. OIDC-issued at CI runtime.
- **application.yml** — Spring Cloud GCP Secret Manager enabled with `sm://` resolver; Actuator exposes `health, info, prometheus, loggers`.
- **Logback** — JSON via Logstash encoder; correlation IDs propagated by an OTel autoconfig.
- **Security** — OAuth2 Resource Server starter; deny-by-default `SecurityFilterChain`.
- **Helm chart** — derived from the org chart library `<org>/helm-base@v<MAJOR>`. Values pre-wired for GKE Workload Identity OR OpenShift SCC `restricted-v2`.
- **Renovate** — auto-PR for: Spring Boot patch, base image digest, Maven plugin patch, test deps patch. Major upgrades open as draft.

## Bootstrapping command (org dev tool)

```bash
org-cli new service \
  --name orders-svc \
  --team orders \
  --context orders \
  --db postgres \
  --messaging kafka \
  --runtime gke,openshift
```

What this runs:
1. Creates the GitHub repo with branch protection, required checks, CODEOWNERS, environments (`dev`, `stg`, `prod`).
2. Provisions GCP service account + IAM bindings (scoped) via Terraform module `tf-service-bootstrap`.
3. Creates K8s namespace + ServiceAccount + RBAC via the platform GitOps repo.
4. Adds Argo CD `Application` definitions for each target environment.
5. Opens the initial PR with the scaffolded code; PR runs full pipeline as smoke test.

## Anti-patterns this skill prevents

- Service teams hand-rolling pom.xml without org parent (drifts on plugin versions and security defaults).
- Hand-rolling Dockerfile (misses the hardening checklist).
- Hand-rolling pipeline (misses required stages).
- Creating cloud IAM by clicking in the console (no audit trail).
- Skipping CHANGELOG / ADR setup.

## Validation

- PR opened by `org-cli` lands green end-to-end (build + scan + sign + push to a dev tag).
- `helm template … | kubeconform` clean.
- Service deploys to `dev` automatically; `/actuator/health` returns 200; `/actuator/prometheus` exposes default metrics.
- Smoke endpoint hit from the cluster passes.

## Related skills

- [[java-spring-microservice-developer]] — conventions enforced on every change after scaffold.
- [[github-actions-build-pipeline]] — pipeline produced.
- [[dockerfile-hardening]] — Dockerfile produced.
- [[gsm-secret-integration]] — secret access wired.
- [[gke-deployment]] / [[openshift-deployment]] — Helm chart + Argo CD wiring.
