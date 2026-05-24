---
name: github-actions-build-pipeline
description: Generate or audit a GitHub Actions CI/CD pipeline for a Java Spring Boot or React/Node service following org standards (OIDC, JFrog, SAST, SCA, container scan, sign, deploy).
---

# GitHub Actions Build Pipeline

Use this skill when adding CI to a new repo, modernizing an old pipeline, or auditing an existing one against org policy.

## When to invoke

- New service repo created from a template and needs CI.
- An existing pipeline uses long-lived secrets, unpinned actions, or skips required stages.
- A team requests a pipeline change that touches deploy gating, approvals, or secrets.

## Outputs

1. `.github/workflows/ci.yml` — pull-request quality gate.
2. `.github/workflows/release.yml` — tag-driven build, scan, sign, publish.
3. `.github/workflows/deploy.yml` — environment-gated deploy invoking the org-reusable workflow.
4. `CODEOWNERS` updated so `.github/workflows/**` requires platform-eng review.

## Mandatory stages (order matters)

```
checkout → setup (Java 21 / Node 20 from Artifactory) → unit tests →
SAST (SonarQube) → SCA (JFrog Xray) → build artifact →
container build (buildx, SBOM, provenance) → container scan (Trivy + Xray) →
cosign sign → publish to JFrog → tag & changelog → trigger deploy
```

Every stage emits a check that becomes a required status check on `main`.

## Reusable workflow consumption

Consumer pipeline should look like:

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  quality:
    uses: <org>/.github-private/.github/workflows/pr-quality-gate.yml@v1
    with:
      language: java          # or "node"
      service-name: ${{ github.event.repository.name }}
    secrets: inherit

  build-and-publish:
    if: github.ref == 'refs/heads/main'
    needs: quality
    uses: <org>/.github-private/.github/workflows/build-java-service.yml@v1
    with:
      service-name: ${{ github.event.repository.name }}
    secrets: inherit
```

## OIDC wiring

- **GCP** — `google-github-actions/auth@<sha>` with `workload_identity_provider` and `service_account`. No `credentials_json`.
- **JFrog** — `jfrog/setup-jfrog-cli@<sha>` with `oidc-provider-name` configured. Token short-lived; never store an API key.
- **OpenShift** — `redhat-actions/oc-login@<sha>` with OIDC token issued by the cluster's identity provider integration.

## Required `permissions:` patterns

| Job | `contents` | `id-token` | `packages` | `pull-requests` |
|---|---|---|---|---|
| PR quality gate | read | — | — | write (for comments) |
| Build & publish | read | write | read | — |
| Deploy | read | write | read | — |
| Release tag | write | write | — | — |

## Anti-patterns this skill rejects

- `permissions: write-all`
- `actions/<vendor>@v3` without SHA pin (third-party only — org-internal actions may use semver tags)
- Long-lived GCP JSON key or JFrog API key in `secrets.*`
- `pull_request_target` checking out PR HEAD into a job that has secrets
- Caches keyed on `${{ github.sha }}` (defeats the cache)
- Branch protection that allows admins to bypass required checks on `main`

## Validation

Before merging the pipeline change:
1. `actionlint` clean (`make lint-workflows` in the org tools repo).
2. `zizmor` audit clean (security-focused workflow linter).
3. Dry-run on a feature branch: full pipeline green end-to-end.
4. If new secret introduced: documented in environment README; added to GSM with rotation policy.
