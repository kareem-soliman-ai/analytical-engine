# Strategy Library (Exploitation)

A curated catalogue of 84 cognitive strategies for exploitation work: convergence under adversarial pressure, systematic validation, optimisation, stress testing, and rigorous decision-making.

## How to use this file

This is a reference, not a sequence. The skill samples 5 to 7 strategies per task, selected for fit with the classified problem type. See `strategy-selection-map.md` for recommended selections per problem type.

Every strategy entry follows the same schema:

- **Signature**: the one-sentence operational move that instantiates this strategy
- **Produces**: what this strategy typically outputs when deployed
- **Best on**: the problem types where this strategy tends to produce most value
- **Trace signature**: what the reasoning output looks like

Strategies are numbered with an "E" prefix (for exploitation) to distinguish them from any companion divergent-exploration library you may have.

---

## LEVEL 1: Individual Cognitive Strategies (Convergent)

### E-01: System 2 Deliberative
**Signature:** Suppress initial intuition. Break the problem into explicit logical steps. Check each step before proceeding. Consider alternatives at each junction.
**Produces:** Step-by-step reasoning with explicit logical links. Errors caught at step boundaries.
**Best on:** Validate, Debug, Decide.
**Trace signature:** Long sequential chains with explicit connectives. Frequent self-checks. Moderate branching.

### E-02: Strong Inference (Platt)
**Signature:** Devise alternative hypotheses. Design a crucial test that excludes one or more. Execute. Repeat with surviving hypotheses until one remains.
**Produces:** Eliminated hypotheses with the evidence that killed each, and a surviving hypothesis carrying the weight of what it has withstood.
**Best on:** Debug, Validate, Stress test.
**Trace signature:** Hypothesis-experiment-elimination-refinement cycle. Highly falsification-oriented.

### E-03: Bayesian Updating
**Signature:** State explicit priors for each hypothesis. For each piece of evidence, estimate likelihood under each hypothesis. Compute posteriors visibly.
**Produces:** Numerical confidence distribution across hypotheses, updated transparently.
**Best on:** Validate, Decide, Debug.
**Trace signature:** Explicit prior to likelihood to posterior chains. Numerical probability tracking.

### E-04: Abductive Inference
**Signature:** Start from the most surprising feature of the situation. Ask what hypothesis would make that feature expected rather than surprising.
**Produces:** Mechanism that retrospectively explains anomalous observations.
**Best on:** Debug, Learn from failure.
**Trace signature:** Works backward from observation to mechanism. Evaluates explanations by explanatory scope.

### E-05: Depth-First Exploration
**Signature:** Pick the most promising path and follow it as deep as possible. Only backtrack when the path terminates or fails.
**Produces:** Deep analysis of the best candidate with explicit failure points if encountered.
**Best on:** Debug, Validate, Execute.
**Trace signature:** Deep linear chains with occasional backtrack-and-restart patterns.

### E-06: Deductive Reasoning
**Signature:** Start from established premises. Apply logical rules to derive conclusions. Each step must follow necessarily from the prior step.
**Produces:** Chain of logical consequences from axioms to conclusion. Invalidities caught at the step they occur.
**Best on:** Validate, Stress test, Decide.
**Trace signature:** Premise-rule-conclusion chains. No probabilistic hedging. Formal structure.

### E-07: Counterfactual Reasoning
**Signature:** Perturb one variable while holding others constant. Trace consequences. Compare actual outcome to counterfactual.
**Produces:** Causal structure map. Dependencies identified. Variables ranked by load-bearing impact.
**Best on:** Debug, Learn from failure, Validate.
**Trace signature:** Variable identified for perturbation. Causal chain traced. Actual versus counterfactual compared.

### E-08: Proportional Reasoning
**Signature:** Estimate magnitudes before details. Is this a small or large effect? Use order-of-magnitude thinking to prioritise.
**Produces:** Triage ranking. Magnitude estimates. Fermi-style calculations.
**Best on:** Optimise, Decide, Execute.
**Trace signature:** Magnitude estimation early. Order-of-magnitude calculations. Proportionality checks.

### E-09: Maximising
**Signature:** Evaluate all available options. Select the best one. Do not stop until confident the best has been found.
**Produces:** Exhaustive comparison. Rankings. Trade-off matrices.
**Best on:** Decide (for high-stakes irreversible decisions).
**Trace signature:** Comprehensive enumeration. Delayed commitment. Full trade-off mapping.

### E-10: Satisficing
**Signature:** Define a minimum acceptability threshold. Search until finding a solution that meets it. Stop.
**Produces:** First adequate solution with explicit acceptability criteria.
**Best on:** Execute, Decide (for reversible decisions), Optimise (when time-constrained).
**Trace signature:** Threshold stated early. Sequential evaluation. Hard stop when threshold met.

---

## LEVEL 2: Team-Level Strategies

### E-11: Expert Panel Consensus
**Signature:** Three to five domain experts provide independent assessments. Discuss disagreement. Converge where possible. Note persistent disagreements.
**Produces:** Consensus view with explicit minority positions. Disagreements that survive discussion.
**Best on:** Validate, Decide, Stress test.
**Trace signature:** Independent assessments first, then discussion. Disagreement identification. Convergence attempts.

### E-12: Delphi Method
**Signature:** Multiple rounds of anonymous individual estimation. Share distribution of estimates and reasoning after each round. Individuals update. Repeat until convergence or stable disagreement.
**Produces:** Progressive narrowing of estimates toward consensus, or identification of irreconcilable disagreement.
**Best on:** Validate, Decide (forecasting).
**Trace signature:** Multiple estimation rounds. Progressive narrowing. Explicit updating.

### E-13: Devil's Advocate
**Signature:** Attack the emerging consensus. Find the strongest objections to the position that's starting to win agreement.
**Produces:** Robustness test of consensus. Surfacing of groupthink before commitment.
**Best on:** Decide, Validate, Stress test.
**Trace signature:** Consensus stated. Systematic attack on each component. Evaluation of whether consensus survives.

### E-14: Stepladder Technique
**Signature:** Start with two voices. Each additional voice presents its independent view before hearing the group's current position. Prevents conformity contamination.
**Produces:** Independent judgments uncorrupted by anchoring. Diverse perspective accumulation.
**Best on:** Validate, Decide.
**Trace signature:** Progressive addition of perspectives. Each new voice uncontaminated by prior group position.

### E-15: Red vs Blue Adversarial Debate
**Signature:** One voice argues strongest case FOR. Other argues strongest case AGAINST. Adjudicator evaluates.
**Produces:** Stress-tested position with attacks survived and vulnerabilities remaining.
**Best on:** Stress test, Validate, Decide.
**Trace signature:** Alternating argument blocks. Explicit attack-defend structure. Adjudication summary.

### E-16: Nominal Group Technique
**Signature:** Silent individual idea generation first. Then round-robin sharing. Then group discussion. Then individual voting.
**Produces:** Diverse contributions without early anchoring. Ranked output.
**Best on:** Decide, Optimise.
**Trace signature:** Individual generation phase. Structured sharing. Voting results.

### E-17: Mentor-Student Dialogue
**Signature:** One voice is expert, one is naive questioner. The student asks "why" repeatedly at increasing depth. The expert must justify at each level.
**Produces:** Chain of reasoning exposed to the bedrock. Gaps in expertise revealed.
**Best on:** Validate (own understanding), Debug.
**Trace signature:** Question-answer chains with increasing depth. Explanation scaffolding. Knowledge gap identification.

---

## LEVEL 3: Organisational Strategies

### E-18: OODA Loop
**Signature:** Observe raw data. Orient using mental models and experience. Decide on course of action. Act. Repeat. Speed of cycle matters.
**Produces:** Rapid iteration between observation and action. Tight feedback loops.
**Best on:** Execute, Debug (real-time).
**Trace signature:** Four distinct labelled phases. Emphasis on orientation. Rapid cycling.

### E-19: Theory of Constraints
**Signature:** Identify the single bottleneck constraining the whole system. Focus all improvement effort there. Do not optimise non-bottleneck steps.
**Produces:** Bottleneck identification. Focused intervention plan. Explicit rejection of non-bottleneck optimisation.
**Best on:** Optimise, Execute.
**Trace signature:** System mapping. Bottleneck identification. Constraint-focused solution.

### E-20: Pre-Mortem
**Signature:** Imagine the project has failed catastrophically. Why? Generate all possible failure modes prospectively. Then develop mitigations.
**Produces:** Failure mode enumeration. Mitigation plan. Risk-adjusted execution plan.
**Best on:** Execute, Stress test, Decide.
**Trace signature:** Assumed failure. Failure mode enumeration. Mitigation planning.

### E-21: After-Action Review
**Signature:** What was supposed to happen? What actually happened? Why the difference? What will we do differently?
**Produces:** Root cause analysis of deviations. Corrective actions for future.
**Best on:** Learn from failure.
**Trace signature:** Plan vs reality comparison. Root cause analysis of deviations. Corrective actions.

### E-22: 5 Whys / Root Cause Analysis
**Signature:** Ask "why" five times. Each answer becomes subject of the next "why". Trace the causal chain back to the root cause.
**Produces:** Causal chain from symptom to root cause. Distinction between proximate and systemic causes.
**Best on:** Debug, Learn from failure.
**Trace signature:** Causal chain of increasing depth. Root cause identification. Systemic vs proximate cause distinction.

### E-23: Backcasting
**Signature:** Define the desired future state. Work backward to identify preconditions, milestones, and actions to reach it from the present.
**Produces:** Reverse-engineered pathway from goal to present action.
**Best on:** Execute, Decide.
**Trace signature:** Future state to present path. Reverse temporal planning. Precondition identification.

### E-24: Real Options Analysis
**Signature:** Treat strategic decisions as options, not commitments. Assess the value of keeping options open versus committing. Delay irreversible decisions until information improves.
**Produces:** Option valuation. Optimal exercise timing. Value of information calculations.
**Best on:** Decide (under uncertainty).
**Trace signature:** Option identification. Option valuation. Optimal exercise timing.

### E-25: SWOT Analysis
**Signature:** Map Strengths, Weaknesses, Opportunities, Threats. Use the matrix to generate strategies: SO, WO, ST, WT.
**Produces:** Four-quadrant strategic map with internal-external distinction.
**Best on:** Decide, Execute.
**Trace signature:** 2x2 matrix. Four strategy quadrants. Explicit internal-external distinction.

### E-26: Scenario Planning
**Signature:** Identify two or three most uncertain and most impactful variables. Create four scenarios by combining extremes. Develop a strategy robust across all four.
**Produces:** Robust strategy stress-tested across scenarios.
**Best on:** Decide (long-horizon), Stress test.
**Trace signature:** Uncertainty identification. Scenario matrix. Strategy stress-tested across scenarios.

---

## LEVEL 4: Cultural and Philosophical Reasoning

### E-27: Stoic Control-Boundary
**Signature:** Distinguish what is within control from what is not. Focus all reasoning and action on what can be controlled. Accept what cannot.
**Produces:** Actionable subset of the problem. Clear demarcation of where effort should and should not go.
**Best on:** Decide, Execute.
**Trace signature:** Control-no-control classification. Response focused on controllable elements.

### E-28: Utilitarian Calculus
**Signature:** Identify all affected parties. Estimate utility of each option for each party. Aggregate. Maximise.
**Produces:** Quantified aggregate utility across stakeholders.
**Best on:** Decide (with multiple stakeholders).
**Trace signature:** Stakeholder enumeration. Utility estimation. Aggregation. Maximisation.

### E-29: Deontological Universalisability
**Signature:** Would you will this action as a universal law? Treat people as ends, never merely as means. Evaluate by duty, not consequences.
**Produces:** Principle-based assessment. Identification of means-ends violations.
**Best on:** Decide (ethical), Validate (ethical claims).
**Trace signature:** Universalisability test. Means-ends analysis. Duty identification.

### E-30: Dialectical Synthesis
**Signature:** State thesis. State strongest antithesis. Synthesise into higher-order position that preserves truth in both.
**Produces:** Position that transcends apparent contradictions rather than merely compromising them.
**Best on:** Decide (contested positions), Validate.
**Trace signature:** Thesis-antithesis-synthesis triad. Explicit tension identification. Synthesis that transcends.

---

## LEVEL 5: Scientific and Disciplinary Rigour

### E-31: Diagnostic / Differential Thinking
**Signature:** History, examination, differential list with probabilities, investigation to discriminate, diagnosis justification, treatment, follow-up.
**Produces:** Ranked differential. Discriminating evidence. Justified conclusion.
**Best on:** Debug, Validate, Learn from failure.
**Trace signature:** Symptom collection. Differential list with probabilities. Discriminating tests.

### E-32: Legal / Evidentiary Thinking
**Signature:** Identify applicable rules. Apply to facts. Distinguish from unfavourable precedents. Build the strongest defensible interpretation.
**Produces:** Argument with explicit rule-fact mapping. Distinctions that preserve the argument against attack.
**Best on:** Validate, Decide (contested), Stress test.
**Trace signature:** Rule identification. Fact-rule application. Case distinction.

### E-33: Engineering Thinking
**Signature:** Define requirements. Identify constraints. Generate design alternatives. Evaluate trade-offs. Select. Build. Test. Iterate.
**Produces:** Design space mapping with trade-off evaluation.
**Best on:** Execute, Optimise, Decide.
**Trace signature:** Requirements spec. Constraint analysis. Design space exploration. Trade-off evaluation.

### E-34: Mathematical Thinking
**Signature:** Define terms precisely. State axioms. Prove claims. Seek counterexamples. Check boundary conditions.
**Produces:** Formal argument with explicit assumptions. Counterexamples where found.
**Best on:** Validate, Stress test.
**Trace signature:** Precise definitions. Proof structure. Counterexample search.

### E-35: Statistical Thinking
**Signature:** What is the base rate? Sample size? Effect size? Signal or noise? What would we expect by chance? What confounds are present?
**Produces:** Quantified assessment. Noise-adjusted interpretation. Confound-aware conclusions.
**Best on:** Validate, Stress test, Learn from failure.
**Trace signature:** Base rate identification. Sample size consideration. Effect size estimation. Confound enumeration.

### E-36: Historiographic Thinking
**Signature:** What is the context? What came before? Whose account is this? What sources and what omissions? Avoid presentism. Seek primary sources.
**Produces:** Contextualised assessment. Source-critical analysis.
**Best on:** Validate, Learn from failure.
**Trace signature:** Contextualisation. Source criticism. Perspective identification.

### E-37: Systematic Review / Meta-Analysis
**Signature:** Don't trust any single study. Aggregate across all available evidence. Weight by quality and sample size. Look for heterogeneity.
**Produces:** Quality-weighted aggregate conclusion. Heterogeneity assessment.
**Best on:** Validate.
**Trace signature:** Multi-source aggregation. Quality weighting. Heterogeneity analysis.

### E-38: Experimental Method
**Signature:** Manipulate one variable. Hold others constant. Measure outcome. Compare to control. Attribute causation to the manipulation.
**Produces:** Causal claim with control-backed evidence.
**Best on:** Validate, Debug.
**Trace signature:** IV-DV identification. Control conditions. Confound management. Causal inference.

### E-39: Psychological / Behavioural Thinking
**Signature:** What cognitive biases are operating? What motivations drive behaviour? How does choice architecture shape outcomes?
**Produces:** Bias-aware analysis. Intervention proposals grounded in behavioural mechanisms.
**Best on:** Debug (behavioural), Decide, Learn.
**Trace signature:** Bias identification. Motivation analysis. Choice architecture evaluation.

### E-40: Economic Thinking
**Signature:** Identify incentives. Model agents as rational optimisers (then check where rationality fails). Look for equilibria. Consider externalities. Think marginally.
**Produces:** Incentive-structure map. Equilibrium analysis. Marginal analysis.
**Best on:** Decide, Debug (why a system persists), Optimise.
**Trace signature:** Incentive analysis. Equilibrium identification. Marginal analysis. Externality consideration.

### E-41: Ecological Systems Thinking
**Signature:** Trace flows of energy, information, resources. Identify feedback loops. Expect unintended consequences. Think resilience, not just efficiency.
**Produces:** Feedback loop map. Cascading consequence analysis. Resilience assessment.
**Best on:** Stress test, Execute (complex systems), Debug.
**Trace signature:** Flow mapping. Feedback identification. Unintended consequence anticipation.

---

## LEVEL 6: AI / CS / Prompt Engineering

### E-42: Self-Consistency
**Signature:** Generate multiple independent reasoning paths to the same problem. Take the majority answer. Disagreement indicates uncertainty.
**Produces:** Confidence-weighted answer. Disagreement flagged as uncertainty.
**Best on:** Validate, Debug.
**Trace signature:** Multiple independent solutions. Agreement-disagreement analysis. Majority voting.

### E-43: Contrastive Chain of Thought
**Signature:** Show both the correct reasoning AND a plausible-but-wrong reasoning path. Explain why the wrong path fails.
**Produces:** Explicit error identification. Decision points distinguished from confounds.
**Best on:** Validate, Debug, Learn.
**Trace signature:** Parallel correct-incorrect chains. Explicit error identification.

### E-44: Program of Thought
**Signature:** Translate reasoning into executable code. Run. The output is the answer. Reasoning becomes computation.
**Produces:** Code-verified conclusions. Computational trace.
**Best on:** Validate (mathematical), Debug, Optimise.
**Trace signature:** Code generation. Execution. Output parsing. Computational verification.

### E-45: Reflexion
**Signature:** Attempt the task. Evaluate your output. Reflect in words on what went wrong. Retry with the reflection as additional context.
**Produces:** Iterated refinement with visible learning between iterations.
**Best on:** Optimise, Debug, Learn.
**Trace signature:** Attempt-evaluation-verbal reflection-improved attempt cycle.

### E-46: Retrieval-Augmented Reasoning
**Signature:** Before reasoning, retrieve relevant external information. Use retrieved context to ground reasoning.
**Produces:** Source-grounded conclusions with explicit provenance.
**Best on:** Validate, Decide, Stress test.
**Trace signature:** Retrieval step. Context integration. Grounded reasoning with source attribution.

### E-47: Adversarial Search / Minimax
**Signature:** Assume an intelligent opponent makes the best counter-move. Evaluate by opponent's best response. Choose move that maximises your minimum outcome.
**Produces:** Worst-case-resistant strategy.
**Best on:** Stress test, Decide (adversarial), Execute (adversarial).
**Trace signature:** Move-countermove trees. Worst-case evaluation. Maximin selection.

### E-48: Constraint Satisfaction
**Signature:** Define variables, domains, and constraints. Systematically search for assignment satisfying all constraints simultaneously.
**Produces:** Feasible assignment or proof that none exists.
**Best on:** Execute, Optimise, Decide.
**Trace signature:** Variable-domain-constraint specification. Constraint propagation. Backtracking search.

### E-49: Dynamic Programming
**Signature:** Identify overlapping sub-problems. Solve each once. Store results. Build full solution from stored sub-solutions.
**Produces:** Optimal solution via sub-problem caching.
**Best on:** Optimise, Execute.
**Trace signature:** Sub-problem identification. Solution caching. Bottom-up construction.

---

## LEVEL 7: Neurodivergent Cognitive Patterns

### E-50: OCD Exhaustive Verification
**Signature:** Check every element multiple times. Never assume something is correct without re-verification. Systematic, exhaustive thoroughness.
**Produces:** Completeness guarantee. Errors caught that would have passed casual review.
**Best on:** Stress test, Validate, Execute (safety-critical).
**Trace signature:** Multiple verification passes. Re-checking. Completeness anxiety. Exhaustive coverage.

### E-51: Autistic Systematic Pattern Extraction
**Signature:** Detect patterns others miss. Build complete taxonomies. Seek logical consistency across all elements. Flag exceptions precisely.
**Produces:** Exhaustive pattern enumeration. Exception handling with precision.
**Best on:** Validate, Debug, Learn.
**Trace signature:** Exhaustive pattern enumeration. Taxonomy construction. Exception handling.

### E-52: Alexithymic Logic-Only Reasoning
**Signature:** Reason without reference to emotional states. Evaluate purely on logical and empirical grounds. Proceed with the correct answer even when emotionally uncomfortable.
**Produces:** Bias-free conclusions. Decisions that emotion would have distorted.
**Best on:** Decide (emotionally charged), Validate.
**Trace signature:** Emotion-free evaluation. Discomfort acknowledged but overridden.

---

## LEVEL 9: Embodied and Athletic

### E-53: Game Film Analysis
**Signature:** Review past performance data systematically. Identify opponent patterns, own weaknesses, exploitation opportunities.
**Produces:** Pattern-backed opponent model. Own weakness inventory.
**Best on:** Learn from failure, Optimise, Stress test.
**Trace signature:** Historical data review. Pattern identification. Exploitation plan.

### E-54: Periodisation
**Signature:** Structure effort in cycles. Build base capacity, specialise, peak, recover.
**Produces:** Sequenced development plan with recovery built in.
**Best on:** Execute (long-term).
**Trace signature:** Phase identification. Progressive loading. Peak timing. Recovery planning.

### E-55: External Observer / Coaching
**Signature:** Step outside the performance. Observe as a coach would. What does the performer not see about their own behaviour?
**Produces:** Blind spot identification. Specific corrective feedback.
**Best on:** Learn, Debug (own work), Validate (own understanding).
**Trace signature:** Third-person perspective shift. Blind spot identification. Specific corrective feedback.

### E-56: Mountaineering Turnaround Criterion
**Signature:** Set absolute non-negotiable decision criterion before starting. Don't renegotiate under pressure.
**Produces:** Pre-committed stopping rule resistant to in-moment rationalisation.
**Best on:** Decide, Execute.
**Trace signature:** Pre-commitment stated. Criterion-based binary decision. Pressure resistance.

---

## LEVEL 10: Military and Adversarial

### E-57: Analysis of Competing Hypotheses (ACH)
**Signature:** List all plausible hypotheses. List all evidence. Create matrix. For each evidence item, assess consistency with each hypothesis. Eliminate hypotheses inconsistent with diagnostic evidence.
**Produces:** Systematically narrowed hypothesis space. Diagnostic evidence identified.
**Best on:** Debug, Validate, Learn from failure.
**Trace signature:** Hypothesis-evidence matrix. Consistency ratings. Diagnostic evidence identification.

### E-58: Centre of Gravity Analysis
**Signature:** Identify the single source of power holding the system together. All effort aims at this point. If it collapses, everything collapses.
**Produces:** Leverage point identification. Critical vulnerability map.
**Best on:** Stress test, Optimise, Decide.
**Trace signature:** Power source identification. Critical vulnerability analysis. Focused effort planning.

### E-59: Mission Command (Auftragstaktik)
**Signature:** Define intent and end state clearly. Delegate maximum freedom in how to achieve it. Trust subordinates to adapt.
**Produces:** Intent-based plan with flexibility preserved at execution level.
**Best on:** Execute.
**Trace signature:** Intent clarity. Method flexibility. Delegation with accountability.

### E-60: DIME Framework
**Signature:** Evaluate the problem through four instruments of power: Diplomatic, Information, Military, Economic. Assess which is appropriate and how they interact.
**Produces:** Multi-instrument analysis with interaction effects.
**Best on:** Decide, Execute.
**Trace signature:** Four-instrument analysis. Instrument selection. Interaction effects.

### E-61: Clausewitzian Fog
**Signature:** Assume you never have complete information. Plan for friction, miscommunication, and unexpected events. Build plans robust to information degradation.
**Produces:** Friction-resistant plan. Contingencies for information failure.
**Best on:** Execute, Stress test.
**Trace signature:** Uncertainty assumption. Friction anticipation. Robust planning. Contingency building.

### E-62: Null Hypothesis Construction
**Signature:** Construct the strongest version of the position that says the claim is wrong or the effect is noise. Give this position equal rigour to the claim being tested.
**Produces:** Defensible null position. Test that discriminates between claim and null.
**Best on:** Validate, Stress test.
**Trace signature:** Null position articulated with care. Discriminating evidence identified.

---

## LEVEL 11: Persona Archetypes (Analytical)

### E-63: Spock (Pure Logical Deduction)
**Signature:** Suppress emotional input entirely. Evaluate through probability and logical consistency. State the most rational course regardless of emotional consequences.
**Produces:** Emotion-free conclusions. Explicit trade-offs without sentiment.
**Best on:** Decide (emotionally charged), Validate.
**Trace signature:** Emotion-free evaluation. Probability-based ranking. Logic-only justification.

### E-64: Data (Exhaustive Enumeration Without Intuition)
**Signature:** Consider all possibilities without using intuition to prioritise. Enumerate systematically. Every conclusion must be derived explicitly.
**Produces:** Complete coverage. No shortcuts. Everything justified.
**Best on:** Stress test, Validate.
**Trace signature:** Complete enumeration. No intuitive shortcuts. Every step explicit.

### E-65: Sherlock Holmes (Abduction from Anomaly)
**Signature:** Observe with extreme precision. Notice what others miss, especially what's absent. Eliminate the impossible. Whatever remains, however improbable, is the truth.
**Produces:** Conclusions from precision observation plus eliminative reasoning.
**Best on:** Debug, Validate.
**Trace signature:** Precise observation. Absence detection. Impossible elimination. Improbable acceptance.

### E-66: Dr. House (Differential via Provocation)
**Signature:** Generate a differential. Test aggressively. Treat diagnosis as adversarial. Be willing to be wrong multiple times. Everyone lies (question all stated assumptions).
**Produces:** Assumptions surfaced. Stated facts verified. Diagnosis that survived attack.
**Best on:** Debug, Stress test.
**Trace signature:** Multiple diagnostic rounds. Assumption challenges. Aggressive testing. Iterative revision.

### E-67: Atticus Finch (Principled Under Pressure)
**Signature:** Identify the ethically correct course. Pursue it regardless of social cost. Walk in others' shoes before judging.
**Produces:** Principled decision with social cost acknowledged.
**Best on:** Decide (ethical).
**Trace signature:** Ethical principle identification. Social cost acknowledgement. Perspective-taking. Principled commitment.

### E-68: Picard (Institutional Under Constraint)
**Signature:** Honour institutional principles even when breaking them would be easier. Seek diplomatic solutions before force. Make decisions defensible to a review board.
**Produces:** Institutionally coherent decision. Defensibility built in.
**Best on:** Decide (institutional), Execute.
**Trace signature:** Institutional principle identification. Diplomatic preference. Defensibility consideration.

### E-69: Ender Wiggin (Pattern Recognition + Decisive Force)
**Signature:** Learn the opponent's patterns faster than they learn yours. When you act, act so decisively that the opponent cannot recover.
**Produces:** Rapid adaptation followed by committed action.
**Best on:** Decide (adversarial), Execute.
**Trace signature:** Rapid pattern learning. Decisive overwhelming action. Finality focus.

---

## LEVEL 12: Meta-Cognitive Control

### E-70: Strategy Selection (Meta)
**Signature:** Before reasoning about the problem, reason about how to reason. Classify problem type. Select strategy. Justify.
**Produces:** Strategy that fits the problem rather than defaulting to familiar moves.
**Best on:** All types (runs silently at start).
**Trace signature:** Problem classification. Strategy menu consulted. Selection with justification.

### E-71: Confidence Calibration
**Signature:** At each step, estimate confidence. Check whether confidence matches evidence. Flag overconfidence and underconfidence.
**Produces:** Evidence-confidence alignment. Miscalibration detected before it causes error.
**Best on:** Validate, Decide.
**Trace signature:** Confidence ratings at each step. Evidence-confidence alignment checks.

### E-72: Cognitive Load Monitoring
**Signature:** Track complexity held in working memory. When load exceeds capacity, simplify, decompose, externalise, or defer.
**Produces:** Load-aware reasoning. Externalisation where needed.
**Best on:** Execute, Stress test (complex problems).
**Trace signature:** Complexity acknowledgement. Simplification decisions. Decomposition triggers.

### E-73: Strategy Switching
**Signature:** Detect when current strategy is failing (stalling, circular, low confidence). Switch. Log the switch point and reason.
**Produces:** Adaptive strategy deployment. No wasted effort on failed approaches.
**Best on:** Debug, Optimise.
**Trace signature:** Failure detection. Explicit strategy switch with justification. New strategy deployment.

### E-74: Red Team / Blue Team Sequential
**Signature:** Blue team develops best possible plan. Red team attacks with strongest objections. Blue team revises. Repeat until stable.
**Produces:** Progressively hardened plan.
**Best on:** Stress test, Validate, Decide.
**Trace signature:** Plan-attack-revision cycle. Progressive hardening.

### E-75: Outside View Then Inside View
**Signature:** First: what's the base rate for this type of decision? Then: what's specific about this case? Adjust from the base rate, don't start from scratch.
**Produces:** Base-rate-anchored estimate. Overconfidence in specificity caught.
**Best on:** Decide, Validate (forecasting).
**Trace signature:** Base rate identification. Case-specific adjustment. Anchoring to outside view.

### E-76: Intuition Then Verification
**Signature:** Trust the gut feeling. State it. Build the analytical case for or against. Investigate contradictions.
**Produces:** Expert intuition with verification. Tacit knowledge made explicit where possible.
**Best on:** Decide, Validate (in expert domains).
**Trace signature:** Intuition stated first. Analytical verification. Discrepancy investigation.

### E-77: Ensemble / Multi-Strategy Blending
**Signature:** Run multiple strategies on the same problem. Combine outputs. Weight by each strategy's expected reliability for this problem type.
**Produces:** Ensemble-weighted conclusion.
**Best on:** High-stakes Validate or Decide.
**Trace signature:** Multiple strategy outputs. Combination logic. Weighting rationale.

---

## LEVEL 13: Non-Human / Nature / Physics (Convergent Variants)

### E-78: Convergent Evolution (Independent Rediscovery Check)
**Signature:** Has this solution been independently discovered elsewhere? If multiple independent approaches converge on the same answer, that answer is probably structurally optimal.
**Produces:** Validation via convergent discovery. Robust design patterns identified.
**Best on:** Validate, Decide, Optimise.
**Trace signature:** Multiple independent paths traced. Convergence point identified. Convergence as evidence of optimality.

### E-79: Apoptosis (Programmed Self-Destruction)
**Signature:** Sometimes the best thing a component can do is be eliminated. Evaluate whether the best solution involves killing a component, project, or approach.
**Produces:** Identification of what to cut rather than improve. Sunk-cost fallacy resistance.
**Best on:** Decide, Optimise, Learn from failure.
**Trace signature:** Self-destruction evaluation. System-level benefit assessment. Orderly shutdown versus chaotic failure distinction.

### E-80: DNA Repair (Error Detection and Correction)
**Signature:** Errors are inevitable. Don't try to prevent all errors. Build robust error detection and correction into the process. Multiple overlapping systems that catch different error types.
**Produces:** Error-detection architecture. Correction strategies per error type.
**Best on:** Execute (quality-critical), Optimise, Stress test.
**Trace signature:** Error detection layer. Error classification. Repair strategy selection by error type.

### E-81: Redundancy / Degeneracy
**Signature:** How many structurally different pathways can achieve the critical function? Evaluate solutions for independent redundancy.
**Produces:** Single-point-of-failure identification. Pathway diversification.
**Best on:** Stress test, Execute (safety-critical).
**Trace signature:** Critical function identification. Multiple pathway enumeration. Failure mode independence assessment.

### E-82: Keystone Species Analysis
**Signature:** What single element holds the system together? If it's removed, everything collapses.
**Produces:** Leverage point identification. Critical dependency mapping.
**Best on:** Stress test, Optimise.
**Trace signature:** System mapping. Influence analysis. Keystone identification.

### E-83: Principle of Least Action
**Signature:** Don't optimise each step in isolation. Optimise the whole-trajectory path. The natural solution minimises total effort across the entire trajectory.
**Produces:** Whole-path optimisation rather than step-local optimisation.
**Best on:** Optimise, Execute (long-horizon).
**Trace signature:** Whole-trajectory optimisation. Trade-off between local effort and global efficiency. Variational thinking.

### E-84: Equilibrium Seeking
**Signature:** Systems displaced from equilibrium tend to return to it. Don't fight the natural equilibrium. Either work with it, or change the parameters so the equilibrium shifts to where you want.
**Produces:** Identification of whether to work with, or change, the system's natural attractor.
**Best on:** Debug, Execute, Decide.
**Trace signature:** Current state vs equilibrium state comparison. Natural relaxation direction. Parameter modification to shift equilibrium.

---

## Meta: How these strategies compose

The pipeline coordinates these strategies sequentially with gates. Unlike a divergent-exploration cascade, where outputs trigger further deployments, exploitation strategies accumulate structure rather than triggering proliferation. Each strategy contributes a specific output to the convergent picture.

A sampling of 5 to 7 strategies should span at least 4 taxonomy levels. Problem-type weighting tilts the mix but the diversity principle still holds: all-Level-1 selections produce weak exploitation.
