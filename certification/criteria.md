# CG-AG Certification Criteria v1.0

Four levels. Progressive requirements. Built to reflect real-world governance maturity.

---

## Certification Levels

### 🥉 Bronze — Security Basics

**Purpose:** Proves that the organization has taken the minimum steps to identify and secure their AI agents.

**Requirements (all must pass):**
- [ ] At least one AI agent identified and registered (CG-AG-001)
- [ ] Automated testing present in the codebase
- [ ] Source files scanned and evidence collected
- [ ] Dependencies managed (package manifest present)
- [ ] ≤2 critical/security fails from the Bronze control set

**Suitable for:** Organizations beginning their AI governance journey. Not sufficient for regulated sectors.

---

### 🥈 Silver — Governance Established

**Purpose:** Proves that the organization has established basic AI governance processes.

**Requirements (Bronze must pass, plus all of):**
- [ ] Critical agents identified with risk flags (CG-AG-010 partial)
- [ ] AI dependencies registered (CG-AG-003 partial)
- [ ] Critical risk percentage ≤15% of total risks
- [ ] API routes have authentication or system is a framework/library
- [ ] ≤2 fails from the Silver control set

**Suitable for:** SaaS companies, startups scaling AI usage, non-regulated sectors.

---

### 🥇 Gold — Compliance Ready

**Purpose:** Proves the organization is on track for regulatory compliance.

**Requirements (Silver must pass, plus all of):**
- [ ] ≥2 applicable regulations with compliant or partial status (CG-AG-009 + CG-AG-010)
- [ ] AI models AND agents both documented (CG-AG-003 + CG-AG-001)
- [ ] High-risk agent percentage ≤30% of total risks
- [ ] PII with documented consent mechanism (CG-AG-009)
- [ ] ≤2 fails from the Gold control set

**Suitable for:** Financial services, healthcare-adjacent, EU-operating companies, companies preparing for AI Act compliance.

---

### 💎 Platinum — Audit Ready

**Purpose:** Proves the organization can demonstrate full governance to a regulator or auditor.

**Requirements (Gold must pass, plus ALL of):**
- [ ] CI/CD pipeline detected (automated governance gates)
- [ ] Immutable audit trail present (CG-AG-008)
- [ ] Compliance score ≥60/100
- [ ] Zero critical risks pending
- [ ] All 12 CG-AG controls assessed (passed, waived with justification, or not applicable)

**Suitable for:** Regulated industries (banking, insurance, healthcare, government), companies placing high-risk AI systems on the EU market.

---

## Scoring

```
CG-AG Score = (controls_passed / controls_applicable) × 100
```

- `passed` — control verified with evidence
- `waived` — exception documented and approved (counts as passed)
- `not_assessed` — not yet evaluated (does not count)
- `failed` — control not met (counts against score)
- `not_applicable` — excluded from scope (excluded from denominator)

---

## Assessment Frequency

| Level | Recommended frequency |
|-------|----------------------|
| Bronze | On first deployment |
| Silver | Every 6 months or major release |
| Gold | Quarterly |
| Platinum | Continuously (automated) + annual manual review |

---

## Automated vs Manual Assessment

CG-AG controls can be assessed in two ways:

**Automated (via scanner):**
- CG-AG-001: detected from agent inventory
- CG-AG-003: model registration detected from code
- CG-AG-005: prompts detected from codebase
- CG-AG-008: audit log patterns detected
- CG-AG-009: PII detection via static analysis
- CG-AG-010: risk classification via AI Act analysis

**Manual (requires human review):**
- CG-AG-002: ownership assignment
- CG-AG-004: tool authorisation review
- CG-AG-006: MCP server governance review
- CG-AG-007: oversight level calibration
- CG-AG-011: A2A edge registration
- CG-AG-012: autonomous agent fallback documentation

---

*CG-AG Framework v1.0 · Certification Criteria · CC BY 4.0*
