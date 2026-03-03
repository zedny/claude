SYSTEM B — evaluate_risk_constraints TOOL DEFINITION
Version Evaluation Record: v1 through v4.2
Source: Module 4 — Agents, Tools & Multi-Step Workflows
============================================================


VERSION 1 — INITIAL SUBMISSION
================================
Grade: A- / 88%

WHAT WAS STRONG:
- Description embedded real behavioral sequencing instructions ("call this after
  analysis, before any order is authorized") — Claude-native guidance, not just
  documentation
- Decision enum (ALLOW | DOWNGRADE | WAIT | NO_TRADE | REQUEST_INPUTS) was
  well-designed, covering middle cases most beginners miss
- REQUEST_INPUTS with explicit "never infer" instruction — directly addressed
  Claude's most dangerous agentic tendency in a trading context
- Return schema was audit-ready: reason_code as deterministic string, log_fields
  with version hashes

WHAT WAS MISSING:
1. candidate_trade had no position size parameter — tool couldn't evaluate
   capital phase caps or drawdown controls without it. Would have to infer
   (violating its own rule) or return REQUEST_INPUTS every time.
2. market_state marked optional but contained required safety data (ATR,
   compression) — gave Claude permission to proceed without critical inputs
3. No failure / error return states — no distinction between a governance
   NO_TRADE decision and a tool system failure
4. Optional parameter numbering broke mid-definition (reset to 1 after 3)
5. Description overloaded — seven distinct responsibilities in one paragraph

ACTION TAKEN: Revised to v2 addressing the three highest-priority gaps.


============================================================

VERSION 2 — DEFENSIVE REVISION
================================
Grade: A / 94%

WHAT UPGRADED:
- Description reduced to behavioral contract — five-line decision matrix at top
  replaced the overloaded paragraph
- Negative scope declarations added ("does not generate signals, does not
  override regime logic, enforces governance only") — prevents tool domain bleed
  in multi-tool pipelines
- Deterministic evaluation order introduced — transforms checklist into
  priority-ordered safety system
- ERROR / NO_TRADE semantic separation — explicit and correctly motivated.
  "ERROR requires orchestrator intervention" defines handoff responsibility
- position_size added to candidate_trade (risk_amount_usd OR risk_pct_of_equity)

REMAINING GAPS:
1. Validation rules scattered across parameter blocks — maintenance problem
   as rules change
2. risk_amount_usd OR risk_pct_of_equity mutual validation underspecified —
   "consistency" undefined. No tolerance threshold. Floating point mismatch
   risk (1.9999% vs 2.0%)
3. strategy_version must-match rule needs fallback path — what state is the
   system in while orchestrator intervenes?
4. liquidation_buffer threshold hardcoded (≥1.5× stop distance) — governance
   rule belongs in CLAUDE.md, not tool definition. Two sources of truth will
   drift over time

META-OBSERVATION: v1 was a smart person writing a good spec. v2 is a smart
person who has internalized WHY the spec exists and designed defensively
against the ways it could fail.

ARCHITECTURAL QUESTION RAISED: Should this tool be a pure deterministic
function or should it query config files itself?

ANSWER REACHED: Pure deterministic function. governance_snapshot passed as
required parameter at call time. Tool owns no state. Completely reproducible.


============================================================

VERSION 4 — PHASE CHANGE
================================
Grade: A+ / 97%

[NOTE: v3 not separately graded — v4 represents the substantive revision]

WHAT CHANGED AT ARCHITECTURE LEVEL:
Tool stopped being a specification and became a CONTRACT.
A specification describes behavior. A contract enforces it — through enumerated
codes, tolerance-defined consistency checks, ordered evaluation with explicit
terminal conditions, and machine-readable error surfaces.

KEY ADDITIONS:
- governance_snapshot as required parameter — tool is now genuinely stateless.
  Every threshold arrives at call time from orchestrator. Tool owns no governance
  state. Decisions are version-auditable by design.
- Reason code taxonomy — enumerated, namespaced, grouped by decision type.
  Dual-use codes handled explicitly. "First terminal condition wins" rule
  prevents ambiguous multi-trigger scenarios.
- requested_inputs object — transforms REQUEST_INPUTS from a dead end into an
  action. Tells orchestrator exactly what is missing, why it matters, what check
  it blocks. Orchestrator can programmatically determine what to fetch next.
- Tolerance-defined risk consistency check — risk_consistency_tolerance_pct_equity
  as config-driven threshold. Eliminates floating point problem from v2.

REMAINING GAPS (3%):
1. Step 7 — "per rule mapping" undefined. RC_VOL_SPIKE_T3_BAN can produce
   DOWNGRADE or WAIT but the condition selecting between them is unspecified.
   Tool behavior at Step 7 is non-deterministic.
2. Step 8 — compression "per governance" language is a deferred decision
   dressed as a rule. SEVERE vs LIGHT outcomes not explicitly mapped.
3. open_positions in account_state — required field passed but never referenced
   in any evaluation step. Either evaluation is incomplete or field should
   be removed.
4. requested_inputs boundary gap — if governance snapshot activates a rule
   requiring an input not in the parameter schema, tool has no valid response
   path.


============================================================

VERSION 4.1 — DETERMINISTIC BRANCHING
=======================================
Grade: A+ / 98%

KEY RESOLUTIONS:
- vol_spike_ban_remaining_bars field — moves time-state into input rather than
  encoding branch logic in tool. Orchestrator tracks bars elapsed, passes
  remaining count. Tool evaluates the value. Clean separation of concerns:
  orchestrator owns time-state, tool owns governance evaluation.
- Step 8 compression mapping — SEVERE → NO_TRADE, LIGHT → WAIT, NONE → continue.
  Two lines, three states, unambiguous outcomes. Previous "per governance"
  language eliminated.
- Step 9a — open_positions now enforced via max_open_positions from governance
  snapshot. Field went from collected-but-ignored (worse than not collecting)
  to basis for a governance check.
- RC_GOV_RULE_UNSUPPORTED_BY_SCHEMA in Step 2 — tool validates it CAN evaluate
  the snapshot it received before evaluating it. Meta-rule closing the silent
  failure mode from v4.

REMAINING GAPS (2%):
1. Step 9 sequencing — Step 9 (drawdown reductions + phase caps) runs BEFORE
   Step 9a (open position count check). If 9a returns WAIT, Step 9's reduction
   actions are orphaned — computed for a trade that won't execute. Gate checks
   must precede modification logic.
2. RC_MAX_OPEN_POSITIONS_REACHED always returns WAIT regardless of tier —
   TIER3 at max positions is different capital concentration risk than TIER1.
   May warrant NO_TRADE for TIER3, not WAIT.
3. Step 11 — "required for authorization" undefined. What makes liquidation
   check required vs optional? No explicit trigger condition. Will either always
   fire (making safety_inputs effectively required) or never fire (dead code).
4. ALLOW has no explicit terminal step — ALLOW is implicit when all steps pass.
   But there's no Step 12 that routes to it with reason code selection logic.
   Every other outcome is named. ALLOW relies on implicit fall-through.


============================================================

VERSION 4.2 — PRODUCTION READY
================================
Grade: A+ / 99%

STATUS: Deployment-candidate. Remaining 1% is a known open question correctly
deferred, not a design flaw.

WHAT v4.2 RESOLVED:
- Step 6a repositioned BEFORE Step 9 — gate checks before modification logic.
  No orphaned actions. Tier-aware branching: TIER3 at max positions → NO_TRADE,
  TIER1/2 → WAIT. Sound capital management encoded as governance.
- Step 11 trigger condition explicit and config-driven — two trigger paths:
  tier-based (liq_check_required_for_t3) and leverage-based
  (liq_check_required_min_leverage). Governance snapshot owns thresholds.
  Tool owns evaluation logic. Separation maintained.
- Step 12 added — explicit terminal ALLOW step with reason code selection.
  If constraints_triggered is empty → RC_ALLOW_NO_CONSTRAINTS.
  If non-empty → RC_ALLOW_WITH_CONSTRAINTS_NON_BLOCKING.
  Evaluation order is now a complete formal contract.

REMAINING 1%:
Step 9 missing explicit pass-through. Says "return DOWNGRADE if modifications
required" but doesn't say "else continue." Every other step has an explicit
continue path. In a clean account state, Step 9 has no explicit outcome —
relies on implicit fall-through the document has otherwise eliminated.
FIX: Add "If no reductions or caps triggered → continue (no action logged)."

FIVE PRODUCTION PROPERTIES ACHIEVED:
1. COMPLETENESS — every input has a defined evaluation path. Every path
   terminates in a named outcome.
2. DETERMINISM — given identical inputs, identical outputs. No branches rely
   on inference, judgment, or unspecified mappings.
3. AUDITABILITY — every decision traceable to reason code, governance snapshot
   version, and timestamp. Decisions can be replayed and verified.
4. RESILIENCE — tool validates its own operating conditions before evaluating
   trades. Fails loudly on integrity violations rather than silently on bad data.
5. SEPARATION OF CONCERNS — tool enforces governance. Does not own governance.
   Does not fetch state. Does not make policy. Applies policy that arrives
   as input.


============================================================

NEXT REQUIRED STEP (before deployment):
CONSTITUTION-TO-TOOL RECONCILIATION

Three reconciliation questions:
1. Does every threshold name in the tool's governance_snapshot correspond to
   an explicitly named rule in CLAUDE.md v5.5?
2. Does every decision outcome (NO_TRADE, DOWNGRADE, WAIT, ALLOW) correspond
   to a governance state CLAUDE.md v5.5 recognizes and handles?
3. Are there rules in CLAUDE.md v5.5 with no corresponding enforcement step
   in this tool? (Governance gaps — rules declared but never checked.)

Question 3 is the dangerous one. A rule in the constitution with no tool
enforcement is a rule that will be violated by any sufficiently complex
market condition that reaches the gap.

STATUS: CLAUDE.md v5.5 required for reconciliation. Not yet retrieved.
Lab 4.4 entry point pending.


============================================================

VERSION TRAJECTORY SUMMARY:
v1 — Smart. Correct shape. Logical gaps.
v2 — Defensive. Designed against failure modes.
v4 — Contract. Formally specified with enumerated codes and tolerance thresholds.
v4.1 — Deterministic. All branches resolve to explicit rules.
v4.2 — Production-ready. Five enterprise properties achieved. One line from
        fully deployable.
