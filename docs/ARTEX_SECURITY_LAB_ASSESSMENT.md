# ARTEX integration assessment — BIORICHEBRAIN security lab

**Decision:** conditional adoption as an isolated security-testing subsystem only.  
**Upstream:** https://github.com/BaaRai/ARTEX  
**License:** AGPL-3.0.  
**Reviewed:** 2026-12-19.  
**Status:** documentation and integration design only; not installed, built, or executed.

## Correct project identity

BaaRai/ARTEX describes itself as a self-hosted, model-agnostic AI autonomous penetration-testing platform. It is not a generic Redis/NATS microservice broker and should not replace BIORICHEBRAIN's main orchestrator. The reviewed upstream architecture is a Go backend, embedded Next.js UI, PostgreSQL, a Norma-based agent runtime, asset and task graphs, worker processes, sandbox/egress controls, and evidence/traffic records.

Model providers include Anthropic, OpenAI-compatible endpoints and Ollama. Model support is through provider/API profiles; it does not mean provider subscriptions or inference are free.

## Suitable BIORICHEBRAIN role

Use ARTEX only as a separately deployed **Security QA / DevSecOps lab** for:
- authorized testing of BIORICHEBRAIN-owned repositories and explicitly owned staging services;
- reviewing our own exposed endpoints and deployment configuration;
- producing evidence-linked security findings and remediation tasks;
- controlled regression checks after changes to our own infrastructure.

Do not use ARTEX for FermExtract scientific research, ingredient efficacy claims, product formulation, regulatory decisions, sales, or general agent orchestration. Those remain in BIORICHEBRAIN's existing domain agents and workflow.

## Integration boundary

ARTEX must remain an isolated service and must not be given:
- BIORICHEBRAIN production secrets, GitHub write tokens, marketplace credentials or supplier/customer records;
- unrestricted network egress or arbitrary target lists;
- permission to deploy fixes, merge PRs, delete assets, or change production configuration;
- automatic approval/turbo mode for real targets.

Initial pilot should use a disposable VM and a dedicated test repository or local mock service with synthetic data. Bind the UI to loopback only, require the first-run setup token and a strong admin password, use current supported release, and keep the runner/sandbox network isolated. Review Docker socket access and sandbox privileges before starting any task.

## Safe pilot workflow

1. Pin a specific official release and image digest; do not use floating `latest` for a repeatable pilot.
2. Read the current INSTALL.md, SECURITY.md, release notes and license; inspect compose files, Docker socket mounts, runner image, egress proxy, default target gates, approval rules and budgets.
3. Build or pull only in a disposable VM. Verify image digests and scan dependencies/images.
4. Start with no LLM key and verify the UI/health endpoint locally; then add a dedicated low-privilege provider profile if required.
5. Create a company/asset scope containing only a local mock target (for example, a deliberately vulnerable test container) and configure explicit allow-list rules.
6. Keep target gate on, turbo off, deny rules enabled, task budgets low, and require human approval for every active test.
7. Verify that worker egress cannot reach the public internet or unrelated LANs; test deny behavior before any authorized staging test.
8. Export a sample evidence-backed report, review false positives, and document the rollback procedure.
9. Only after written owner approval, consider a narrow staging scope. Never test third-party targets without explicit written authorization and scope.

## Model and cost notes

ARTEX can use compatible GPT, DeepSeek, Claude-style and Ollama endpoints, depending on provider/API compatibility. Each hosted provider may incur separate API charges. Ollama can provide local inference without a hosted model API key, but still requires adequate local hardware and downloaded model weights. Local inference is not automatically unlimited or cost-free.

## License and deployment obligations

The upstream repository is AGPL-3.0. Internal evaluation is distinct from distributing a modified copy or providing a modified network service. Before modifying, redistributing, or offering ARTEX as a service, review AGPL-3.0 obligations with counsel and preserve notices/source-offer requirements as applicable. This document is not legal advice.

## Integration with BIORICHEBRAIN

Preferred future pattern:
- BIORICHEBRAIN DevOps / QA Inspector creates a security-review request with a fixed, approved scope.
- A human launches the ARTEX task in the isolated lab.
- ARTEX produces evidence and findings.
- BIORICHEBRAIN imports only the reviewed report through a read-only/manual handoff.
- QA Inspector validates remediation; a human authorizes any code changes, PR merge or deployment.

No direct ARTEX MCP control plane, unrestricted agent-to-agent delegation, or shared credential store is enabled in the first pilot.

## Completion criteria

- [ ] Current release and immutable image digests recorded.
- [ ] AGPL-3.0 obligations reviewed for intended use.
- [ ] Disposable VM and sandbox isolation verified.
- [ ] UI bound to loopback; admin initialization and authentication verified.
- [ ] Test asset allow-list enforced; unrelated targets blocked.
- [ ] Turbo disabled; human approval gate verified.
- [ ] Egress restrictions and runner privileges verified.
- [ ] Synthetic target test produces reproducible evidence.
- [ ] No production secrets or customer/supplier data exposed.
- [ ] BIORICHEBRAIN receives report via a read-only/manual handoff.

## Sources

- https://github.com/BaaRai/ARTEX
- https://github.com/BaaRai/ARTEX/blob/main/INSTALL.md
- https://github.com/BaaRai/ARTEX/blob/main/SECURITY.md
- https://github.com/BaaRai/ARTEX/blob/main/LICENSE
