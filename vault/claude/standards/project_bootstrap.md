# Project Bootstrap Workflow v1.0.0

## 1. Trigger Condition

Bootstrap is triggered when:

- Project is declared
- Stage is declared
- Project directory does not exist
- Structural work is about to begin

Claude must detect this condition.

---

## 2. Approval Rule

If project directory is missing:

Claude must:

1. State that project does not exist.
2. Identify required artifacts per stage.
3. Draft scaffold plan.
4. Request operator approval.
5. Only then execute filesystem changes.

No silent scaffolding permitted.

---

## 3. Stage-Based Scaffold Requirements

### Lab Stage

Required:
- context.md
- changelog.md
- README.md

---

### Project Stage

Required:
- context.md
- changelog.md
- README.md
- objectives.md

---

### Engineering Stage

Required:
- context.md
- changelog.md
- version.md
- README.md
- contracts.md

---

### Deployment Stage

Deployment cannot bootstrap directly.
Must be promoted from Engineering stage.

---

## 4. Template Rule

All scaffolded files must use standard templates defined in:

- context_protocol.md
- stage_governance.md

---

## 5. Post-Bootstrap Behavior

After scaffolding:

Claude must:

- Summarize context.md
- Confirm stage
- Proceed with work under declared stage posture