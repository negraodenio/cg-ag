# CG-AG — AI Agent Governance Framework

> **The open standard for governing AI agents in production.**
> Free to use · CC BY 4.0 · Mapped to EU AI Act, DORA, ISO/IEC 42001, NIST AI RMF

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Standard: CG-AG v1.0](https://img.shields.io/badge/Standard-CG--AG%20v1.0-0ECFB8)](https://github.com/negraodenio/cg-ag)
[![EU AI Act](https://img.shields.io/badge/EU%20AI%20Act-Mapped-5B50F0)](traceability/ai-act.md)
[![DORA](https://img.shields.io/badge/DORA-Mapped-F97316)](traceability/dora.md)

---

## The Problem

Every company building software with AI is creating agents.
In three years, enterprises will have hundreds or thousands of them.

**78% have no formal inventory. €35M fines under EU AI Act. Enforcement starts 2026.**

The future problem is not creating AI agents.
**The future problem is governing thousands of them.**

---

## What is CG-AG?

CG-AG is a **12-control governance framework** for AI agents — the equivalent of CIS Benchmarks for cloud infrastructure, but for AI agents.

It defines what every AI agent in production **must** satisfy:

- **Inventory** — is it registered?
- **Ownership** — does a human own it?
- **Model governance** — is the model documented?
- **Tool authorisation** — are its tools approved?
- **Prompt governance** — are prompts versioned and injection-assessed?
- **MCP governance** — are MCP connections controlled?
- **Human oversight** — is oversight calibrated to risk?
- **Audit trail** — are activities in an immutable ledger?
- **Data governance** — has PII/PHI been reviewed?
- **Risk classification** — has AI Act risk class been assigned?
- **Agent-to-agent governance** — are A2A edges registered?
- **Autonomous governance** — do autonomous agents have fallbacks?

---

## The 12 Controls

| ID | Name | Domain | Requirement |
|----|------|--------|-------------|
| **CG-AG-001** | Agent Inventory | inventory | Every AI agent must be formally registered in the master agent inventory before operating |
| **CG-AG-002** | Agent Owner | ownership | An accountable human owner must be assigned to every AI agent |
| **CG-AG-003** | Model Registration | models | Model name, provider, and version must be documented for every AI agent |
| **CG-AG-004** | Tool Authorisation | access | Tools and resources used by the agent must be explicitly authorised |
| **CG-AG-005** | Prompt Governance | prompts | Prompts must be registered, versioned, and assessed for injection vulnerabilities |
| **CG-AG-006** | MCP Server Governance | mcp | MCP server connections must be registered, classified, and periodically reviewed |
| **CG-AG-007** | Human Oversight | oversight | Oversight level must be calibrated to the agent's risk level (L1–L4) |
| **CG-AG-008** | Audit Trail | audit | Agent activities must be recorded in an immutable ledger |
| **CG-AG-009** | Data Governance | data | PII, PHI, and financial data access must be reviewed and documented |
| **CG-AG-010** | Risk Classification | risk | Operational risk level and EU AI Act risk class must be assigned |
| **CG-AG-011** | Agent-to-Agent Governance | a2a | Agent-to-agent communication edges must be registered in the governance graph |
| **CG-AG-012** | Autonomous Governance | autonomous | Autonomous agents require elevated oversight level and defined fallback behaviour |

→ Full spec: [spec/cg-ag-v1.md](spec/cg-ag-v1.md)

---

## Regulatory Mapping

| Control | EU AI Act | DORA | ISO/IEC 42001 | NIST AI RMF |
|---------|-----------|------|----------------|-------------|
| CG-AG-001 | Art. 16 (provider obligations) | — | A.6.2 (AI system inventory) | GOVERN 1.1 |
| CG-AG-002 | Art. 26 (deployer obligations) | — | A.3.2 (roles & responsibilities) | GOVERN 2.1 |
| CG-AG-003 | Art. 11 (technical documentation) | — | A.7.2 (data & model documentation) | MAP 2.3 |
| CG-AG-004 | Art. 9 (risk management) | Art. 9 (ICT protection) | A.5.3 (access control) | — |
| CG-AG-005 | Art. 15 (accuracy & robustness) | — | — | MEASURE 2.7 |
| CG-AG-006 | — | Art. 28 (third-party ICT) | A.10.3 (supplier AI) | GOVERN 6.1 |
| CG-AG-007 | Art. 14 (human oversight) | — | A.8.4 (human oversight) | GOVERN 3.2 |
| CG-AG-008 | Art. 12 (record-keeping/logs) | Art. 12 (logging) | A.6.7 (event logs) | — |
| CG-AG-009 | Art. 10 (data governance) | — | A.7.3 (data quality) | MAP 2.2 |
| CG-AG-010 | Art. 6 + Annex III (classification) | — | A.5.2 (risk assessment) | MAP 1.5 |
| CG-AG-011 | Art. 9 (interaction risk) | Art. 30 (chain outsourcing) | — | MEASURE 2.9 |
| CG-AG-012 | Art. 14 (autonomous oversight) | — | A.8.4 | GOVERN 3.2 / MANAGE 2.4 |

→ Detailed mapping: [traceability/ai-act.md](traceability/ai-act.md) · [traceability/dora.md](traceability/dora.md) · [traceability/iso-42001.md](traceability/iso-42001.md) · [traceability/nist-ai-rmf.md](traceability/nist-ai-rmf.md)

---

## Certification Levels

| Level | Requirements |
|-------|-------------|
| 🥉 **Bronze** | Security basics: agents identified, tests present, evidence collected |
| 🥈 **Silver** | Governance: critical agents identified, AI dependencies registered, auth in place |
| 🥇 **Gold** | Compliance: ≥2 regulations compliant, models + agents mapped, PII with consent |
| 💎 **Platinum** | Full: CI/CD, audit trail, compliance score ≥60, zero critical risks pending |

→ Certification criteria: [certification/criteria.md](certification/criteria.md)

---

## Add a Badge to Your Repo

```markdown
[![CG-AG Compliant](https://img.shields.io/badge/CG--AG-v1.0%20Compliant-0ECFB8)](https://github.com/negraodenio/cg-ag)
```

[![CG-AG Compliant](https://img.shields.io/badge/CG--AG-v1.0%20Compliant-0ECFB8)](https://github.com/negraodenio/cg-ag)

---

## Reference Implementation

**CodeGuard AI Governance OS** is the reference implementation of CG-AG.

- Scans any GitHub/GitLab/Azure DevOps/Bitbucket repo
- Detects 16+ AI frameworks + MCP servers + .claude/ + Cursor agents
- Scores every agent against all 12 CG-AG controls
- Generates Board Reports (AI Act, DORA, ISO 42001)
- [Try it: code-guard.eu](https://code-guard.eu)

---

## Contributing

CG-AG is an open standard. Contributions welcome:

- **Issues** — propose new controls, report gaps
- **Pull Requests** — improve traceability mappings, fix wording
- **Translations** — the standard should be multilingual (EN/PT/ES/DE/FR)

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

CG-AG Framework is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

You are free to use, share, and adapt this framework — even commercially — as long as you give appropriate credit.

© 2024 CodeGuard · [code-guard.eu](https://code-guard.eu)
