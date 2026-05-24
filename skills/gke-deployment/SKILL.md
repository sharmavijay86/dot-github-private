---
name: gke-deployment
description: Deploy services to GKE using Helm + Argo CD with Workload Identity, internal load balancing, and progressive delivery. Cloud-side counterpart to openshift-deployment.
---

# GKE Deployment

Deploy services to Google Kubernetes Engine with the org's standard pattern: Helm chart + Argo CD reconciliation + Workload Identity for cloud access.

## When to invoke

- Deploying a new service to GKE.
- Migrating an existing service from OpenShift to GKE (or running active-active).
- Adding a new environment (e.g., a regional cluster).

## Cluster topology (reference)

| Environment | Cluster | Project |
|---|---|---|
| dev | `dev-us-central1` | `<org>-dev` |
| stg | `stg-us-central1` | `<org>-stg` |
| prod | `prod-us-central1`, `prod-us-east1` | `<org>-prod` |

Clusters are GKE Autopilot for stateless workloads; Standard pools for any service requiring node-level tuning. All clusters are private with authorized networks restricted to corp VPN egress + Argo CD.

## Deployment flow (GitOps)

```
GH Actions release pipeline
  └─► JFrog publish (image @ digest)
        └─► PR to `gitops-prod` repo bumping the digest in `apps/<service>/values-prod.yaml`
              └─► Argo CD watches `gitops-prod` and reconciles
```

CI **does not** `kubectl apply` directly. The deploy workflow only updates the GitOps repo via a signed PR; Argo CD takes it from there.

## Helm chart values for GKE

```yaml
# values-gke-prod.yaml
image:
  repository: artifactory.<org>.com/docker-images-local/<service>
  digest: sha256:abcd...     # populated by CI bump
serviceAccount:
  create: true
  annotations:
    iam.gke.io/gcp-service-account: <service>@<org>-prod.iam.gserviceaccount.com
gateway:
  enabled: true
  className: gke-l7-rilb     # internal regional LB
  hostname: <service>.internal.<org>.com
  tls:
    certManagerIssuer: letsencrypt-internal
podDisruptionBudget:
  minAvailable: 1
hpa:
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
networkPolicy:
  enabled: true
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { name: istio-gateway } }
nodeSelector:
  cloud.google.com/gke-spot: "false"   # set true only on idempotent workloads
```

## Workload Identity setup (one-time per service)

```bash
gcloud iam service-accounts create <service> --project=<org>-prod

gcloud projects add-iam-policy-binding <org>-prod \
  --member="serviceAccount:<service>@<org>-prod.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor" \
  --condition='expression=resource.name.startsWith("projects/<num>/secrets/prod-<service>-"),title=scope-to-service-secrets'

gcloud iam service-accounts add-iam-policy-binding \
  <service>@<org>-prod.iam.gserviceaccount.com \
  --role="roles/iam.workloadIdentityUser" \
  --member="serviceAccount:<org>-prod.svc.id.goog[<namespace>/<service>]"
```

IAM grants are **always conditional** on the specific resource. No project-level wildcards.

## Progressive delivery (Argo Rollouts)

Production rollouts must use Argo Rollouts with a canary strategy:

```yaml
strategy:
  canary:
    steps:
      - setWeight: 10
      - pause: { duration: 5m }
      - analysis: { templates: [{ templateName: error-rate-vs-baseline }] }
      - setWeight: 50
      - pause: { duration: 10m }
      - setWeight: 100
```

Analysis template queries Prometheus for error-rate, latency p95, and saturation. A regression auto-aborts the rollout.

## Required platform integrations

- **Monitoring**: Prometheus scrape via PodMonitor; Cloud Logging via the GKE log agent (JSON logs only).
- **Tracing**: OTLP exporter → Cloud Trace.
- **Backup**: Persistent volumes snapshotted nightly via VolumeSnapshotClass `gke-snapshot`.
- **Image scan**: GKE Binary Authorization policy requires images from `artifactory.<org>.com/docker-images-local/*` with a valid cosign signature.

## Anti-patterns

- Public LoadBalancer for an internal-only service.
- `kubectl apply` from CI directly to the cluster (bypasses GitOps audit).
- Workload SA bound at project level rather than scoped to specific secrets.
- Using Cloud SQL with a public IP — always private with VPC peering or Auth Proxy.
- Helm `--force` to overwrite a stuck release; investigate root cause.

## Validation

- Argo CD shows the application `Synced` and `Healthy`.
- New rollout: error rate and p95 latency within 10% of baseline.
- `gcloud container binauthz` policy check passes (signature, image source).
- Smoke test (provided by the service team) passes against the new revision.

## Related skills

- [[kubernetes-platform-engineer]] — base K8s conventions.
- [[gsm-secret-integration]] — secret access via WIF.
- [[jfrog-artifactory-publish]] — image source.
