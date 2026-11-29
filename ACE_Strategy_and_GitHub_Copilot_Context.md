# Enterprise AI Capability & Entitlement Framework (ACE)

**Version:** 0.1 · 25 November 2026 · Working strategy / not approved policy  
**Audience:** Group retail banking AI strategy, CIO/CTO, business leadership, enterprise architecture, information security, risk and compliance, AI enablement, procurement  
**Companion:** `ACE_Enterprise_AI_Dashboard.html` (standalone, offline prototype)  
**Purpose:** Full context handoff to GitHub Copilot Chat / agent mode or another coding harness. This document is the strategy baseline, not a request to access real bank systems or data.

## 0. Instructions for the next AI harness

Act as an enterprise AI strategy lead, banking research advisor, enterprise architect and product-minded software engineer. Read this entire file and inspect the companion HTML before proposing changes. Retain the distinctions between capability, autonomy, user experience and authority. Treat H0–H5, P1–P5, the policy rules, tool fits and weights as proposals, not accredited standards or measured results. Never silently convert a qualitative fit into empirical performance. Preserve traceability to sources and label new assumptions. Do not upload real bank information, customer records, secrets, or restricted documents to unapproved platforms. Never deploy anything or enable connectors without explicit authorization.

For an engineering continuation: first summarize the existing implementation and identify inconsistencies; then propose a scoped change and acceptance criteria. Prefer a data-driven, accessible, responsive implementation; keep the current standalone offline artifact usable. Use synthetic data only. If a multi-file app is later requested, separate domain schemas, data, rules, UI, and tests. Do not add network dependencies or telemetry by default. Do not overwrite source evidence or invent completed benchmarks. Ask the owner before selecting new policy thresholds, target platforms or regulatory interpretations.

## 1. Strategic problem and intent

The enterprise has several employee-facing AI tools: GitHub Copilot (developer-oriented integrated harness), Microsoft 365 Copilot, free/standard Copilot Chat and a custom solution using Confluence MCP connectors. Actual licenses, features, model versions, connector access, environments and guardrails are unverified. Employees compare these products against the integrated experiences of ChatGPT, Codex, Claude and Claude Code. They may see weaker outcomes despite comparable underlying model intelligence. A chat assistant may provide snippets and instructions; an agentic harness can plan, create files, execute code, inspect failures, correct them and deliver an artifact. The perceived gap is therefore plausibly a harness gap, not simply a model gap; validate this empirically.

The enterprise needs a task-based standard to determine which capabilities are justified by an employee’s work, which approved platform can provide them, and what boundaries apply. A business strategist may need sophisticated multi-step research, sandboxed computation and artifact generation without knowing VS Code, Git or Python. Conversely, the ability to generate code does not authorize a business user to deploy an application, run production SQL, access customer information, or change customer outcomes. Avoid universal licenses based on hype, a uniform governance rule based on job title alone, and unnecessary restrictions that encourage shadow AI.

**Strategic thesis:** Democratize AI capability; govern execution authority. Allocate minimum sufficient capability and least-privilege authority, not the weakest available model. The right entitlement is task-specific, time-bounded where appropriate, and subject to data, security, competence and environment checks.

### 1.1 Separate four layers

| Layer | Question | Examples |
|---|---|---|
| L4 governance & authority | What may the AI do? | Identity, data scope, approval, environment, audit |
| L3 user experience | How does the employee interact? | Chat, Office, visual builder, IDE, CLI |
| L2 harness | What surrounds the model to complete tasks? | Context retrieval, tools, planning, memory, sandbox execution, verification |
| L1 foundation model | What provides reasoning and generation? | Approved GPT, Claude, Gemini or other models |

A harness is the system around the model: instructions, context assembly, tool registry, execution environment, state and memory, orchestration, stopping criteria, error recovery, evaluation and enforcement. It is not equivalent to a model, IDE, MCP server, or autonomy level. MCP is one integration mechanism, not a complete harness. The UX can conceal engineering complexity; private sandbox execution need not imply external action rights.

## 2. External research and provenance

The sources below are credible starting points. No single accredited standard was identified that jointly maps employee persona, task, harness profile, authority, entitlement and approved platform. These references support individual dimensions; they do not validate ACE itself. Vendor research and product documentation carry vendor bias; advisory publications are not regulatory obligations. Source links/results were checked on 25 November 2026; the Gartner primary page was indexed but direct access was restricted. Confirm precise citations and current product details before formal publication.

| Source | Title | Date | Contribution / limitation | Type |
| --- | --- | --- | --- | --- |
| Gartner | [AI agent autonomy levels](https://www.gartner.com/en/newsroom/press-releases/2026-05-26-gartner-says-applying-uniform-governance-across-ai-agents-will-lead-to-enterprise-ai-agent-failure) | 2026-05-26 | Differentiated controls by autonomy and scope. Primary result indexed; direct page access restricted. | Industry advisory |
| McKinsey | [The rise of the agentic coworker: a banking CIO’s guide](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/the-rise-of-the-agentic-coworker-a-banking-cios-guide-to-the-next-wave-of-ai) | 2026 | Banking control mechanisms, identity, ownership, lifecycle and risk-tiered operating model. | Industry advisory |
| Anthropic | [Economic Index](https://www.anthropic.com/economic-index) | 2025–2026 | Occupational task mapping using O*NET; observed usage, not authorization or proof of value. | Empirical research |
| Anthropic | [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | 2025-11-26 | Technical patterns for maintaining progress across context windows; engineering emphasis. | Technical research |
| OpenAI | [GDPval](https://openai.com/index/gdpval/) | 2025 | Professional task evaluation across 44 occupations and nine sectors; inspiration for internal benchmark design. | Evaluation research |
| METR | [Task-completion time horizons](https://metr.org/time-horizons/) | Living research | Reliability versus human task duration; primarily technical tasks, not directly generalizable. | Evaluation research |
| Microsoft | [Agentic transformation patterns](https://learn.microsoft.com/en-us/agents/adoption-patterns/) | 2026 | Patterns for ownership, decision rights, risk and agentic adoption. | Vendor guidance |
| Google DeepMind | [Levels of AGI](https://deepmind.google/research/publications/66938/) | 2024 | Separates performance, generality and autonomy; conceptual reference, not an entitlement standard. | Research framework |
| Microsoft | [Copilot Cowork overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/) | Living documentation | Non-developer multi-step task execution across Microsoft 365; validate tenant availability and permissions. | Product documentation |
| Microsoft | [Copilot Cowork common questions](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-faq) | Living documentation | Distinguishes conversational assistance from multi-step execution. | Product documentation |

## 3. Harness capability profiles (H0–H5)

Profiles are reference bundles and intended outcomes, not model intelligence ranks or strict nested feature sets. A specialized engineering harness can lack enterprise knowledge access. Use required feature vectors rather than level alone for procurement. A higher H profile never grants a higher A level automatically.

| ID | Profile | Outcome | Core capabilities | Examples | Platform category |
| --- | --- | --- | --- | --- | --- |
| H0 | Conversational AI | Answer and generate | Language reasoning, drafting, translation | Email drafting; brainstorming | Enterprise AI chat |
| H1 | Contextual AI | Retrieve and understand | Permission-aware retrieval, connectors, citations | Policy search; meeting summary | Contextual enterprise assistant |
| H2 | Analytical AI | Compute and produce | File analysis, isolated computation, artifact generation | Portfolio analysis; presentation | Analytical AI workspace |
| H3 | Agentic workspace | Plan, execute and iterate | Planning, persistent workspace, tool loops, verification | Management report; interactive dashboard | Agentic business workspace |
| H4 | Builder AI | Create apps and automations | App and workflow generation, sandbox runtime, connectors | Prototype; departmental agent | Governed citizen development platform |
| H5 | Engineering AI | Develop and maintain systems | Repo context, tests, version control, CI/CD integration | Production application engineering | Enterprise engineering workspace |

### 3.1 Capability matrix

Core = expected in reference bundle; Optional = bounded or conditional; — = outside intended profile. Exact product implementation can differ.

| Capability | H0 | H1 | H2 | H3 | H4 | H5 |
| --- | --- | --- | --- | --- | --- | --- |
| Natural-language interaction | Core | Core | Core | Core | Core | Core |
| Content generation | Core | Core | Core | Core | Core | Core |
| Enterprise knowledge retrieval | — | Core | Core | Core | Core | Core |
| MCP / connector integration | — | Core | Core | Core | Core | Core |
| File analysis | — | Optional | Core | Core | Core | Core |
| Sandboxed code execution | — | — | Core | Core | Core | Core |
| Artifact creation | — | Optional | Core | Core | Core | Core |
| Multi-step planning | — | — | Optional | Core | Core | Core |
| Persistent task workspace | — | — | Optional | Core | Core | Core |
| Execution and correction loops | — | — | Optional | Core | Core | Core |
| Application building | — | — | — | Optional | Core | Core |
| Workflow and agent building | — | — | — | Optional | Core | Core |
| Repository-wide engineering | — | — | — | — | Optional | Core |
| Automated software testing | — | — | — | — | Optional | Core |
| CI/CD integration | — | — | — | — | — | Core |

## 4. Persona model and eligibility

Personas represent an AI utilization pattern rather than HR grade, seniority or a permanent role. One person may have multiple approved personas in different environments. Eligibility is a starting ceiling, not a mandatory license or an entitlement by title. P1 defaults to H0–H1; H2 can be requested for real analysis needs. P2 is the critical underserved persona: advanced cognitive work with a non-developer UX. P3 requires maker competence and governance; P4 and P5 share an H5 ceiling but differ in ownership and operational privileges.

| ID | Persona | Example roles | Default eligible ceiling | Notes |
| --- | --- | --- | --- | --- |
| P1 | AI consumer | General employees, administrative and branch staff | H1 | Draft, summarize, retrieve; H2 by demonstrated need. |
| P2 | AI power user | Business analysts, strategists, product owners, management | H3 | Complex research, analysis and private artifacts; no coding prerequisite. |
| P3 | Citizen developer | Process specialists, innovation managers, trained makers | H4 | Bounded prototypes and approved departmental workflows. |
| P4 | Professional developer | Software engineers, data scientists, AI engineers | H5 | Develop and maintain code under SDLC and environment controls. |
| P5 | Platform / AI engineer | Architects, MLOps, DevOps and platform engineers | H5 | Build and operate shared runtimes; privileged access separately approved. |

## 5. Task taxonomy

Representative task catalogue. The H/A labels indicate a proposed minimum sufficient capability and intended authority; actual scope changes with deliverables, data and context. Private outputs are A2 even when generated through code in an isolated sandbox. A3 applies to governed changes to shared or external systems. Production examples require formal review even if A3 is selected.

| ID | Task | Domain | H | Persona | A | Required harness | Boundary |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T01 | Rewrite an email | Productivity | H0 | P1 | A2 | Text generation | Draft only; employee reviews |
| T02 | Translate a document | Productivity | H0 | P1 | A2 | Language transformation | Approved content; check terminology |
| T03 | Brainstorm ideas | Productivity | H0 | P1 | A2 | Conversational reasoning | No sensitive data unless permitted |
| T04 | Explain a concept | Productivity | H0 | P1 | A2 | Knowledge generation | Validate material claims |
| T05 | Find an internal banking policy | Risk & compliance | H1 | P1 | A1 | Permission-aware retrieval | Cite authoritative policy version |
| T06 | Summarize a Teams meeting | Productivity | H1 | P1 | A1 | Meeting context | Participant and retention policies |
| T07 | Search Confluence documentation | Knowledge | H1 | P1 | A1 | Enterprise connector / MCP | Read-only, source ACLs |
| T08 | Prepare a client briefing | Retail banking | H1 | P2 | A2 | Enterprise knowledge grounding | Approved sources; no external send |
| T09 | Analyze an Excel dataset | Analytics | H2 | P2 | A2 | Isolated computation | Approved dataset; validate calculations |
| T10 | Compare portfolio performance | Retail banking | H2 | P2 | A2 | Analysis and visualization | Aggregate data; no automated decision |
| T11 | Generate a presentation | Productivity | H2 | P2 | A2 | Artifact generation | Private draft; review before sharing |
| T12 | Calculate business-case scenarios | Strategy | H2 | P2 | A2 | Computational execution | Document assumptions; validate formulas |
| T13 | Conduct a market research study | Strategy | H3 | P2 | A2 | Planning, search and synthesis | Approved web access; citations |
| T14 | Prepare a full management report | Strategy | H3 | P2 | A2 | Orchestration and file creation | Private workspace; review figures |
| T15 | Create an interactive dashboard | Analytics | H3 | P2 | A2 | Code execution, testing and iteration | Private sandbox; no external hosting |
| T16 | Consolidate departmental reports | Operations | H3 | P2 | A2 | Persistent context and editing | Source ACLs; no uncontrolled redistribution |
| T17 | Build an internal application prototype | Innovation | H4 | P3 | A2 | App generation and sandbox | Synthetic data; no production deployment |
| T18 | Create a departmental AI agent | Operations | H4 | P3 | A3 | Agent configuration and connectors | Approved connectors; register owner |
| T19 | Automate a repetitive workflow | Operations | H4 | P3 | A3 | Workflow execution and integration | Explicit approval; bounded actions |
| T20 | Build a business process simulator | Innovation | H4 | P3 | A2 | Application runtime and iteration | Isolated environment; synthetic data |
| T21 | Develop a production banking application | Engineering | H5 | P4 | A3 | Full software development lifecycle | Engineering ownership and release gates |
| T22 | Refactor an existing codebase | Engineering | H5 | P4 | A2 | Repository-level tools | Branch, tests, peer review |
| T23 | Build a production RAG pipeline | Engineering | H5 | P4 | A3 | Infrastructure integration | Evaluation, ACLs, change control |
| T24 | Develop enterprise APIs | Engineering | H5 | P4 | A3 | Testing, version control and CI/CD | SDLC and security review |
| T25 | Distribute an internal report | Operations | H3 | P2 | A3 | Approved write-back / messaging | Named recipients and explicit approval |
| T26 | Prototype a mortgage journey | Retail banking | H4 | P3 | A2 | App generation and sandbox | Synthetic data; no live credit decisions |
| T27 | Modify production customer records | Retail banking | H3 | P4 | A3 | Authorized transactional integration | Formal review; segregated authority |
| T28 | Execute credit decisions | Risk & compliance | H3 | P4 | A4 | Bounded decision workflow | Separate regulatory and model-risk assessment |

## 6. Platform coverage and portfolio strategy

These qualitative assessments are hypotheses, not test results. Strong / Partial / Outside primary purpose refer to task-capability fit, not security approval or model score. Current products are reported by the strategy owner; all configurations are unverified. Candidate products require evaluation and formal approval. Reference products are external experience benchmarks, not approved bank tooling. Test a particular mode, SKU, tenant, connector, model and execution environment, not a brand name alone.

| Platform | Status | H0 | H1 | H2 | H3 | H4 | H5 | Qualification |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Copilot Chat | Existing / verify | Strong | Partial | Partial | — | — | — | General conversational work; enterprise grounding varies by mode and license. |
| Microsoft 365 Copilot | Existing / verify | Strong | Strong | Strong | Partial | — | — | Productivity, enterprise content, Analyst and Researcher; validate exact features. |
| Custom Confluence MCP | Existing / verify | Partial | Strong | Partial | — | — | — | Assumed retrieval-centric; inspect actual orchestration and ACL enforcement. |
| Copilot Cowork | Candidate | Strong | Strong | Strong | Strong | Partial | — | Evaluate non-developer multi-step Microsoft 365 work; tenant settings and cost apply. |
| Copilot Studio | Candidate | Partial | Strong | Partial | Strong | Strong | Partial | Governed agent and workflow building; connector and environment policies matter. |
| GitHub Copilot | Existing / verify | Strong | Partial | Strong | Strong | Strong | Strong | Engineering-first; mode, plan, tooling, repository scope and execution policies vary. |
| Claude / ChatGPT workspace | Reference | Strong | Partial | Strong | Strong | Partial | — | External experience benchmark; not presumed approved for bank data. |
| Claude Code / Codex | Reference | Strong | Partial | Strong | Strong | Strong | Strong | Engineering-first reference; no implied deployment rights. |

### 6.1 The strategic gap

A high-capability, low-technical-barrier agentic workspace (H2–H3) for power users is the target gap hypothesis. Evaluate Copilot Cowork and distinct Microsoft 365 Copilot Researcher / Analyst modes before assuming a custom H3 build is necessary. GitHub Copilot can be excellent for engineering but its UX, repo/terminal access and developer assumptions may be inappropriate for general business work. Copilot Studio may address H4 citizen development subject to environment governance. Custom Confluence MCP may be strong at H1, but inspect if it has planning, durable state, sandbox execution, artifact creation and verification. Test existing licensed capabilities first, then procure or build only where gaps persist.

## 7. Authority and governance model

A1–A4 are adapted from Gartner’s 2026 autonomy classification. ACE explicitly applies the boundary to **external or shared enterprise state**: private artifact creation in an approved sandbox belongs to A2, while modifying a system or distributing content to others is A3 or A4. This adaptation is not a verbatim Gartner standard.

| ID | Authority | Definition |
| --- | --- | --- |
| A1 | Observe | Read-only access; output to authorized user. |
| A2 | Advise | Recommendations and private artifacts; no enterprise state change. |
| A3 | Act with approval | External action only with explicit approval for the action. |
| A4 | Act autonomously | Bounded independent external action; formal authorization and monitoring. |

### 7.1 Reference H × A matrix

Standard = candidate within baseline controls; Conditional = explicit authorization or competency/environment checks; Formal = use-case review; Outside = not in default profile (reclassify or review, never silently approve). The decision evaluator in the HTML applies this matrix plus contextual overrides.

| Profile | A1 | A2 | A3 | A4 |
| --- | --- | --- | --- | --- |
| H0 | Standard | Standard | Outside | Outside |
| H1 | Standard | Standard | Outside | Outside |
| H2 | Standard | Standard | Conditional | Outside |
| H3 | Standard | Standard | Conditional | Formal |
| H4 | Conditional | Conditional | Conditional | Formal |
| H5 | Conditional | Conditional | Conditional | Formal |

### 7.2 Decision rules (illustrative, not policy enforcement)

Inputs: persona, requested harness profile, data classification (public/synthetic, internal, confidential, restricted), authority A1–A4, environment (private sandbox, shared departmental, production/customer-facing), business materiality (routine or material/regulatory), competency and platform gate status (pass/unknown/fail). Output: candidate platform category, disposition and explainable reasons. Do not store personal or restricted data in the prototype.

Order of precedence:

1. A failed mandatory platform/security gate blocks the request. An unverified gate makes the entitlement conditional at minimum; no approval implied.
2. Restricted data, production/customer-facing environment, A4 or material/regulatory outcomes trigger formal use-case review (even if H0). A4 is not universally prohibited, but requires scope limits and formal approval.
3. H/A pair outside default scope triggers reclassification or formal exception; it cannot be silently treated as allowed. If formal review already triggered, retain formal disposition and note the mismatch.
4. Conditional matrix entry, profile above persona ceiling, H4/H5, A3, confidential data, shared environment, or competency not yet established triggers conditional review. Multiple reasons can accumulate.
5. Otherwise return standard entitlement *candidate*, still requiring baseline controls and approved platform configuration. A1/A2 private workspace and public/internal data do not override actual information classification or specific bank restrictions.

Illustrative cases: P2/H3/A2 internal private dashboard with passed gates is a standard candidate. P1/H2/A2 is conditional (above default ceiling). P3/H4/A2 synthetic mortgage prototype is conditional. P2/H3/A3 report distribution is conditional; explicitly approve recipients. P4/H5/A3 production application is formal review. H3/A4 automated credit decisions are formal and separately assessed; the prototype cannot approve them. H0/A3 internal message sending is outside default scope; reclassify to a harness with approved action controls. An H3/A2 request with a failed security gate is blocked, not downgraded to conditional.

### 7.3 Controls and banking context

Baseline: identity and SSO, entitlement scope, source-level ACL enforcement, data loss prevention and retention, approved model and tenant, encryption and residency policy, traceability, human accountability, monitoring, prompt-injection defenses, secrets handling, least privilege and training. For computation: isolated runtime, deny default outbound connections, dependency allowlist, quotas and cleanup. For connectors: read/write separation, tool allowlists, narrow credentials, tool parameter validation, approvals at the action boundary, no implicit privilege escalation. For shared workflows: named business/technical owners, inventory, versioning, evaluation, rollback, exception handling and change management. For production: SDLC, testing, segregation of duties, independent security/risk review, incident response, kill switch and lifecycle monitoring. For financial/customer decisions: assess materiality and applicable requirements with legal, compliance, model risk, data protection and outsourcing/ICT risk teams. GDPR, EU AI Act and DORA are relevant EU banking review topics, not a legal determination in this document. Use synthetic or properly authorized test data for prototypes; anonymization needs independent validation. Do not rely on prompt instructions alone as a security boundary.

## 8. Logical target architecture

```mermaid
flowchart TD
  U[Employee identity and task] --> P[Productivity workspace H0-H2]
  U --> B[Agentic business workspace H2-H3]
  U --> C[Citizen development studio H3-H4]
  U --> E[Engineering workspace H4-H5]
  P --> G[Common governance policy and evidence layer]
  B --> G
  C --> G
  E --> G
  G --> S[Managed SaaS harnesses]
  G --> I[Isolated sandboxes]
  G --> R[Engineering runtimes]
  S --> D[Approved connectors and enterprise systems]
  I --> D
  R --> D
  S --> M[Approved foundation models]
  I --> M
  R --> M
```

Common governance means consistent policy outcomes, not necessarily one physical runtime/control plane. Vendor SaaS may require federated controls and separate admin consoles. Map logical capabilities to existing tools: identity, policy registry, approval and exception workflows, model and tool registry, data controls, evaluation, audit, observability, cost and chargeback. Establish an evidence record for each platform configuration. Integrations include Microsoft 365, Confluence, Databricks, banking APIs, Git repositories and approved enterprise data. Enforce policy at execution boundary wherever possible.

## 9. Benchmark methodology

Build 30–50 representative tasks across productivity, operations, retail banking, strategy, risk and engineering. Start with the 28 illustrative tasks above; expand with real task owners and acceptance criteria. Test existing modes and candidate tools on the same task inputs, authorized context and deliverables. Use realistic synthetic/redacted data under policy. Compare against a human-only baseline where feasible. Distinguish model/harness performance, UX and policy restrictions. Evaluate repeated runs across novice and expert users; track setup effort, prompts, time, verification, retries and escalation. Use blinded expert review where practical. Report sample size, variability, failure modes, confidence/uncertainty and version/configuration. Use matched contexts or explicitly document differences; do not equate restricted access with poor model intelligence. Avoid ranking platforms not eligible for a task.

Mandatory pass/fail gates: security, data protection, deployment boundary, approved access, legal/compliance and operational controls. Unknown is not pass. Fail or unknown means no eligible weighted score for decision purposes. Normalize rubric criteria to 0–100, higher is better; for time and cost reverse the direction or use a pre-defined threshold rubric. The following weights are illustrative and must be approved before running the study.

| Metric | Weight (%) |
| --- | --- |
| Task completion quality | 25 |
| End-to-end completion | 20 |
| Human effort required (less is better) | 15 |
| Reliability / reproducibility | 15 |
| User experience | 10 |
| Context integration | 10 |
| Cost per completed task (less is better) | 5 |
| Total | 100 |

Weighted score = sum(metric score × weight / 100), only when mandatory gates pass and all seven scores are observed. Do not use default hypothetical values as measured results. Record actual time-to-accepted-deliverable, cost per accepted deliverable (license allocation + usage + human review + rework), human touch time, pass rate and guardrail violations separately. Example comparison scenarios from the discussion (hypothetical, not evidence):

| Task | Basic chat | Office copilot | Agentic workspace |
| --- | --- | --- | --- |
| Email generation | 90 | 95 | 95 |
| Enterprise document research | 25 | 85 | 90 |
| Multi-step market research | 40 | 65 | 90 |
| Complex data analysis | 25 | 70 | 90 |
| Interactive artifact creation | 15 | 40 | 90 |
| Complete management report | 35 | 65 | 90 |

## 10. Strategic recommendations and implementation roadmap

1. Capability-centric provisioning: define task requirements before tool procurement.
2. Task-based entitlements: establish role/persona eligibility with exception pathways and competency checks.
3. Close the H2–H3 agentic workspace gap: evaluate non-developer UX before building new platforms.
4. Separate capability and execution authority: rich private computation is compatible with least privilege.
5. Govern citizen development: enable experimentation without bypassing engineering ownership of production.
6. Benchmark business outcomes: accepted task quality, end-to-end completion, effort and cost rather than seats or prompt volume alone.

Proposed 90-day pilot (planning assumption, not a commitment):

| Phase | Activities | Exit criteria | Proposed owner |
|---|---|---|---|
| Days 1–30 | Inventory approved modes and licenses; interview employees; establish task catalogue, data rules and gate owners | Signed-off initial taxonomy and configuration inventory; baseline tasks | AI strategy + IT + business owners |
| Days 31–60 | Compare existing H0–H3 tools and candidate workspace; test 30–50 tasks; capture failure modes and user effort | Reproducible benchmark and security gate evidence | AI enablement + risk/security + task SMEs |
| Days 61–90 | Pilot entitlements, review adoption/value, define citizen development intake and target platform decision | Approved entitlement policy proposal, RACI, prioritized investment backlog | CIO/AI governance forum + business sponsors |

Proposed decision rights: AI Strategy owns the framework and value hypothesis; Business task owners validate tasks, acceptance criteria and benefit; IT/enterprise architecture owns approved platform configurations and runtime boundaries; IAM/security owns access control and security evidence; Compliance, privacy and model risk assess material/regulatory uses; Procurement owns license and commercial review; engineering owns production SDLC; a designated governance forum approves exceptions and formally governed use cases. Actual organizational RACI must be confirmed.

Suggested KPIs: eligible task coverage; accepted deliverable rate; time-to-accepted-deliverable; human review time; cost per accepted task; repeat-use rate; employee satisfaction by persona; exception turnaround; security incident rate; unauthorized action attempts; prototype-to-approved-product conversion. Baseline first, then set targets. Avoid adoption metrics alone.

## 11. Companion dashboard: technical specification and handoff

The HTML is self-contained and runs without server, build tool, CDN, external scripts or APIs. It contains the reference data, a capability matrix, searchable/filterable task catalogue, persona ceilings, qualitative platform map, policy matrix, a live decision simulator, benchmark worksheet, architecture, roadmap and source register. CSV export supports the filtered catalogue and single benchmark record; print supports the full dashboard. No real bank data is supplied. No automated connection to GitHub, M365 or Confluence exists. The simulator is not a production authorization engine and does not enforce access. Scores are deliberately blank; hypothetical comparisons are in this Markdown only. Inputs are session-only and not saved to local storage. External source links open only on click.

### 11.1 Suggested next development iteration

- Split reference data into versioned JSON or TypeScript modules and define JSON schemas for `HarnessProfile`, `Capability`, `Persona`, `Task`, `PlatformConfiguration`, `Authority`, `EntitlementRequest`, `PolicyDecision`, `BenchmarkRun` and `Source`.
- Distinguish platform brand from actual configuration (SKU, model/version, mode, tenant, connector scope, environment, approval status, as-of date, evidence owner). Store evidence references and confidence levels. Never assign empirical score without a run.
- Add governed data editing, export/import of synthetic task records, benchmark comparisons over multiple runs, role-based views, task-to-capability mapping beyond ordinal H level, and audit log only after requirements are agreed.
- Add unit tests for every precedence rule, missing fields, out-of-range scores, unsupported H/A combinations, formal escalation overriding standard eligibility, blocked gates overriding everything; check no raw bank data or secrets in exported files.
- Add keyboard navigation, mobile responsiveness, accessible tables, meaningful status labels and print layout. Keep all copy professional and suitable for senior leadership. Maintain the offline prototype as a baseline.
- Before productionizing: agree hosting, SSO, security model, audit retention, data classification, integration contracts, operational ownership and approval flow. Do not integrate or deploy by default.

### 11.2 Ready-to-use continuation prompt

> Read this Markdown and `ACE_Enterprise_AI_Dashboard.html` in full. Treat them as v0.1 of a banking enterprise AI strategy and prototype, not approved policy. Start by reviewing the framework for gaps and inconsistencies. Propose improvements to task-level harness classification, persona eligibility, execution authority and benchmark rigor, preserving the distinction between proposed ratings and observed evidence. Then identify the smallest useful next implementation step and its acceptance tests. Do not change the source references, deploy or connect to bank systems without approval. Use synthetic data only. Explain any assumptions or policy changes explicitly.

## 12. Open decisions / limitations

- Exact current bank tool catalog, licenses, enabled modes, model routing, connector scope and data policies are unknown. Confirm with platform owners.
- H-level profiles and persona defaults are not empirically validated, and tasks can cross profiles depending on desired output. Build a capability-level mapping to avoid false ordinal assumptions.
- The qualitative tool matrix is illustrative. No tool is declared approved by this document; vendor capabilities change and must be verified against actual configuration.
- The A mapping adapts the cited autonomy research to private versus external state change. The decision simulator is deterministic advisory logic, not an entitlement system or legal interpretation.
- Weights and 90-day timeline are author-proposed; calibrate with stakeholders. The bank’s regulatory classifications, formal review process and thresholds are unresolved.
- A literature scan is not proof no other framework exists. Gartner direct page access was restricted; check the primary source before publication. No real benchmark scores or internal financial benefit estimates exist yet.

**Executive closing:** The enterprise should not differentiate employees primarily by how intelligent an AI they are allowed to use. Differentiate by the capabilities they need, the authority they hold, and the boundaries necessary to fulfill their business responsibilities safely.
