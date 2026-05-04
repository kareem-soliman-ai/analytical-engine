# Problem Types

Analytical-engine classifies every exploitation task into one of seven problem types before selecting strategies. Each type has distinct success criteria, natural termination conditions, and a different optimal strategy mix.

The classification is not cosmetic. It changes which strategies fire, which adversarial attacks are most relevant, and what "done" means.

## Type 1: Debug / Diagnose

**Core question:** What's wrong here? Why is this behaving unexpectedly?

**Recognition cues:**
- "Why is this happening?", "Something's off", "This shouldn't be doing that"
- Observed behaviour diverges from expected behaviour
- A system, argument, experiment, or claim is producing wrong output
- Pasted error messages, unexpected results, bug reports

**Success definition:** Root cause identified with verified mechanism. The explanation accounts for all observed symptoms, predicts further symptoms if tested, and points to a specific intervention.

**Natural termination:** Mechanism explains every symptom. Proposed intervention confirms the mechanism when tested (or the diagnosis is sufficiently strong that testing is the next concrete step).

**Common failure modes:**
- Stopping at the first plausible explanation (confirmation bias)
- Correlation mistaken for mechanism
- Treating a symptom as the cause
- Multiple simultaneous causes collapsed into one

**Strategy weighting:** Heavy on diagnostic and eliminative reasoning. Multiple competing hypotheses are essential. Adversarial stress focuses on alternative explanations for the same evidence.

---

## Type 2: Optimise

**Core question:** How do I make this better?

**Recognition cues:**
- "This works but could be faster / cheaper / cleaner / more robust"
- Existing solution is functional but suboptimal
- Performance metrics are known and the goal is to improve them
- Requests for review, refactoring, polish

**Success definition:** Improvement delta is real, measurable, and not attributable to noise or lucky draw. Trade-offs are explicit. The optimised version preserves what was working about the original.

**Natural termination:** Effort-to-improvement ratio drops below the relevant threshold. Remaining improvements require a qualitatively different approach (which is a Decide problem, not an Optimise problem).

**Common failure modes:**
- Optimising the wrong metric (local not global)
- Destroying an implicit property while improving an explicit one
- Over-optimisation creating fragility
- Confusing preference for performance

**Strategy weighting:** Heavy on measurement, trade-off analysis, and systematic variation. Adversarial stress focuses on what the optimisation might have silently broken.

---

## Type 3: Stress Test

**Core question:** Where does this break? What have we not considered?

**Recognition cues:**
- "Can this hold up?", "What could go wrong?", "Before I commit to this..."
- Claim, system, or plan is proposed and needs robustness assessment
- Pre-deployment check, pre-publication review, pre-decision sanity test

**Success definition:** Attack surface systematically covered. Breakpoints enumerated with severity and estimated probability. Remaining vulnerabilities are documented, not hidden.

**Natural termination:** Systematic coverage of failure modes has been achieved. Novel attacks are no longer surfacing. The work has been hit from enough directions that remaining risk is understood.

**Common failure modes:**
- Attacking only the strongest version, missing peripheral failures
- Conflating probability with severity
- Treating the stress test as ritual rather than genuine attack
- Stopping once one breakpoint is found, rather than enumerating all

**Strategy weighting:** Heavy on adversarial and eliminative methods. Pre-mortem is central. Red team / Blue team separation is often warranted. Phase 3 (Adversarial Stress) effectively becomes the main work of the pipeline.

---

## Type 4: Validate

**Core question:** Is this actually true? Does this claim hold up?

**Recognition cues:**
- "Does this survive scrutiny?", "Is this real?", "Am I fooling myself?"
- A hypothesis, result, or claim needs formal assessment
- Decision to invest further work depends on whether the claim holds
- Doubt after excitement

**Success definition:** Claim is either supported by evidence meeting pre-committed criteria, or it is falsified. The success or failure standard must be set before looking at evidence, not after.

**Natural termination:** Pre-committed evidence threshold is met or contradicted. Epistemic status moves from speculative to plausible, from plausible to grounded, or from claimed to falsified.

**Common failure modes:**
- Setting criteria after collecting evidence
- Confirmation bias in evidence selection
- Accepting weak evidence because the claim is attractive
- Failing to construct the null hypothesis with equal rigour to the claim

**Strategy weighting:** Heavy on formal methods, statistical reasoning, and null hypothesis construction. Bayesian updating appropriate when evidence is probabilistic. Adversarial stress focuses on alternative explanations and methodological critique.

---

## Type 5: Decide

**Core question:** Which option should I pick?

**Recognition cues:**
- "Which one?", "Should I do X or Y?", "I'm torn between..."
- Multiple viable options identified, need to commit
- Decision has significant cost and reversibility matters
- Trade-offs are explicit or need to be made explicit

**Success definition:** One option selected with articulated reasons. Trade-offs acknowledged explicitly. Fallback condition named (when to revisit the decision).

**Natural termination:** One option dominates on the criteria that matter, or an explicit trade-off is accepted. Either way, the decision has been made rather than deferred.

**Common failure modes:**
- Analysis paralysis (continuing to gather information past decision-relevance threshold)
- Anchoring on the first viable option (satisficing when maximising was warranted, or vice versa)
- Ignoring reversibility (treating a reversible decision as irreversible, or vice versa)
- Deciding without specifying what would cause a revisit

**Strategy weighting:** Heavy on multi-criteria decision frameworks, real options analysis, and outside-view base rates. Adversarial stress focuses on why the selected option might be wrong.

---

## Type 6: Execute / Deliver

**Core question:** How do I actually ship this robustly?

**Recognition cues:**
- "I know what I want to build, help me do it right"
- Plan exists, now needs rigour pass before execution
- Concrete deliverable with dependencies, timelines, and operational requirements
- Transition from thinking mode to doing mode

**Success definition:** Shippable plan with operations check passed. Dependencies identified. Timeline realistic. Conflicts with existing commitments resolved. Failure modes mapped with contingencies.

**Natural termination:** Operations checklist passes. All identified dependencies have owners or schedules. The plan is concrete enough to execute without further architectural decisions.

**Common failure modes:**
- Skipping the operations check because the plan "looks right"
- Optimistic timeline estimation (planning fallacy)
- Missing dependencies that surface only during execution
- Failing to account for interaction with existing active work

**Strategy weighting:** Heavy on project management, pre-mortem, and staged deployment thinking. Ecological succession thinking applies (what needs to exist before the next stage is possible?). Adversarial stress focuses on what could prevent delivery.

---

## Type 7: Learn from Failure

**Core question:** What lessons do I extract from what went wrong?

**Recognition cues:**
- "That didn't work. Why?"
- Post-project, post-experiment, post-incident analysis
- Failure or disappointing result needs to produce transferable learning
- The specific event is over; the question is what it reveals

**Success definition:** Testable predictions distilled from the failure. Lessons generalise beyond the specific case. Transferable learning is articulated in a form that will fire when similar situations arise again.

**Natural termination:** Lessons have been formulated at the right level of generality (not so specific they only apply to this case, not so abstract they don't mean anything). Generalisation has been tested against adjacent cases.

**Common failure modes:**
- Hindsight bias (treating the failure as inevitable in retrospect)
- Over-generalising one data point
- Self-serving attribution (blaming external factors too readily)
- Learning the wrong lesson because the proximate cause was visible but the root cause wasn't

**Strategy weighting:** Heavy on root cause analysis, after-action review, and counterfactual reasoning. Pre-mortem inverted: given the failure, what would have prevented it? Adversarial stress focuses on whether the lesson is actually correct.

---

## When the type is unclear

Sometimes a task blends types. Common combinations:

- **Debug + Optimise** → a system has a bug, and you also want to improve it. Handle the debug first (the bug may explain the performance issue), then optimise if still warranted.
- **Stress test + Validate** → these can feel similar. The distinction: stress test looks for breakpoints assuming the claim is approximately correct; validate asks whether the claim is correct in the first place. If unsure, validate first.
- **Decide + Execute** → a decision needs to be made and then delivered. Run Decide to completion before Execute; executing while still deciding produces backtracking.
- **Validate + Learn** → "Did this fail for the reason I think it did?" Run Validate on the proposed cause first, then Learn.

If two types genuinely apply in parallel (rare), the terrain read should surface this and the user can pick the order.

## Recognition heuristics at a glance

| User says | Likely type |
|---|---|
| "Why is X doing Y?" | Debug |
| "How can I make X better?" | Optimise |
| "Where could this break?" | Stress test |
| "Is this actually true?" | Validate |
| "Should I choose A or B?" | Decide |
| "How do I ship this?" | Execute |
| "What can I learn from this failure?" | Learn |

The classification runs silently. Surface it only when the user's signals are ambiguous enough that confirming the type changes the work.
