# .github-private — Centrally Managed Agents & Skills

This repository is the **single source of truth** for AI coding agents and skills used across the engineering organization. Drop these into your dev workflow so every team builds, ships, and operates services the same way.

## What's here

```
.github-private/
├── agents/                    # Role-based subagent definitions
│   ├── java-spring-microservice-developer.md
│   ├── react-frontend-developer.md
│   ├── devops-pipeline-engineer.md
│   ├── kubernetes-platform-engineer.md
│   ├── security-reviewer.md
│   └── code-reviewer.md
└── skills/                    # Reusable, packaged workflows
    ├── github-actions-build-pipeline/SKILL.md
    ├── jfrog-artifactory-publish/SKILL.md
    ├── gsm-secret-integration/SKILL.md
    ├── gke-deployment/SKILL.md
    ├── openshift-deployment/SKILL.md
    ├── dockerfile-hardening/SKILL.md
    ├── dependency-vulnerability-scan/SKILL.md
    └── spring-boot-scaffold/SKILL.md
```

## How developers consume these

Each developer repo should sync this org-level config into `.claude/` (or the equivalent path for the AI assistant in use) on clone. Recommended bootstrap step in every repo's `make setup` / `npm run setup`:

```bash
# Mirror central agents/skills into local .claude config
git clone --depth 1 https://github.com/<org>/.github-private /tmp/_org-ai-config
mkdir -p .claude/agents .claude/skills
cp -r /tmp/_org-ai-config/agents/*    .claude/agents/
cp -r /tmp/_org-ai-config/skills/*    .claude/skills/
rm -rf /tmp/_org-ai-config
```

Alternatively, manage as a git submodule under `.claude/org/` and symlink.

## Frontmatter conventions

**Agents** (`agents/*.md`):
```yaml
---
name: kebab-case-id
description: When the agent should be invoked (used for routing).
model: sonnet            # opus for high-stakes review, sonnet for day-to-day
---
```

**Skills** (`skills/<name>/SKILL.md`):
```yaml
---
name: kebab-case-id
description: When/how to use this skill. Keep < 200 chars; this drives invocation.
---
```

## Governance

- Changes to `agents/` or `skills/` require **2 reviewers**: one from Platform, one from Security.
- Material changes (new mandatory tool, new gate) must be announced in `#eng-announce` 1 week before merge.
- Quarterly review by Platform team to retire stale skills and refresh tool versions.

## Stack baseline (referenced throughout)

| Layer | Tool |
|---|---|
| Backend | Java 21 + Spring Boot 3.2+ |
| Frontend | React 18 + Node 20 LTS + TypeScript |
| CI/CD | GitHub Actions (OIDC, reusable workflows) |
| Artifacts | JFrog Artifactory (self-hosted) — Maven, npm, Docker virtual repos |
| Secrets | Google Secret Manager (GSM) |
| Runtime | GKE (cloud), OpenShift 4.x (on-prem) |
| Container scan | JFrog Xray + Trivy |
| SAST/SCA | SonarQube, Snyk, OWASP Dependency-Check |
