# Strategy Selection Map

This file maps problem types to recommended strategy selections for exploitation work. It's a starting menu, not a prescription. Strategies are numbered E-01 through E-84 (see `strategy-library.md`).

## How to use this map

For each problem type, the map provides:
- **Core strategies**: tightly matched to this problem type
- **Mandatory adversarial**: an adversarial strategy selected for every problem type
- **Mandatory meta-cognitive**: a meta strategy selected for every problem type
- **Disciplinary lens**: 1 to 2 strategies appropriate to the domain
- **Termination strategy**: one focused on knowing when the work is done

Target selection: **5 to 7 strategies** spanning **at least 4 taxonomy levels**.

Strategies that show up across many problem types are included by reference in each type's menu; the map doesn't assume any single strategy is locked to one type. The selection is what matters, not the exclusivity.

---

## Problem Type: Debug / Diagnose

Root-cause identification is the goal.

**Core strategies (pick 2):**
- E-04 Abductive inference (start from the most surprising symptom)
- E-02 Strong inference (eliminate hypotheses via crucial tests)
- E-22 5 Whys / Root Cause Analysis (trace causal chain to bedrock)
- E-57 Analysis of Competing Hypotheses (matrix of evidence against hypotheses)
- E-31 Diagnostic / differential thinking (rank and discriminate)

**Mandatory adversarial (pick 1):**
- E-13 Devil's advocate (attack the emerging root cause)
- E-66 Dr. House (question all stated assumptions)
- E-43 Contrastive chain (what plausibly-wrong reasoning would fit the same symptoms?)

**Mandatory meta-cognitive (pick 1):**
- E-71 Confidence calibration
- E-73 Strategy switching (if current approach stalls)

**Disciplinary lens (pick 1, context-dependent):**
- E-35 Statistical thinking (if data is involved)
- E-44 Program of Thought (if debuggable in code)
- E-39 Psychological / behavioural (if user behaviour)
- E-41 Ecological systems (if feedback loops suspected)

**Termination strategy:**
- E-65 Sherlock: keep eliminating until what remains, however improbable, explains all symptoms

**Typical selection:** E-04, E-02, E-13, E-71, E-35, E-65 (6 strategies, 5 levels covered)

---

## Problem Type: Optimise

Real improvement with preserved properties.

**Core strategies (pick 2):**
- E-19 Theory of Constraints (find the single bottleneck)
- E-83 Principle of least action (optimise the trajectory, not the step)
- E-33 Engineering thinking (requirements, constraints, trade-offs)
- E-08 Proportional reasoning (magnitude-first triage)
- E-49 Dynamic programming (cache sub-problem solutions)

**Mandatory adversarial (pick 1):**
- E-15 Red vs Blue (argue the improvement is actually a regression)
- E-79 Apoptosis (should we kill this instead of improve it?)
- E-13 Devil's advocate

**Mandatory meta-cognitive (pick 1):**
- E-73 Strategy switching
- E-77 Ensemble blending

**Disciplinary lens (pick 1):**
- E-35 Statistical thinking (distinguish real improvement from noise)
- E-40 Economic thinking (marginal analysis)
- E-55 External observer coaching (what does someone outside see?)

**Termination strategy:**
- E-08 Proportional reasoning applied again: has the effort-to-improvement ratio dropped below threshold?

**Typical selection:** E-19, E-83, E-15, E-73, E-35, E-08 (6 strategies, 5 levels covered)

---

## Problem Type: Stress Test

Systematic coverage of breakpoints.

**Core strategies (pick 2):**
- E-20 Pre-mortem (imagine failure, enumerate causes)
- E-47 Adversarial search / minimax (assume intelligent attacker)
- E-81 Redundancy / degeneracy (where are the single points of failure?)
- E-50 OCD exhaustive verification
- E-58 Centre of gravity analysis (what single vulnerability collapses the whole?)

**Mandatory adversarial (pick 1):**
- E-74 Red team / Blue team sequential
- E-64 Data (exhaustive enumeration, no shortcuts)
- E-66 Dr. House

**Mandatory meta-cognitive (pick 1):**
- E-72 Cognitive load monitoring (stress testing often overwhelms capacity)
- E-70 Strategy selection (was the right attack class chosen?)

**Disciplinary lens (pick 1):**
- E-34 Mathematical thinking (seek counterexamples)
- E-61 Clausewitzian fog (plan for information failure)
- E-51 Autistic pattern extraction (find the exceptions)

**Termination strategy:**
- Novel attacks no longer surface after systematic pass through the library

**Typical selection:** E-20, E-81, E-74, E-72, E-34, E-64 (6 strategies, 5 levels covered)

---

## Problem Type: Validate

Pre-committed criteria. Claim supported or falsified.

**Core strategies (pick 2):**
- E-62 Null hypothesis construction (build the strongest version of "the claim is wrong")
- E-37 Systematic review / meta-analysis
- E-38 Experimental method
- E-03 Bayesian updating (if probabilistic evidence)
- E-42 Self-consistency (multiple independent reasoning paths)

**Mandatory adversarial (pick 1):**
- E-74 Red team / Blue team sequential
- E-15 Red vs Blue adversarial debate
- E-11 Expert panel with devil's advocate

**Mandatory meta-cognitive (pick 1):**
- E-71 Confidence calibration
- E-75 Outside view then inside view

**Disciplinary lens (pick 1):**
- E-35 Statistical thinking
- E-34 Mathematical thinking (if formal claim)
- E-36 Historiographic thinking (if historical claim)
- E-32 Legal / evidentiary thinking

**Termination strategy:**
- E-78 Convergent evolution (has this been independently validated elsewhere?)
- Pre-committed evidence threshold met or contradicted

**Typical selection:** E-62, E-37, E-74, E-71, E-35, E-78 (6 strategies, 5 levels covered)

---

## Problem Type: Decide

Commit to one option with articulated reasons.

**Core strategies (pick 2):**
- E-24 Real options (preserve optionality where cheap)
- E-25 SWOT matrix
- E-28 Utilitarian calculus (if quantifiable)
- E-29 Deontological universalisability (if ethical)
- E-16 Nominal group technique (if diverse input available)

**Mandatory adversarial (pick 1):**
- E-20 Pre-mortem on the selected option
- E-13 Devil's advocate
- E-47 Adversarial search (if competitive)

**Mandatory meta-cognitive (pick 1):**
- E-75 Outside view then inside view (critical for decision-making)
- E-76 Intuition then verification (if expert domain)

**Disciplinary lens (pick 1):**
- E-40 Economic thinking (incentives, marginal analysis)
- E-26 Scenario planning (long-horizon)
- E-67 Atticus Finch (principled)
- E-68 Picard (institutional)

**Termination strategy:**
- E-56 Mountaineering turnaround criterion: was the pre-committed decision threshold reached?
- One option dominates, or an explicit trade-off is accepted

**Typical selection:** E-24, E-25, E-20, E-75, E-40, E-56 (6 strategies, 5 levels covered)

---

## Problem Type: Execute / Deliver

Shippable plan with operations check passed.

**Core strategies (pick 2):**
- E-20 Pre-mortem (enumerate failure modes before execution)
- E-59 Mission command (intent plus flexibility)
- E-23 Backcasting (work backwards from desired end state)
- E-33 Engineering thinking
- E-48 Constraint satisfaction (feasible assignment across all constraints)

**Mandatory adversarial (pick 1):**
- E-61 Clausewitzian fog (plan for friction and information failure)
- E-47 Adversarial search (if competitive delivery)

**Mandatory meta-cognitive (pick 1):**
- E-72 Cognitive load monitoring
- E-77 Ensemble blending

**Disciplinary lens (pick 1):**
- E-54 Periodisation (if long-horizon delivery)
- E-18 OODA loop (if dynamic environment)
- E-41 Ecological systems (if complex dependencies)

**Termination strategy:**
- E-80 DNA repair: error detection and correction designed in
- Operations checklist passes: technical requirements clear, timeline realistic, dependencies identified, resource cost estimated, conflicts with existing commitments resolved

**Typical selection:** E-20, E-59, E-61, E-72, E-54, E-80 (6 strategies, 5 levels covered)

---

## Problem Type: Learn from Failure

Transferable lessons from what went wrong.

**Core strategies (pick 2):**
- E-21 After-action review (what was supposed to happen vs what happened vs why)
- E-22 5 Whys (trace to root, not just proximate, cause)
- E-07 Counterfactual reasoning (what would have changed the outcome?)
- E-43 Contrastive chain of thought
- E-55 External observer coaching

**Mandatory adversarial (pick 1):**
- E-13 Devil's advocate on the proposed lesson
- E-66 Dr. House (is the stated cause actually the real cause?)

**Mandatory meta-cognitive (pick 1):**
- E-71 Confidence calibration (hindsight inflates certainty)
- E-75 Outside view then inside view (hindsight bias specifically)

**Disciplinary lens (pick 1):**
- E-39 Psychological / behavioural (bias in post-failure reasoning)
- E-35 Statistical thinking (is this one data point being over-generalised?)

**Termination strategy:**
- Lesson is formulated at the right generality level (tested against adjacent cases)

**Typical selection:** E-21, E-22, E-13, E-75, E-39, E-07 (6 strategies, 5 levels covered)

---

## Cross-Type Universals

Strategies useful across many problem types:

- E-70 Strategy selection (runs silently at start of every task)
- E-71 Confidence calibration (light-touch verification of certainty levels)
- E-77 Ensemble blending (when high-stakes)
- E-46 Retrieval-augmented reasoning (when external grounding needed)

## Diversity test

Before committing to a selection, run this quick check:

1. **Level coverage**: Selection spans at least 4 of the 13 levels. If not, replace one duplicate with a strategy from a missing level.
2. **Adversarial present**: At least one strategy actively attacks the emerging conclusion rather than supporting it.
3. **Termination coverage**: At least one strategy gives you a principled stopping condition for this problem type.
4. **Redundancy check**: Would removing any one strategy produce the same quality of analysis? If yes, replace it.

Target is **productive diversity**, not comprehensive coverage. The smallest set of strategies whose combination produces rigorous convergence is the goal.

## When to deviate from the map

- **User explicitly requests specific strategies**: honour that; note your selection and proceed.
- **First deployment fails**: re-read the terrain. Often the problem type was misclassified. Re-select from the correct menu.
- **Task sits across two types**: pick the more demanding type (validate over stress test, debug over optimise) and select that type's menu.
- **Highly unusual domain**: supplement with a domain-specific strategy not in the library, flagged as [SPECULATIVE addition].
