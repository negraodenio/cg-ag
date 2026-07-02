# CG-AG Traceability — EU AI Act 2024/1689

This document maps every CG-AG control to the relevant EU AI Act provisions.

## Overview

The EU AI Act entered into force on **1 August 2024**. Key compliance dates:
- **2 February 2025** — prohibited AI systems (Art. 5)
- **2 August 2025** — GPAI model obligations
- **2 August 2026** — High-risk AI systems (Annex III), transparency obligations

---

## Control-by-Control Mapping

### CG-AG-001 Agent Inventory → Art. 16 + Art. 49

**Art. 16** (Obligations of providers of high-risk AI systems) requires maintaining technical documentation and keeping a copy of the EU declaration of conformity.

**Art. 49** requires registration of high-risk AI systems in the EU database before being placed on the market.

**CG-AG-001 satisfies:** Pre-condition for Art. 16(a) and Art. 49 compliance. No AI system can be registered in the EU database without first being inventoried.

---

### CG-AG-002 Agent Owner → Art. 26

**Art. 26** (Obligations of deployers of high-risk AI systems) requires deployers to designate a natural or legal person responsible for the AI system.

**CG-AG-002 satisfies:** The "Agent Owner" maps directly to the responsible person required by Art. 26(1).

---

### CG-AG-003 Model Registration → Art. 11 + Annex IV

**Art. 11** requires providers to draw up technical documentation before placing a high-risk AI system on the market.

**Annex IV** specifies what technical documentation must include: a general description of the AI system, information on the training methodology, training datasets, and validation results.

**CG-AG-003 satisfies:** Model name, provider, and version constitute the minimum model documentation required under Annex IV § 2.

---

### CG-AG-004 Tool Authorisation → Art. 9

**Art. 9** requires a risk management system for high-risk AI systems, including identification and analysis of known and reasonably foreseeable risks.

**CG-AG-004 satisfies:** Unauthorised tool access is a primary attack surface (prompt injection, data exfiltration). Explicit tool authorisation is a risk mitigation measure under Art. 9(2)(b).

---

### CG-AG-005 Prompt Governance → Art. 15

**Art. 15** requires high-risk AI systems to achieve appropriate levels of accuracy, robustness, and cybersecurity.

**CG-AG-005 satisfies:** Prompt injection is a cybersecurity threat specific to LLM-based AI systems. Registered, versioned, and injection-assessed prompts satisfy the cybersecurity requirements of Art. 15(5).

---

### CG-AG-006 MCP Server Governance → (Indirect — via Art. 9)

MCP servers are third-party ICT services integrated into AI systems. Their governance falls under the general risk management obligation of Art. 9.

**CG-AG-006 satisfies:** Identifies and mitigates third-party supply chain risks in AI systems.

---

### CG-AG-007 Human Oversight → Art. 14

**Art. 14** requires high-risk AI systems to allow natural persons to oversee functioning, intervene or interrupt the system.

**Art. 14(4)** specifies that high-risk AI systems must be designed to be effectively overseen — including ability to decide not to use the system.

**CG-AG-007 satisfies:** The L1–L4 oversight scale maps directly to the graduated oversight requirements of Art. 14. L3 (human approval) and L4 (human in the loop) fully satisfy Art. 14(4).

---

### CG-AG-008 Audit Trail → Art. 12

**Art. 12** requires high-risk AI systems to have logging capabilities enabling reconstruction of the circumstances that led to a risk.

**Art. 12(1):** Logs must allow the monitoring of operation of the high-risk AI system with a view to detecting situations that may result in the AI presenting a risk.

**CG-AG-008 satisfies:** An immutable ledger of agent activities directly satisfies Art. 12. The append-only requirement maps to Art. 12(2)'s integrity requirements.

---

### CG-AG-009 Data Governance → Art. 10

**Art. 10** requires that training, validation and testing data sets used for high-risk AI systems be subject to appropriate data governance and management practices.

**Art. 10(3):** Training data must be relevant, sufficiently representative, and free from errors.

**Art. 10(5):** Sensitive personal data may only be used for bias monitoring subject to strict conditions.

**CG-AG-009 satisfies:** Ensures that the agent's data access and processing is documented and controlled, satisfying Art. 10's data governance requirements.

---

### CG-AG-010 Risk Classification → Art. 6 + Annex III

**Art. 6** defines the classification rules for high-risk AI systems.

**Annex III** lists the specific high-risk AI system categories (biometric identification, critical infrastructure, education, employment, essential services, law enforcement, migration, justice, credit scoring).

**CG-AG-010 satisfies:** The EU AI Act risk class assignment (unacceptable / high / limited / minimal) is a direct implementation of Art. 6 and Annex III requirements.

---

### CG-AG-011 Agent-to-Agent Governance → Art. 9 (interaction risks)

Multi-agent interactions create emergent risks not present in single-agent systems. Art. 9's risk management system must cover "known and reasonably foreseeable risks" — which includes risks arising from agent-to-agent communication.

**CG-AG-011 satisfies:** By registering A2A edges, organizations can identify and assess the systemic risks created by multi-agent architectures.

---

### CG-AG-012 Autonomous Agent Governance → Art. 14

**Art. 14(4)(e):** High-risk AI systems must be designed to allow natural persons to "decide not to use the high-risk AI system in any situation."

Fully autonomous agents — by definition — operate without human intervention. This creates a direct tension with Art. 14. CG-AG-012 resolves this by requiring L3+ oversight and defined fallback behaviour.

**CG-AG-012 satisfies:** Ensures autonomous agents have the override and fallback mechanisms required by Art. 14.

---

## High-Risk Categories (Annex III)

If your AI agent falls into any of these categories, it is **high-risk** and subject to the full obligations of Chapter III, Section 2:

1. Biometric identification and categorisation of natural persons
2. Management and operation of critical infrastructure
3. Education and vocational training
4. Employment, workers management and access to self-employment
5. Access to and enjoyment of essential private services and public services and benefits
6. Law enforcement
7. Migration, asylum and border control management
8. Administration of justice and democratic processes

**CG-AG-010** requires every agent to be assessed against this list.

---

*CG-AG Framework v1.0 · EU AI Act mapping current as of August 2024 · CC BY 4.0*
