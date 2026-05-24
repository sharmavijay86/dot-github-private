---
name: gsm-secret-integration
description: Integrate Google Secret Manager (GSM) with Spring Boot apps, React/Node build pipelines, GKE, and OpenShift workloads. Covers identity, sync, rotation, and audit.
---

# Google Secret Manager (GSM) Integration

GSM is the **only approved secret store** across cloud and on-prem workloads. This skill covers how to wire it for each consumer type without ever materializing a long-lived credential.

## When to invoke

- Adding a new secret (DB password, API key, certificate).
- Wiring a new service to consume secrets at runtime.
- Auditing existing secret usage in code, manifests, or pipelines.

## Identity model

| Consumer | Identity → GSM auth |
|---|---|
| GKE workload | Workload Identity Federation: K8s SA → GCP SA → `roles/secretmanager.secretAccessor` |
| OpenShift workload | External Secrets Operator with GSM provider, using a federated identity pool + on-prem OIDC trust |
| GitHub Actions | OIDC token → WIF → GCP SA scoped to the build's secrets only |
| Developer laptop | `gcloud auth application-default login`; no service account keys |

**No JSON service account keys** anywhere. If you see one, it is an incident.

## Secret naming

`<env>-<service>-<purpose>` e.g. `prod-orders-svc-db-password`. Labels:
- `env=dev|stg|prod`
- `service=<name>`
- `owner=<team>`
- `rotation_days=<N>` (≤ 90 for human-facing, ≤ 30 for high-risk)

## Spring Boot consumption

Use the GCP Secret Manager Spring starter:

```xml
<dependency>
  <groupId>com.google.cloud</groupId>
  <artifactId>spring-cloud-gcp-starter-secretmanager</artifactId>
</dependency>
```

```yaml
# application.yml
spring:
  cloud:
    gcp:
      secretmanager:
        enabled: true
        project-id: ${GCP_PROJECT_ID}

# Resolve with `sm://`
datasource:
  password: ${sm://prod-orders-svc-db-password}
```

Pulled at startup. Cached in-process; **never logged**. On rotation, the consuming app must support hot-reload via Spring Cloud Bus OR rolling restart triggered by External Secrets resync.

## Kubernetes (GKE) via External Secrets Operator

```yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: gsm-prod
spec:
  provider:
    gcpsm:
      projectID: <project>
      auth:
        workloadIdentity:
          clusterLocation: us-central1
          clusterName: prod-cluster
          serviceAccountRef:
            name: orders-svc
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: orders-svc-secrets
spec:
  refreshInterval: 1h
  secretStoreRef: { name: gsm-prod, kind: SecretStore }
  target:
    name: orders-svc
    creationPolicy: Owner
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: prod-orders-svc-db-password
```

The pod then mounts the resulting K8s Secret as env vars or files. Use `automountServiceAccountToken: false` unless the pod itself needs the K8s API.

## OpenShift (on-prem) variant

OpenShift clusters access GSM via a federated identity pool that trusts the on-prem cluster's OIDC issuer (configured by platform team). External Secrets Operator is installed cluster-wide; the `SecretStore` uses provider `gcpsm` with `auth.workloadIdentity` pointing at the federated identity.

If federation is not available in a given environment, the platform team brokers via a **sealed-secrets bridge** — secrets stay in GSM, but a controller pulls and seals them into the cluster.

## GitHub Actions consumption

```yaml
- name: Authenticate to GCP
  uses: google-github-actions/auth@<sha>
  with:
    workload_identity_provider: projects/.../providers/github
    service_account: ci-orders-svc@<project>.iam.gserviceaccount.com

- name: Read secret
  id: secret
  uses: google-github-actions/get-secretmanager-secrets@<sha>
  with:
    secrets: |-
      sonar_token:<project>/sonarqube-token

- run: |
    sonar-scanner -Dsonar.login=${{ steps.secret.outputs.sonar_token }}
```

Token is short-lived and masked. **Never `echo` it.**

## Rotation

- Default rotation: 90 days. High-risk credentials (DB master, signing keys): 30 days.
- Rotation handled by platform automation; consumers must tolerate rotation **without code changes** (ESO `refreshInterval` + rolling restart or hot reload).
- Document rotation owner + runbook link in the secret's GSM annotation.

## Audit & detection

- Cloud Audit Logs on GSM exported to the org SIEM.
- Alerts on `AccessSecretVersion` outside of expected service accounts.
- `gitleaks` and `trufflehog` run on every PR + nightly on `main`.

## Anti-patterns

- Storing secrets in `application.yml`, K8s `Secret` manifests in Git (even sealed without rotation), `.env` files.
- Passing secrets through `--build-arg` (they bake into image layers).
- Logging secret values, even at DEBUG.
- Using long-lived GCP service account JSON keys.
- Granting `roles/secretmanager.admin` to a workload SA — `secretAccessor` is sufficient.

## Validation

- `gitleaks detect` clean.
- Image inspected (`docker history`) has no secret in any layer.
- IAM: workload SA has only `secretAccessor` on exact secret names, not wildcards.
- ExternalSecret `Synced` condition true; pod restart picks up rotation.
