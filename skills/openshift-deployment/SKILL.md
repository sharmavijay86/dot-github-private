---
name: openshift-deployment
description: Deploy services to on-prem OpenShift 4.x using Helm + Argo CD, with SCC compliance, Routes, and integrations to GSM via federated identity. On-prem counterpart to gke-deployment.
---

# OpenShift Deployment

Deploy services to on-prem OpenShift 4.x with the org's standard pattern: Helm chart + Argo CD reconciliation + SCC-compliant workloads.

## When to invoke

- Deploying a new service to OpenShift.
- Migrating a service from GKE for data-residency reasons.
- Adding a new OpenShift cluster or project (namespace).

## Cluster topology (reference)

| Environment | Cluster | URL |
|---|---|---|
| dev | `ocp-dev` | `api.ocp-dev.<org>.intra:6443` |
| stg | `ocp-stg` | `api.ocp-stg.<org>.intra:6443` |
| prod | `ocp-prod-a`, `ocp-prod-b` | `api.ocp-prod-*.<org>.intra:6443` |

All clusters behind corp network; access via the platform team's bastion + OIDC SSO. Argo CD instance lives in the `gitops-system` namespace on each cluster.

## Deployment flow (GitOps)

Same as GKE: CI updates `gitops-prod-ocp` with new image digest, Argo CD reconciles. No `oc apply` from CI.

## Helm chart values for OpenShift

```yaml
# values-ocp-prod.yaml
image:
  repository: artifactory.<org>.com/docker-images-local/<service>
  digest: sha256:abcd...
serviceAccount:
  create: true
  # On OCP, identity to GSM is brokered via External Secrets Operator + federated WIF
route:
  enabled: true
  host: <service>.apps.ocp-prod-a.<org>.intra
  tls:
    termination: edge          # or reencrypt; passthrough requires platform signoff
    certificate: cert-manager-issued
podSecurityContext:
  runAsNonRoot: true
  runAsUser: 10001              # must be within the namespace's UID range; OCP enforces
  fsGroup: 10001
containerSecurityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
networkPolicy:
  enabled: true
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { network.openshift.io/policy-group: ingress } }
```

## SCC compliance

Services run under SCC `restricted-v2`. This means:
- No host network, host PID, host IPC, host paths.
- No privileged container.
- No root UID. **Do not hardcode `runAsUser`** unless it's within the namespace's range — let OpenShift assign it. If your image requires a specific UID, set `fsGroup` and ensure file ownership is permissive.
- Capabilities dropped to ALL.

If `restricted-v2` does not work, the request to use `nonroot-v2` or a custom SCC must be approved by platform-security in writing.

## Routes and TLS

- **edge** termination — default. TLS terminates at the router; in-cluster traffic is HTTP.
- **reencrypt** — terminate at router, re-establish TLS to the pod. Use when in-cluster mTLS / encrypted-at-pod is required.
- **passthrough** — never the default. Only for services that must terminate TLS themselves (e.g., a TLS proxy). Requires written signoff.

Certificates come from cert-manager backed by the org internal CA (ACME-DNS01 against internal DNS). Never self-signed in non-dev environments.

## Secrets

External Secrets Operator with the `gcpsm` provider, authenticated via the cluster's federated identity (configured by platform team). See [[gsm-secret-integration]].

If federation is unavailable in a given cluster, the platform-managed **sealed-secrets bridge** mirrors selected GSM secrets into the cluster — never base64-paste secrets into Git, even sealed manually.

## Image pull

OpenShift pulls directly from JFrog Artifactory (`docker-virtual` repo) via a project-scoped pull secret managed by the platform. **ImageStreams are optional**; a typical service references the digest in its Deployment directly. ImageStreams are useful for within-OCP promotion (dev → stg via image-stream tag), but not required.

## Progressive delivery

Use Argo Rollouts (also available on OpenShift). Same canary pattern as GKE. Alternatively, OpenShift's built-in `Deployment` rolling strategy with `maxUnavailable: 0` and a healthy startup probe is acceptable for low-risk services.

## Required platform integrations

- **Monitoring**: cluster Prometheus scrapes via ServiceMonitor. Avoid the deprecated `prometheus.io/scrape` annotation — use ServiceMonitor.
- **Logging**: OpenShift cluster logging forwards JSON stdout to the org SIEM. No file-based logging from the container.
- **Tracing**: OTLP exporter → Tempo / Jaeger instance in `observability` namespace.
- **Backup**: PVs backed up via OADP (Velero) nightly.

## Anti-patterns

- DeploymentConfig (deprecated). Use Kubernetes `Deployment`.
- `runAsUser: 0` or any privileged setting.
- `hostNetwork`, `hostPID`, `hostPath` mounts.
- Route with `passthrough` and no documented reason.
- Storing pull secret credentials in app repo — use the platform-managed project secret.
- Pulling images from public registries without going through Artifactory's remote-cache.

## Validation

- `oc adm policy who-can use scc restricted-v2 -n <ns>` shows the service SA.
- `oc get route <service> -o yaml` — TLS section present, expected termination.
- Argo CD: `Synced` + `Healthy`.
- `oc adm top pod` shows pod within configured limits.
- Smoke test from a network position representative of expected callers.

## Related skills

- [[kubernetes-platform-engineer]] — base K8s conventions.
- [[gsm-secret-integration]] — secrets via External Secrets Operator.
- [[jfrog-artifactory-publish]] — image source.
- [[gke-deployment]] — cloud counterpart.
