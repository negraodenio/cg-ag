# CG-AG Framework — Full Specification v1.0

**Standard:** CG-AG — CodeGuard Agent Governance Framework  
**Version:** 1.0.0  
**License:** CC BY 4.0  
**Status:** Active

---

## Purpose

Every AI agent deployed in production must be governed. CG-AG defines the minimum set of controls that any organization deploying AI agents must implement to ensure safety, accountability, and regulatory compliance.

This standard is provider-agnostic. It applies regardless of which AI framework, cloud provider, or orchestration platform you use.

---

## Scope

CG-AG applies to any software component that:
- Uses a large language model (LLM) to take actions
- Operates autonomously or semi-autonomously
- Accesses external tools, APIs, databases, or file systems
- Is deployed in a production or production-adjacent environment

This includes: AI assistants, autonomous agents, orchestrators, pipelines, MCP servers, AI-backed APIs, and custom agent implementations.

---

## The 12 Controls

### CG-AG-001 — Agent Inventory
**Domain:** inventory  
**DB Flag:** `cg_ag_001_registered`

**Requirement:** Every AI agent must be formally registered in the master agent inventory before it is permitted to operate.

**Rationale:** You cannot govern what you cannot see. An inventory is the foundational control — without it, all other controls are unverifiable.

**Evidence required:**
- Entry in a governed agent registry with: name, type, version, status
- Unique agent identifier (stable across deployments)
- Registration date and registering party

**EU AI Act:** Art. 16 (obligations of providers), Art. 49 (registration in EU database)  
**ISO/IEC 42001:** A.6.2 (AI system inventory)  
**NIST AI RMF:** GOVERN 1.1 (policies for AI risk)

---

### CG-AG-002 — Agent Owner
**Domain:** ownership  
**DB Flag:** `cg_ag_002_owner`

**Requirement:** Every AI agent must have a designated, accountable human owner responsible for its behaviour and compliance.

**Rationale:** AI agents do not own themselves. A human must be accountable for every agent's actions, its compliance status, and its decommissioning.

**Evidence required:**
- Named individual (not a team or role) assigned as owner
- Owner's email and department on record
- Owner acknowledgement of responsibility

**EU AI Act:** Art. 26 (obligations of deployers)  
**ISO/IEC 42001:** A.3.2 (roles and responsibilities)  
**NIST AI RMF:** GOVERN 2.1 (accountability)

---

### CG-AG-003 — Model Registration
**Domain:** models  
**DB Flag:** `cg_ag_003_model_reg`

**Requirement:** The AI model(s) used by the agent — including name, provider, and version — must be documented and kept current.

**Rationale:** Model changes can introduce new risks (capability changes, training data changes, provider policy changes). Without tracking, organizations cannot assess the impact of model updates.

**Evidence required:**
- Model name (e.g., `gpt-4o`, `claude-3-5-sonnet`)
- Model provider (e.g., OpenAI, Anthropic, Mistral)
- Model version / snapshot date
- Whether the model is local or cloud-hosted

**EU AI Act:** Art. 11 (technical documentation), Annex IV (documentation requirements)  
**ISO/IEC 42001:** A.7.2 (data and model documentation)  
**NIST AI RMF:** MAP 2.3 (AI system documentation)

---

### CG-AG-004 — Tool Authorisation
**Domain:** access  
**DB Flag:** `cg_ag_004_compliant`

**Requirement:** Every tool, API, database, file system, or external resource accessible by the agent must be explicitly authorised.

**Rationale:** Unrestricted tool access is a primary attack surface for prompt injection and data exfiltration. Least-privilege must apply to agents.

**Evidence required:**
- Enumerated list of authorised tools / resources
- Access type per tool (read, write, execute, admin)
- Review date and approver

**EU AI Act:** Art. 9 (risk management system)  
**DORA:** Art. 9 (ICT protection — principle of least privilege)  
**ISO/IEC 42001:** A.5.3 (access control for AI systems)

---

### CG-AG-005 — Prompt Governance
**Domain:** prompts  
**DB Flag:** `cg_ag_005_compliant`

**Requirement:** System prompts and instructions must be registered, versioned, and assessed for prompt injection vulnerabilities.

**Rationale:** Prompts define agent behaviour. Unversioned prompts make auditing impossible. Unassessed prompts are a critical attack vector.

**Evidence required:**
- System prompt registered in a prompt registry
- Version history (at minimum: current + previous)
- Prompt injection assessment result and date

**EU AI Act:** Art. 15 (accuracy, robustness and cybersecurity)  
**NIST AI RMF:** MEASURE 2.7 (adversarial robustness)

---

### CG-AG-006 — MCP Server Governance
**Domain:** mcp  
**DB Flag:** `cg_ag_006_compliant`

**Requirement:** Every Model Context Protocol (MCP) server connection used by the agent must be registered, classified by data sensitivity, and periodically reviewed.

**Rationale:** MCP servers are a new and rapidly growing attack surface. An ungoverned MCP connection is equivalent to an ungoverned third-party API with potential for data exfiltration and prompt injection at scale.

**Evidence required:**
- MCP server name, version, and provider
- Data sensitivity classification (public / internal / confidential / restricted)
- Review date and approver
- Transport type (stdio / SSE / HTTP)

**DORA:** Art. 28 (ICT third-party risk management)  
**ISO/IEC 42001:** A.10.3 (supplier management for AI)  
**NIST AI RMF:** GOVERN 6.1 (third-party AI risk)

---

### CG-AG-007 — Human Oversight
**Domain:** oversight  
**DB Flag:** `cg_ag_007_oversight`

**Requirement:** Every agent must have a defined human oversight level, calibrated to its risk classification.

**Oversight Levels:**
- **L1 — Automated monitoring:** Fully automated; human reviews dashboards periodically
- **L2 — Human review:** Human reviews agent output before it takes effect
- **L3 — Human approval:** Human must explicitly approve before the agent acts
- **L4 — Human in the loop:** Human participates in every decision cycle

**Risk mapping:** High-risk agents (EU AI Act Annex III) require minimum L3. Autonomous agents (CG-AG-012) require L3 or L4.

**EU AI Act:** Art. 14 (human oversight measures)  
**ISO/IEC 42001:** A.8.4 (human oversight of AI systems)  
**NIST AI RMF:** GOVERN 3.2 (human oversight mechanisms)

---

### CG-AG-008 — Audit Trail
**Domain:** audit  
**DB Flag:** `cg_ag_008_audit_trail`

**Requirement:** Agent activities, decisions, and governance events must be recorded in an immutable, tamper-evident ledger.

**Rationale:** Auditability is non-negotiable for regulated industries and is required by EU AI Act, DORA, and ISO 42001. Without an audit trail, you cannot prove compliance or investigate incidents.

**Evidence required:**
- Event log with: timestamp, actor (agent ID), action, outcome
- Immutability guarantee (append-only, cryptographic hash chain, or equivalent)
- Retention period documented and enforced
- Accessibility for audit purposes

**EU AI Act:** Art. 12 (record-keeping and logging requirements)  
**DORA:** Art. 12 (ICT-related incident logging)  
**ISO/IEC 42001:** A.6.7 (records of AI system operation)

---

### CG-AG-009 — Data Governance
**Domain:** data  
**DB Flag:** `cg_ag_009_compliant`

**Requirement:** The agent's access to personal data (PII), health data (PHI), and financial data must be reviewed, documented, and subject to appropriate controls.

**Evidence required:**
- Data classification inventory (what data the agent touches)
- Lawful basis for processing personal data (GDPR/LGPD)
- Consent mechanism documented if applicable
- Data minimisation assessment

**EU AI Act:** Art. 10 (data and data governance)  
**GDPR:** Art. 5 (data minimisation), Art. 6 (lawful basis)  
**LGPD:** Art. 7 (legal bases for processing)  
**ISO/IEC 42001:** A.7.3 (data quality and governance)  
**NIST AI RMF:** MAP 2.2 (data provenance)

---

### CG-AG-010 — Risk Classification
**Domain:** risk  
**DB Flag:** `cg_ag_010_classified`

**Requirement:** Every agent must have an assigned operational risk level AND an EU AI Act risk classification.

**Operational risk levels:** critical / high / medium / low

**EU AI Act categories:**
- **Unacceptable** — prohibited (Art. 5)
- **High** — Annex III systems (Art. 6) — conformity assessment required
- **Limited** — transparency obligations only (Art. 50)
- **Minimal** — no mandatory requirements

**Evidence required:**
- Risk level assigned and documented
- EU AI Act category assigned with rationale
- Risk review date

**EU AI Act:** Art. 6 (classification rules), Annex III (high-risk categories)  
**ISO/IEC 42001:** A.5.2 (AI risk assessment)  
**NIST AI RMF:** MAP 1.5 (risk identification)

---

### CG-AG-011 — Agent-to-Agent Governance
**Domain:** a2a  
**DB Flag:** `cg_ag_011_compliant` (application-level enforcement)

**Requirement:** When agents communicate with or delegate to other agents, these relationships must be registered in the governance graph, with defined trust boundaries.

**Rationale:** Multi-agent systems create emergent risks. A low-risk agent calling a high-risk agent can escalate risk in ways that are invisible without a governance graph.

**Evidence required:**
- Agent-to-agent edges registered (source agent, target agent, relationship type)
- Approval mode defined (automatic / human review / human approval)
- PII/PHI transmission declared for each edge

**EU AI Act:** Art. 9 (risk management — interaction risks)  
**DORA:** Art. 30 (sub-outsourcing — chains of AI)  
**NIST AI RMF:** MEASURE 2.9 (system-of-systems risks)

---

### CG-AG-012 — Autonomous Agent Governance
**Domain:** autonomous  
**DB Flag:** `cg_ag_012_autonomous_governed`

**Requirement:** Agents that operate without human intervention must have: elevated oversight (L3 minimum), defined fallback behaviour, and explicit approval for autonomous operation.

**Rationale:** Fully autonomous agents represent the highest governance risk. Without defined fallbacks and elevated oversight, a single agent failure can cascade.

**Evidence required:**
- Oversight level L3 or L4 assigned
- Fallback behaviour documented (what happens on failure/uncertainty)
- Autonomous operation explicitly approved by a human owner
- Incident response plan documented

**EU AI Act:** Art. 14 (human oversight for autonomous systems)  
**ISO/IEC 42001:** A.8.4 (human oversight)  
**NIST AI RMF:** GOVERN 3.2 (human oversight) / MANAGE 2.4 (incident response)

---

## Governance Score

A CG-AG score is computed as:

```
score = (controls_passed / controls_applicable) × 100
```

Controls with `dbFlag: null` (CG-AG-011) are assessed at the application layer, not by DB flag.

A passing status requires: `passed` (verified) or `waived` (exception documented).  
`not_assessed` and `failed` are excluded from the numerator.

---

## Implementation Notes

1. **Start with CG-AG-001** — you cannot implement any other control without an inventory
2. **CG-AG-002 is mandatory before CG-AG-007** — oversight requires an owner
3. **CG-AG-010 must precede CG-AG-007** — oversight level is derived from risk class
4. **CG-AG-012 implies CG-AG-007 at L3+** — autonomous agents require stricter oversight

---

*CG-AG Framework v1.0 · CC BY 4.0 · code-guard.eu*
