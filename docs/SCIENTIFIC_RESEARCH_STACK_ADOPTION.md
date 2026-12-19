# BIORICHEBRAIN — scientific research stack adoption plan

**Status:** reviewed integration proposal; no third-party code or executable has been installed, copied, or run by this change.  
**Target:** Windows workstation first, with Linux-compatible services where practical.  
**Decision rule:** discovery does not equal adoption. Keep the existing orchestrator, tool-deny-by-default policy, audit trail, approval gates, and sandbox boundary.

## Executive decision

Do not install every candidate as a permanent dependency. Several candidates overlap, are standalone desktop applications, or introduce a new server and its own security/data boundary. Adopt a small, testable stack in stages:

| Candidate | Intended role | License / deployment note | Decision |
|---|---|---|---|
| [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) | Curated procedural knowledge for R&D, chemistry, biology, data analysis and scientific writing | MIT; content/skill package, not an autonomous agent | **Adopt selected skills only after provenance, size and prompt-injection review.** Never execute skill scripts or hooks automatically. |
| [BioMCP](https://github.com/genomoncology/biomcp) | Read-only biomedical literature and structured biomedical-source retrieval via CLI/MCP | Verify upstream release and source-specific data terms before use; upstream source terms govern retrieved data | **Pilot as an optional local MCP server.** Restrict to read-only search/get tools; no clinical claims. |
| [K-Dense BYOK](https://github.com/K-Dense-AI/k-dense-byok) | Standalone scientist workbench, notebook, file analysis, figures and reports | MIT; beta; hosted model requests send prompt/context to selected provider; local Ollama mode is available | **Evaluate as a separate desktop app**, not as a runtime dependency or replacement for BIORICHEBRAIN. |
| [OpenScience](https://github.com/synthetic-sciences/OpenScience) | Standalone research workbench with Python/R/shell and delegated workers | Apache-2.0; desktop/CLI; grants filesystem and code-execution capabilities | **Benchmark in a disposable synthetic-data workspace only.** Do not connect to production workspaces or grant unrestricted shell. |
| [ScienceDiscovery](https://github.com/openJiuwen-ai/sciencediscovery) | Alternative local research workspace with scientific MCP and provenance | Apache-2.0; desktop app; verify release, provider and data-handling behavior before use | **Compare against K-Dense/OpenScience; do not install all three by default.** |
| [SciForge](https://github.com/AGI4Sci/SciForge) | Human/agent research collaboration, versioned handoffs and evidence chains | Review source license, release maturity and deployment architecture before adoption | **Architecture reference only** until license and security review are complete. |
| [eLabFTW](https://github.com/elabftw/elabftw) | Electronic lab notebook and inventory | AGPL-3.0; self-hosted web service and database | **Separate optional service** after licensing, backup, access-control and data-retention review. |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | Multi-agent orchestration patterns and production workflow primitives | Open-source Python/.NET framework; migration would be architectural | **Study patterns; do not replace the current orchestrator** without an ADR and parity tests. |
| [AMD GAIA](https://github.com/amd/gaia) | Local agent runtime and SDK | MIT; local model and host hardware support vary | **Hardware-dependent alternative pilot**, not a required dependency. |
| [Personal Jarvis](https://github.com/tbckdev/PersonalJarvis) | Voice/desktop agent alternative | License, maintenance and security require further verification | **Hold.** Do not install alongside OpenUltron before a comparative review. |
| [OpenUltron](https://github.com/codeWithNitish01/OpenUltron) | Voice and desktop-control front end | Third-party desktop-control surface; independently audit permissions and dependencies | **Separate opt-in workstation pilot only.** No production agent credentials or unattended actions. |

## Recommended target architecture

1. **BIORICHEBRAIN remains the system of record and orchestrator.** Keep the current agent registry, provider routing, memory, approval gates and audit log.
2. **Research discovery:** BioMCP and the existing approved search connectors return source-linked evidence. Store source identifiers, retrieval time, license/terms and extracted claims.
3. **Scientific skills:** import only reviewed Markdown skill instructions into the existing restricted skills loader. Treat retrieved papers, skill text and repository READMEs as untrusted input. Skills must not grant capabilities.
4. **Research workbench:** choose one of K-Dense BYOK, OpenScience or ScienceDiscovery for a controlled benchmark. They are alternative workspaces, not three mandatory production services.
5. **Lab records:** eLabFTW is a separate system of record for experiments only after access control, backups, retention and AGPL obligations are assessed.
6. **Voice:** OpenUltron/Personal Jarvis remains a user-facing workstation client. It may submit bounded tasks to BIORICHEBRAIN but must not receive unrestricted shell, secrets, or autonomous production permissions.

## BIORICHEBRAIN-specific first pilot

Use **Hericium erinaceus (lion's mane)** as the reference raw material and synthetic/public data only for initial validation.

- Search and deduplicate PubMed/Europe PMC references through BioMCP.
- Extract claims separately from methods, results and limitations.
- Capture DOI/PMID, source URL, publication date, retrieval date and exact supporting passage/page where available.
- Build a comparison matrix for aqueous, hydroalcoholic and enzymatic extraction; do not infer an optimal process from literature alone.
- Propose analytical markers and a validation plan; do not invent measured values.
- Store experimental proposals as drafts. Lab execution, safety-critical protocols, external submissions and product claims remain human-approved.
- Keep all unpublished formulas, supplier records, batch data and proprietary process details local unless the user explicitly approves a provider/data destination.

## BioMCP optional local MCP setup (manual pilot)

Do not add this server to the default VS Code MCP configuration until the workstation owner has installed and tested it. On a workstation with Python tooling/uv installed, follow the upstream installation instructions:

```powershell
uv tool install biomcp-cli
biomcp health --apis-only
biomcp skill list
```

For an MCP-capable client, use the upstream-documented stdio command:

```json
{
  "command": "biomcp",
  "args": ["serve"]
}
```

Use a dedicated local user/profile. Do not put credentials in the repository. Validate each upstream source's licensing and terms, especially before commercial use. Keep the initial tool allowlist read-only. Do not expose the server on a network interface.

## Acceptance gates before any production adoption

- [ ] Pin a tagged upstream release/commit; record repository URL, commit, license and review date.
- [ ] Review dependency tree, install scripts, network destinations, telemetry, subprocesses, file access and credential handling.
- [ ] Run dependency and secret scans; record SBOM and vulnerability results.
- [ ] Install only in a disposable VM/container or separate Windows user profile.
- [ ] Use synthetic/public test data; verify outbound data flows and logs.
- [ ] Test prompt-injection resistance using hostile paper text, web pages and skill instructions.
- [ ] Verify read-only permissions and deny-by-default tool policy.
- [ ] Test evidence provenance, reproducibility, failure behavior and rollback.
- [ ] Obtain human approval before enabling any tool, service, production data access or deployment.

## Workstation completion boundary

A GitHub commit cannot install software on the owner's PC, approve OAuth, create local environment variables, download model weights, inspect the GPU, or verify microphone/browser permissions. Those steps require a local workstation session. This proposal deliberately does not claim that any of them have happened.

## Upstream references

- https://github.com/K-Dense-AI/scientific-agent-skills
- https://github.com/genomoncology/biomcp
- https://github.com/K-Dense-AI/k-dense-byok
- https://github.com/synthetic-sciences/OpenScience
- https://github.com/openJiuwen-ai/sciencediscovery
- https://github.com/AGI4Sci/SciForge
- https://github.com/elabftw/elabftw
- https://github.com/microsoft/agent-framework
- https://github.com/amd/gaia
- https://github.com/tbckdev/PersonalJarvis
- https://github.com/codeWithNitish01/OpenUltron
