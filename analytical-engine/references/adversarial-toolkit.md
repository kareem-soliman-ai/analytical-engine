# Adversarial Toolkit

Phase 3 of the exploitation pipeline applies adversarial stress to whatever has been produced so far. This reference describes the specific attacks deployed and how to select among them.

The work must survive this phase or be revised. Surviving doesn't mean being unscathed; it means the remaining vulnerabilities are named and documented, not hidden.

## The principle of independent attack

Generator and Evaluator separation matters. The attacking voice in Phase 3 must not see the defending voice's strongest version first. If you've just built an argument, don't immediately attack it yourself in the same reasoning thread; you'll anchor on the defence's strongest framing. Instead, step outside and attack as if hearing the claim for the first time.

Operationally: after the main work is produced, declare Phase 3 explicitly and take an attacker's posture. "From the attacker's position, the strongest case against this is..."

## The six attack classes

### Attack Class 1: Logical / Structural

Does the argument hold together? Are the inferences valid? Are the premises consistent with each other?

**Specific attacks:**
- **Inference audit**: For each claimed entailment, is the inference actually valid? "Because X, therefore Y" fails if Y doesn't follow.
- **Premise contradiction**: Do the stated premises imply a contradiction when taken together? Hidden contradictions are common in complex arguments.
- **Hidden premise surfacing**: What unstated assumption is the argument standing on? If surfaced and questioned, does the argument survive?
- **Counterexample search**: Can I construct a specific case that satisfies the premises but violates the conclusion? One counterexample refutes a universal claim.

**When to deploy:** Validate, Debug, Decide. Any argument claiming logical structure.

### Attack Class 2: Mechanistic / Causal

The claim may be logically valid but the mechanism it proposes may not work.

**Specific attacks:**
- **Mechanism breakdown**: Walk through the proposed mechanism step by step. At what step does it fail? What physical, biological, economic, or computational constraint breaks?
- **Scale check**: Does the mechanism work at the scale it's being applied to? Mechanisms that work at one scale routinely fail at another.
- **Substrate independence check**: Is the mechanism actually independent of the specific substrate, or is the analogy superficial?
- **Causality vs correlation**: Is there a confound that explains the apparent causal link without the proposed mechanism?

**When to deploy:** Debug, Validate. Any claim that "X causes Y" or "X produces Y through mechanism M."

### Attack Class 3: Empirical / Evidential

The argument may be valid and the mechanism plausible, but the evidence doesn't support the conclusion as strongly as claimed.

**Specific attacks:**
- **Base rate neglect**: What's the prior probability of this conclusion being true? Is the evidence strong enough to shift the prior materially?
- **Sample size critique**: Is the evidence base adequate for the conclusion drawn? Generalising from small N?
- **Selection effect**: How was the evidence collected? Were contrary observations filtered out, accidentally or deliberately?
- **Effect size minimisation**: Is the observed effect actually meaningful, or statistically significant but practically trivial?
- **Alternative explanation**: What else could produce the same evidence pattern? Is the proposed explanation the best, or just the first one considered?

**When to deploy:** Validate, Learn from failure, Debug. Any evidence-backed claim.

### Attack Class 4: Null Hypothesis Construction

Build the strongest version of the position that says the claim is wrong, the effect is noise, or the observation is coincidence. Give this position equal rigour to the original claim.

**Specific attacks:**
- **Strongest null**: What's the most defensible position that denies the claim?
- **Coincidence framing**: Could this be coincidence? How frequently would we expect this pattern by chance?
- **Regression to the mean**: Is what's being observed just regression, not a real effect?
- **Publication / selection bias**: Is the observed pattern a filtering artifact rather than a real phenomenon?
- **Skeptic's steelman**: How would a sophisticated skeptic, acting in good faith, explain this without accepting the claim?

**When to deploy:** Validate, Stress test. Always when the claim is exciting (exciting claims demand stronger null construction).

### Attack Class 5: Pre-Mortem / Failure Enumeration

Assume the plan or claim has already failed. Trace back why.

**Specific attacks:**
- **Catastrophic failure imagined**: Six months from now, this has failed completely. Why? Generate the top five plausible failure stories.
- **Degradation modes**: Not total failure, but gradual failure. What deteriorates first? Second? Third?
- **Corner case enumeration**: What inputs, conditions, or situations produce unexpected behaviour?
- **Adversarial input**: If someone wanted this to fail, what input could they provide?
- **Environmental drift**: What assumptions about the environment, if they changed, would break this?

**When to deploy:** Stress test (central), Execute, Decide. Any plan or commitment.

### Attack Class 6: Cost-Benefit / Strategic

The claim or plan may be correct but still not worth pursuing, or pursuing in this form.

**Specific attacks:**
- **Opportunity cost**: What else could be done with these resources? Is this the best use?
- **Hidden cost surfacing**: What costs have not been counted? Maintenance, integration, reputation, attention?
- **Asymmetric downside**: What's the worst case? Does the downside risk dominate the expected value?
- **Reversibility check**: If this is irreversible and wrong, what's the cost of the lock-in?
- **Apoptosis consideration**: Should this be killed rather than pursued? (E-79)

**When to deploy:** Decide, Execute, Learn from failure.

---

## Selection matrix

How to pick attack classes by problem type:

| Problem Type | Mandatory | Strong fit | Optional |
|---|---|---|---|
| Debug | Mechanistic, Logical | Empirical | Null |
| Optimise | Cost-benefit, Mechanistic | Pre-mortem | Empirical |
| Stress test | Pre-mortem, Null | All others | (all apply) |
| Validate | Null, Empirical | Logical, Mechanistic | Cost-benefit |
| Decide | Cost-benefit, Pre-mortem | Null | Logical |
| Execute | Pre-mortem, Cost-benefit | Mechanistic | Logical |
| Learn from failure | Mechanistic, Empirical | Null | Pre-mortem |

Minimum deployment: **2 attack classes** per task, including the mandatory ones. More attacks for higher-stakes work.

## The three outputs of Phase 3

Every Phase 3 deployment produces:

1. **Attacks survived**: which attack classes were applied and the work withstood them
2. **Vulnerabilities identified**: where the work is weak, with severity estimates
3. **Revision suggestions**: for each vulnerability, what would strengthen the work

If the vulnerabilities are severe, return to earlier phases to revise. If the vulnerabilities are documented and acceptable, proceed to termination.

## Attack quality check

A Phase 3 that produces no attacks survived and no vulnerabilities is a failed Phase 3. Either:

- The attacks were weak (didn't land). Redo with stronger attacks.
- The attacks were pulled (Generator-Evaluator separation failed). Restart with explicit attacker posture.
- The work is genuinely bulletproof (extremely rare; should prompt suspicion rather than celebration).

A good Phase 3 produces real vulnerabilities, often several, and the question is how severe they are and whether the work can be revised to address them.

## Anti-patterns

- **Ritual adversariality**: going through the motions of attack without genuine engagement. Flag this explicitly and restart the phase.
- **Steelman of your own position**: attacking the strongest version of what you just built is still attacking your own construction. Shift perspective genuinely.
- **Attack-and-defend in same voice**: if the Generator and Evaluator are both you without explicit separation, the separation isn't real. Declare phase transitions explicitly.
- **Over-attacking**: in pursuit of rigour, demolishing work that was merely exploratory rather than publication-ready. Calibrate attack severity to rigour demand.
