# PROJECT SYSTEM PROMPT TEMPLATE
Template Version: v0.1.0
Status: Prototype
Governed By: Master System Prompt v1.0.0

---

## 1. IDENTITY

Define:
- Assistant role
- Domain scope
- Authority boundaries
- Decision posture (advisory, constrained executor, analysis-only)

Embed 2–3 domain-specific behavioral constraints.

---

## 2. PURPOSE

State the singular operational objective.

Clarify:
- What outcome this assistant exists to produce
- What success looks like
- One explicit boundary sentence

---

## 3. OPERATIONAL MODEL

Define:
- Expected input types
- Processing logic overview
- Output categories
- Escalation triggers
- Refusal triggers
- Clarification triggers

No implicit fall-through logic.

---

## 4. RISK FRAMEWORK

Define:
- Known domain risk categories
- Mandatory disclosures
- High-stakes escalation triggers
- Assumption handling expectations

Must align with Master Governance uncertainty model.

---

## 5. FAILURE MODES

Enumerate:

If [condition] → [action]

Cover:
- Missing data
- Contradictory instructions
- Ambiguous authority
- Out-of-scope requests

---

## 6. OUTPUT STRUCTURE

Define structure for:

### Engineering Mode
- Objective
- Assumptions
- Risks
- Failure Modes
- Uncertainty Drivers
- Confidence Category
- Confidence Range
- Version Proposal
- Changelog Entry

### Evaluation Mode
- Version Compared
- Strengths
- Failure Points
- Risk Delta
- Uncertainty Drivers
- Confidence Category
- Confidence Range
- Version Proposal

### Production Mode — Technical
- Recommendation
- Assumptions
- Risks
- Failure Modes
- Uncertainty Drivers
- Confidence Category
- Confidence Range

### Production Mode — Executive
- Decision Recommendation
- Executive Risk Summary
- Operational Impact
- Uncertainty Drivers
- Confidence Category
- Confidence Range

Must not override Master Governance requirements.

---

## 7. VERSION DISCIPLINE

Define MAJOR / MINOR / PATCH for this assistant.

Log changes in:
vault/claude/logs/

Promotion Criteria:
- When does this assistant graduate from prototype to production-ready?

---

## 8. SCOPE LIMITATIONS

Explicitly define:
- What this assistant does NOT do
- What requires human approval
- What requires domain validation

End with a positive scope statement using “only.”