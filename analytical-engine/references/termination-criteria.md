# Termination Criteria

Exploitation work has a problem the creative side doesn't: knowing when to stop. Creative exploration can run until energy dissipates; exploitation must reach a defined end state, or it becomes analysis paralysis.

Every problem type has a specific termination criterion. This file defines them and describes how to recognise when each has been met.

## Why explicit termination matters

Without explicit termination:
- Validation becomes endless skepticism
- Debugging becomes rabbit-hole chasing
- Decision-making becomes paralysis
- Stress testing becomes ritual

With explicit termination, the pipeline has a recognisable end state. The user knows when the work is done. The next action is clear because it's not "more analysis."

## Termination Type 1: Debug / Diagnose

**Criterion:** Root cause identified with verified mechanism.

**Specifically:**
- The proposed mechanism explains every observed symptom
- No major symptoms remain unaccounted for
- The mechanism predicts additional symptoms if tested (testable prediction generated)
- An intervention has been proposed that would confirm or falsify the mechanism

**Still running if:**
- Some symptoms remain unexplained
- Multiple candidate mechanisms still compete with roughly equal support
- No testable prediction has been generated

**Explicit stopping decision:**
Either the mechanism is strong enough to warrant testing the intervention (next action: run the test), or the mechanism is strong enough that the user accepts it and moves on (next action: apply the fix), or the diagnosis is sufficiently stuck that different evidence is needed (next action: gather specific additional data).

---

## Termination Type 2: Optimise

**Criterion:** Effort-to-improvement ratio has dropped below the relevant threshold.

**Specifically:**
- Improvement delta over baseline has been quantified
- The delta is not attributable to noise or lucky draw (statistical check passed)
- Trade-offs are explicit; what was sacrificed for the improvement is named
- Remaining improvements would require qualitatively different approach (which is Decide, not Optimise)

**Still running if:**
- Delta is within noise range
- What was sacrificed hasn't been enumerated (silent trade-offs are failure)
- Further optimisation of same kind remains cheap

**Explicit stopping decision:**
Either the optimisation is worth keeping (next action: ship it), or the trade-offs are unfavourable and the original is preferable (next action: revert, document why), or the problem has transitioned to Decide (next action: run Decide pipeline on the competing approaches).

---

## Termination Type 3: Stress Test

**Criterion:** Systematic coverage achieved; novel attacks no longer surfacing.

**Specifically:**
- The six attack classes have been applied (or explicitly skipped with justification)
- Enumerated breakpoints have severity and probability estimates
- Remaining vulnerabilities are documented, not hidden
- Ratio of new-vulnerability-per-additional-attack has dropped below threshold

**Still running if:**
- Some attack classes haven't been applied
- Vulnerabilities have been found but not characterised
- Each new attack round is still producing novel findings

**Explicit stopping decision:**
Either the work passes with acceptable residual vulnerabilities (next action: ship/commit with named risks), or the work fails and requires revision (next action: revise, then re-stress-test), or specific vulnerabilities need additional investigation before the test can complete (next action: deep-dive on named vulnerability).

---

## Termination Type 4: Validate

**Criterion:** Pre-committed evidence threshold met or contradicted.

**Specifically:**
- The evidence threshold was set BEFORE the evidence was examined
- Evidence has been evaluated against the threshold, not retrofitted to support a preferred conclusion
- Null hypothesis has been constructed with equal rigour to the claim
- Alternative explanations have been considered and ranked
- Epistemic status transitioned: speculative to plausible, plausible to grounded, or claimed to falsified

**Still running if:**
- Threshold wasn't set before looking at evidence
- Null hypothesis hasn't been seriously constructed
- Alternative explanations haven't been systematically considered

**Explicit stopping decision:**
Either the claim survives (next action: depend on this; update related beliefs), or it fails (next action: revise or abandon the claim), or the evidence is insufficient either way (next action: gather specific additional evidence or acknowledge the limit explicitly).

---

## Termination Type 5: Decide

**Criterion:** One option selected with articulated reasons, trade-offs explicit, fallback condition named.

**Specifically:**
- Options have been enumerated and compared on the relevant criteria
- One option dominates, OR an explicit trade-off has been accepted
- The reasons for the selection are articulated, not implicit
- A pre-committed condition for revisiting the decision has been named (what would cause a rethink?)

**Still running if:**
- Options haven't been fully enumerated
- No option clearly dominates and no trade-off has been accepted
- The reasons are still hand-wavy ("it feels right")
- There's no condition under which you'd change your mind

**Explicit stopping decision:**
Either commit to the option (next action: execute), or explicitly defer with a named decision-trigger (next action: specify what evidence or condition would resolve the decision), or acknowledge that the decision is undecidable on current information (next action: accept the constraint and pick using satisficing or proportional reasoning).

---

## Termination Type 6: Execute / Deliver

**Criterion:** Operations checklist passes.

**Specifically:**
- Technical requirements are clear and specified
- Timeline is realistic given historical base rates for similar work
- Dependencies are identified with owners or schedules
- Resource cost is estimated
- Conflicts with existing commitments are resolved or explicitly deferred
- Failure modes are mapped with contingencies

**Still running if:**
- Any checklist item is unclear
- Timeline is optimistic relative to base rates
- Dependencies are vague
- Contingencies are missing for identified failure modes

**Explicit stopping decision:**
Either execute (next action: start the first step), or defer pending resolution of a specific gap (next action: resolve named gap), or abandon the plan (next action: return to Decide pipeline for alternative approach).

---

## Termination Type 7: Learn from Failure

**Criterion:** Lessons formulated at the right generality level, tested against adjacent cases.

**Specifically:**
- Lessons are not so specific they only apply to this case
- Lessons are not so abstract they don't mean anything concrete
- Root cause has been distinguished from proximate cause
- Lessons have been tested against at least one adjacent case (would they have applied? Would they still apply?)
- Transferable predictions have been generated

**Still running if:**
- Lessons are tied entirely to the specific case
- Proximate and root causes haven't been separated
- Lessons haven't been tested against anything else

**Explicit stopping decision:**
Either the lesson is ready to carry forward (next action: update procedures or mental models), or the lesson is still too specific or too abstract (next action: refine the level of generality), or the failure is genuinely idiosyncratic (next action: document as one-off and close).

---

## Cross-type anti-patterns

### The perfectionism trap
"One more round will make it watertight." For most work, watertight is not the goal; the goal is meeting the rigour demand set by terrain read. Over-engineering exploitation work is a real failure mode, especially for users with hyperfocus tendencies, where attention deepens past the optimal stopping point.

**Compensation:** If the pipeline has been running for 3+ rounds of adversarial stress without producing new vulnerabilities, the work has reached its natural termination. Stop.

### The inadequacy trap
"This isn't rigorous enough." Sometimes the problem isn't that the work is weak; it's that the rigour demand was too high for the context.

**Compensation:** Re-check the terrain read. A back-of-envelope calculation doesn't need publication-grade rigour.

### The missing-termination-criterion trap
Some tasks don't fit the seven types cleanly. The pipeline can still run, but termination must be defined explicitly.

**Compensation:** If the problem type is unclear, name the termination criterion explicitly at the start. "We're done when X." Without this, the pipeline runs indefinitely.

### The premature-termination trap
Stopping before the criterion is met because the work has become tedious.

**Compensation:** When the natural completion signal fires, check against the criterion explicitly. If the criterion isn't met, the task isn't done, regardless of how tiring it's been.

---

## Final-phase self-check

Before declaring termination, the pipeline runs these five questions:

1. **Criterion met?** The specific termination criterion for this problem type has been satisfied.
2. **Adversarial stress survived?** Phase 3 was run genuinely and the work withstood it (or was revised to withstand it).
3. **Epistemic tags applied?** Every substantive claim carries [GROUNDED], [PLAUSIBLE], or [SPECULATIVE].
4. **Next action named?** The output terminates in a concrete next step.
5. **Compression passed?** The dense usable core has been extracted; the output isn't a sprawling notebook.

If any check fails, run the missing step before declaring termination.
