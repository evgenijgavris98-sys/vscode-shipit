# BIORICHEBRAIN Company OS — Paperclip blueprint

**Status:** architecture proposal; not installed or runtime-validated  
**Target:** self-hosted control plane for BIORICHEBRAIN's human + AI workforce  
**Primary repository:** `evgenijgavris98-sys/vscode-shipit`

## Decision

Use [Paperclip](https://github.com/paperclipai/paperclip) as the first candidate for the company control plane, not as a replacement for the existing BIORICHEBRAIN agent runtime.

- **Paperclip:** org chart, goals, tasks, assignments, schedules/routines, agent budgets, approvals, audit history and operator dashboard.
- **BIORICHEBRAIN runtime:** domain-specific agents, skills, research/technology workflows, memory and existing approval/audit tools.
- **FreeLLMAPI (optional):** local OpenAI-compatible inference gateway. It is an inference route only; it is not the company OS and does not provide free unlimited model usage.
- **Human owners:** approve external communication, spending, regulatory decisions, product claims, production release, credential access and irreversible changes.

This separation avoids building a second competing agent runtime and keeps BIORICHEBRAIN's existing deny-by-default approval boundary.

## Why Paperclip

The upstream project describes a self-hostable Node.js server + React UI for multi-agent organizations: agents, org charts, goals, tasks, budgets, routines, governance and audit trails. It supports multiple agent runtimes/providers rather than requiring every employee to use one model. The companion `paperclipai/companies` repository provides importable company packages; its README lists 16 example companies, 440+ agents and 500+ skills, including a 54-agent science lab and a 167-agent general agency.

Useful upstream references:
- Core: https://github.com/paperclipai/paperclip
- Company templates: https://github.com/paperclipai/companies
- Scientific template: https://github.com/paperclipai/companies/tree/main/kdense-science-lab
- General agency template: https://github.com/paperclipai/companies/tree/main/agency-agents
- CompanyOS alternative: https://github.com/kortix-ai/CompanyOS

Kortix CompanyOS is a strong alternative for event-driven cloud sessions, shared memory and broad connectors. Do not deploy both control planes initially: evaluate Paperclip first, then compare only if a concrete requirement is missing.

## BIORICHEBRAIN organization — 100 role slots

These are **role definitions**, not a claim that 100 autonomous agents are already running. Begin with a small accountable core; activate specialist seats only when workload, tests and budget justify them.

| Division | Role slots | Scope |
|---|---:|---|
| Executive office & PMO | 6 | CEO/owner liaison, chief of staff, strategy, portfolio, project coordination, independent verifier |
| Science & R&D | 14 | R&D director, literature review, phytochemistry, enzymology, extraction science, liposomes, analytical chemistry, microbiology, biostatistics, patent scouting, raw-material specialists |
| Technology & production | 10 | process engineering, FermExtract technologist, scale-up, equipment, batch records, packaging, stability, manufacturing planning, process data, supplier tech liaison |
| Quality & product safety | 8 | QA lead, QC analyst, specifications, incoming inspection, deviation/CAPA, traceability, risk assessment, complaint safety triage |
| Regulatory & IP | 7 | regulatory lead, EAEU/RF requirements, labeling/claims review, SGR dossier coordination, marking/traceability, trademark/patent coordination, contract review |
| Product & portfolio | 7 | product director, formulation, SKU lifecycle, product economics, consumer requirements, sensory/organoleptic, launch readiness |
| Supply & procurement | 6 | procurement lead, supplier discovery, supplier qualification, raw-material sourcing, logistics, inventory planning |
| Finance & administration | 7 | finance lead, budgeting, cash-flow, unit economics, accounting liaison, contract/admin operations, cost controller |
| Sales & marketplaces | 8 | commercial lead, Ozon, Wildberries, marketplace analytics, B2B sales, CRM/lead qualification, pricing, sales operations |
| Marketing & brand | 8 | marketing lead, brand guardian, content, SEO, performance marketing, design, video, community/social |
| Customer insight & support | 5 | support lead, customer feedback, review analysis, voice-of-customer, knowledge base |
| IT, data & automation | 8 | CTO/DevOps, agent platform, integrations/MCP, data engineering, BI dashboards, security, OCR/document intelligence, automation QA |
| Operations & knowledge | 6 | operations lead, SOP/knowledge manager, document control, training/skills, internal communications, continuity planning |
| **Total** | **100** | |

## First wave: 12 accountable agents

1. Chief of Staff / Orchestrator
2. Strategy & Portfolio Lead
3. R&D Director
4. FermExtract Process Technologist
5. Analytical Chemistry & QC Lead
6. Production / Scale-up Lead
7. Regulatory & Label Guard
8. QA / Independent Verifier
9. Procurement & Supplier Lead
10. Finance / Unit Economics Lead
11. Sales & Marketplace Lead
12. Brand & Marketing Lead

Other specialist seats remain templates or on-demand workers until a real task and budget exist. One task should have one accountable owner; independent review is a separate assignment.

## Operating departments and approval policy

- **Research:** every conclusion records source, date, method, confidence and whether it is a hypothesis, supplier statement, published finding or internally validated result. No agent may fabricate experimental results or imply clinical efficacy.
- **Formulation and production:** agents may draft formulas, process cards and batch plans. Human technologist + QA sign-off required before pilot or commercial production.
- **Regulatory and claims:** agents may research and prepare drafts. Only a qualified human reviewer approves SGR/label/advertising decisions.
- **Commercial:** agents may analyze, prepare drafts and update internal CRM. Sending bulk messages, changing prices, committing spend or publishing content requires configured approval.
- **Finance and procurement:** read-only by default. Payments, orders, refunds, contract acceptance and spending require human approval.
- **IT and credentials:** least privilege; secrets are referenced from a secrets store, never placed in prompts, source files or task comments.
- **All departments:** immutable activity/audit trail, task owner, due date, acceptance criteria, budget ceiling and independent verification for consequential work.

## Integration map

| System | Initial mode | Later mode |
|---|---|---|
| BIORICHEBRAIN runtime | Existing local runtime remains source of agent execution | Paperclip adapter after API and auth contract tests |
| GitHub | Existing linked GitHub access; PRs reviewed by human | Task/PR status sync and controlled dispatch |
| FreeLLMAPI | Optional local inference gateway | Per-agent model routing after quality/cost tests |
| Files / knowledge base | Existing project docs remain authoritative | Curated shared workspace with provenance and access rules |
| Email / calendar / chat | Draft or read-only until connectors are selected | Approved actions, calendar scheduling and notifications |
| Ozon / Wildberries | Research/export only | Marketplace APIs after credential and permission review |
| Finance / accounting | Import/report only | No payments or bookkeeping mutations without approval |

Do not connect all integrations at once. Start with GitHub, a shared project knowledge folder and a notification channel. Add email/calendar and marketplace connectors only after permission scopes, retention and audit logging are tested.

## Rollout plan

### Phase 0 — workstation readiness
- Confirm Linux/Windows/macOS host, Docker availability and Node.js 24.11+ / pnpm 9.15+ if using the current Paperclip quickstart.
- Keep the first Paperclip instance on loopback (`127.0.0.1`); do not expose an unauthenticated service to the public internet.
- Back up workspace and secrets; use unique credentials and restrict file-system access.

### Phase 1 — control plane pilot
- Install Paperclip using its official onboarding flow.
- Create one BIORICHEBRAIN organization and the 12 core role definitions.
- Use mock/test tasks first; connect no production credentials.
- Validate assignment locks, task lifecycle, schedules, budgets, approval gates, audit history and shutdown/recovery.

### Phase 2 — connect existing agents
- Define a versioned adapter contract between Paperclip tasks and BIORICHEBRAIN runtime.
- Map each agent to a least-privilege identity, allowed tools, model route, budget and workspace.
- Add a verifier agent and human approval step for consequential outputs.
- Run a 2-week pilot with 3–5 agents before expanding.

### Phase 3 — department rollout
- Activate role slots based on measured workload, not a target headcount.
- Add connectors in small batches; test revocation, failures, retries, duplicate prevention and audit completeness.
- Review quality, latency, cost per accepted task and human correction rate weekly.

## Acceptance criteria

The system is not considered deployed until all are true:
1. Paperclip is running on the user's own computer/server and the owner can sign in.
2. The BIORICHEBRAIN company package imports successfully.
3. At least one real BIORICHEBRAIN agent completes a task through the control plane.
4. Approval gates block an unapproved external action.
5. Every run records owner, input, output, model/provider, cost (where available), timestamps and result.
6. Restart/recovery and credential revocation are tested.
7. No API keys, personal data or production credentials are committed to Git.

## Important limits

- A company dashboard or an agent count is not evidence that agents are actually doing useful work.
- "100 roles" does not mean 100 always-on model sessions. Most specialist roles should be invoked on demand to control cost and complexity.
- Paperclip installation and integration cannot be completed by editing this GitHub repository alone; it requires access to the target computer/server and an explicit choice of where the service will run.
- No Paperclip installation, connector activation, credential provisioning or production execution has been performed by this blueprint.
