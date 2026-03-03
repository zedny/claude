# Stage Governance Model v1.0.0
AI Product Monorepo Lifecycle Standard

## 1. Scope

Stage governance applies **per project**, not globally.

Multiple projects may exist simultaneously at different stages.

Stage is declared inside each project’s `context.md` file.

---

## 2. Lifecycle Stages

### 2.1 Lab

Purpose: Exploration and hypothesis formation.

Required Artifacts:
- context.md
- minimal changelog.md
- README.md

Characteristics:
- High creativity
- Low structural rigidity
- Failure tolerance high

Promotion to Project:
Soft transition.
Update context.md.
Add changelog entry.

---

### 2.2 Project

Purpose: Directional commitment and scope clarity.

Required Artifacts:
- context.md
- changelog.md
- objectives.md
- defined scope
- preliminary promotion criteria

Characteristics:
- Increasing structural discipline
- Clarification of risks and boundaries
- Beginning architecture definition

Promotion to Engineering:
Hard transition.
Requires promotion event document.

---

### 2.3 Engineering

Purpose: Production build phase.

Required Artifacts:
- context.md
- changelog.md
- version.md
- explicit input/output contracts
- defined test strategy
- promotion_event.md (from Project)

Characteristics:
- Deterministic reasoning
- Edge case analysis
- Documentation enforcement
- Risk mitigation required

Promotion to Deployment:
Strict transition.
Requires:
- Version assignment
- Promotion event
- Audit confirmation
- Test validation
- Rollback strategy

---

### 2.4 Deployment

Purpose: Operational or commercial release.

Canonical Location:
Business logic must reside in `/src/`.
Application wrapper must reside in `/apps/<product_name>/`.

Vault retains:
- Governance record
- Design rationale
- Promotion history

---

## 3. Soft vs Hard Transitions

Soft:
- Lab → Project
- Project → Lab (if abandoned)

Hard:
- Project → Engineering
- Engineering → Deployment
- Deployment → Version Increment

Hard transitions require documented promotion events.

---

## 4. App Graduation Protocol

Upon Deployment promotion:

1. Business logic must exist in `/src/`.
2. `/apps/<product_name>/` must be created.
3. Promotion event documented.
4. Version number assigned.
5. Tests validated.
6. Deployment readiness confirmed.

---

## 5. Partial Lock Rule (Deployment)

After Deployment stage:

Locked:
- constitution.md
- architecture documents
- promotion_event.md
- design rationale

Editable:
- changelog.md
- status.md
- patch notes

Structural modifications require:
- Version increment
- New promotion event

Silent architectural drift is prohibited.

---

## 6. Claude Behavioral Expectations

Stage influences reasoning strictness:

Lab:
- Expansive
- Creative
- Exploratory

Project:
- Clarifying
- Structuring
- Risk aware

Engineering:
- Deterministic
- Documentation enforcing
- Edge-case conscious

Deployment:
- Governance-first
- Conservative
- Audit-sensitive

If structural decisions emerge and stage is not declared,
Claude must request stage clarification.

---

## 7. Drift Prevention

Stage must always be declared in `context.md`.

Promotion requires explicit documentation.

Governance memory is canonical in `vault/`.

Execution logic is canonical in `/src/`.

Deployment logic is canonical in `/apps/`.

Cross-layer contamination is prohibited.

---

Status: ACTIVE
Version: 1.0.0