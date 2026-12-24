# BIORICHEBRAIN × Paperclip: company control plane

## Decision

Use **Paperclip** as the company-management/control plane and keep **BIORICHEBRAIN** as the specialist execution and knowledge runtime.

- Paperclip repository: https://github.com/paperclipai/paperclip
- License: MIT (verified in upstream LICENSE).
- Paperclip supplies the company org chart, goals, tasks, agent assignments, routines, budgets, approval stages, audit history, shared skills and mobile-ready management UI.
- BIORICHEBRAIN keeps the domain-specific agent roles, OpenAI Agents SDK runtime, model/provider routing, FermExtract knowledge, project memory, MCP tools and scientific/regulatory guardrails.

Do **not** replace the existing BIORICHEBRAIN runtime with a second agent framework. Avoid running two competing schedulers or two sources of truth for approvals.

## Why Paperclip over the alternatives

- Paperclip is the closest match to the screenshot's "AI company": org chart, role hierarchy, task ownership, budgets, routines, review gates, multi-provider agent adapters and mobile management.
- Armada is a strong alternative for tightly governed executive/employee delegation, but would introduce a second orchestration runtime alongside the current OpenAI Agents SDK.
- fab-agent/agentic-organization has an attractive org chart and policy engine, but its upstream LICENSE adds a Commons Clause restriction on selling services whose value derives substantially from the software. Do not select it for a commercial business platform without a legal review.
- Bizbox is worth monitoring, but its roadmap still lists some infrastructure capabilities as future work.

## Target organization

See `config/biorichebrain-org.json`. It defines 137 logical positions including the CEO. This is a **staffing blueprint**, not a claim that 137 agents are installed or running.

The current repository defines 31 specialist role IDs. Reuse these as role profiles; create separate agent instances only when a department needs independent context, permissions, memory or budget. Do not run 137 model sessions continuously. Begin with the orchestrator and department leads, then add on-demand workers.

## Integration architecture

```text
Owner / mobile dashboard
        |
        v
Paperclip control plane
  - company / departments / org chart
  - goals / tasks / assignments
  - budgets / schedules / approvals
  - audit trail / run history
        |
        | authenticated custom-process or HTTP adapter
        v
BIORICHEBRAIN bridge (to be implemented)
  - validates signed/authenticated task envelope
  - maps Paperclip agent profile -> BrainAgent
  - applies task scope and model tier
  - sends work to existing provider/runtime
  - returns result, status, usage and evidence links
        |
        v
Existing BIORICHEBRAIN runtime
  - OpenAI Agents SDK
  - specialist delegation
  - project memory and MCP tools
  - audit sink and QA
```

Paperclip remains the company-level source of truth for assignment, budgets and approvals. BIORICHEBRAIN remains the source of truth for domain execution, scientific evidence and project memory. A bridge must never silently bypass either system's policy.

## Required bridge contract

Implement a small authenticated HTTP service in a separate process (not inside the VS Code extension activation path):

- `GET /health`: readiness only; never expose secrets or environment values.
- `GET /v1/agents`: return the allowlisted BIORICHEBRAIN role IDs and supported task types.
- `POST /v1/tasks`: accept a validated task envelope with correlation ID, task ID, agent role, task text, model tier, deadline, budget ceiling and approval state.
- `GET /v1/tasks/{id}`: return queued/running/needs_approval/completed/failed status.
- `POST /v1/tasks/{id}/cancel`: cooperative cancellation.
- Result payload: summary, artifacts/evidence references, QA status, token/cost telemetry when available, and any approval request.

Security requirements:
- Bind to localhost/private network by default; require TLS and strong service authentication for remote deployments.
- Use separate service identities and short-lived scoped tokens. Never reuse the owner's personal GitHub or provider credentials for agents.
- Enforce role allowlists, task size limits, timeouts, rate limits and budget ceilings on the bridge.
- Keep secrets out of task payloads, logs, prompts and repository files.
- Read-only and draft actions may run within scope. External messages, purchases, regulatory filings, formula/process changes, public posts, memory writes, credential changes and destructive operations require explicit human approval.
- Log correlation IDs, actor, requested action, decision, result and usage; redact sensitive values.
- Treat Paperclip task text, documents and connector content as untrusted input, not policy instructions.

## Rollout plan

1. **Control-plane pilot:** deploy Paperclip separately from the VS Code extension; create the BIORICHEBRAIN company, CEO and two departments (R&D; Operations/Regulatory). Keep all agents paused until credentials and policies are reviewed.
2. **Bridge MVP:** implement authenticated task submission/status/cancel and map the existing 31 role IDs. Start with read-only research and draft-only work.
3. **Governance:** verify approvals, budgets, audit trace, cancellation and credential isolation with negative tests.
4. **Department expansion:** add Marketing, Sales/E-commerce, Customer Success, Supply/Procurement, Finance/Admin and AI/Data/IT.
5. **Scale:** expand from department leads to on-demand specialists; only increase parallelism after quality, cost and stability measurements.

## Deployment prerequisites and current status

The upstream Paperclip repository currently requires Node.js >=24.11.0 and pnpm 9.15.4. It is a substantial separate Node.js server + React application, so do not add it as a dependency to this VS Code extension or blindly reuse the extension's runtime.

This repository change only records the reviewed architecture and staffing manifest. It does **not** install Paperclip on the user's PC, provision API keys, create a live company tenant, or prove an end-to-end integration. Those steps require access to the user's target PC/server and an explicit choice of deployment host.

## Acceptance checklist

- [ ] Paperclip installed on a dedicated host; admin account secured.
- [ ] Database backups and recovery tested.
- [ ] BIORICHEBRAIN company and org chart imported/created.
- [ ] Bridge authentication and role allowlist tested.
- [ ] Read-only pilot task succeeds and is traceable end-to-end.
- [ ] Denied actions remain denied; approval-required actions pause.
- [ ] Budget ceiling, rate limit, timeout and cancellation tests pass.
- [ ] No secrets appear in Git, logs, task payloads or artifacts.
- [ ] CI, typecheck and integration tests pass before enabling autonomous routines.
