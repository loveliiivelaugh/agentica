# Agentica
**Agentica: agent hosting service. Cloud agents done for you.**

## Vision
Opinionated, multi‑tenant hosted OpenClaw instances on AWS (EC2) with a managed UI/API/CLI.

## Stack (app template)
- **Frontend:** Vite + React + Zustand
- **Backend:** Bun + Hono + OpenAPI + Zod

## MVP Scope (control plane + infra skeleton)
1. **Control plane API**: orgs/tenants/agents, auth stub, tokens, usage tracking
2. **Provisioning**: Terraform + AMI baking + cloud‑init bootstrap
3. **Runtime image**: OpenClaw + opinionated configs/skills + updater
4. **UI + CLI**: tenant lifecycle + agent status
5. **Logging/Audit**: audit events + basic metrics
6. **Secrets**: per‑tenant secrets in SSM/Secrets Manager

## Architecture (v1)
- **Control Plane**: API (Hono) + DB (Postgres) + auth (Cognito/Auth0)
- **Compute Plane**: EC2 **ASG per tenant** in shared VPC; per‑tenant IAM + SG
- **Observability**: CloudWatch logs/metrics → S3 retention
- **Compliance**: audit trail, least‑privilege IAM, per‑tenant isolation

## Day‑1 Hour‑by‑Hour Plan (example 9a–6p)
1. **09:00–10:00** Repo setup + run FE/BE locally; verify OpenAPI
2. **10:00–11:00** Domain models + Zod schemas + OpenAPI spec
3. **11:00–12:00** Backend scaffolding (CRUD: Org/Tenant/AgentInstance)
4. **12:00–13:00** UI shell (Login mock, Tenants list/detail)
5. **13:00–14:00** Tenant lifecycle wired FE↔BE
6. **14:00–15:00** Provisioning stub (queue job + status polling)
7. **15:00–16:00** Auth stub + API keys
8. **16:00–17:00** Audit trail + event log view
9. **17:00–18:00** Review + backlog for Day 2

## Open Questions
- Isolation level: per‑tenant ASG vs per‑tenant VPC
- DB: shared w/ tenant_id vs per‑tenant DB
- Update model: rolling AMI vs in‑place

## Notes
Build in public. Prioritize SOC2/ISO‑ready controls early.
