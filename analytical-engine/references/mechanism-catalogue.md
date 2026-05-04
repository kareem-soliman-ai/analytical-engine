# Mechanism Catalogue

Cross-domain mechanisms indexed by structural dynamic. Use during Cross-Domain Search and Mechanism Import operations. Organised by the type of problem the mechanism addresses.

## Table of Contents

1. Coordination Without Central Control
2. Balancing Exploration and Exploitation
3. Managing Uncertainty
4. Detecting Weak Signals in Noise
5. Preventing System Capture / Drift
6. Scaling Without Losing Quality
7. Structural Adaptation Under Pressure

---

## 1. Coordination Without Central Control

**Structural dynamic:** Multiple independent units must produce coherent collective behaviour without a single controller.

| Domain | System | Mechanism | Transplant Potential |
|---|---|---|---|
| Biology | Ant colonies | Stigmergy — indirect coordination through environmental modification. Each ant modifies the environment (pheromone trail), and others respond to the modified environment, not to each other. | Multi-agent systems where direct inter-agent communication is expensive. Agents modify shared artifacts rather than messaging. |
| Economics | Market pricing | Price signals as compressed information packets. No participant needs to know the full state of the system; local price information is sufficient for globally efficient allocation. | Agent coordination through shared state objects rather than full-context sharing. Each agent reads a compressed state, acts, and updates it. |
| Music | Jazz improvisation | Call-and-response with shared harmonic structure. Musicians coordinate through a shared formal constraint (chord changes) while improvising freely within it. | Multi-agent creative tasks: shared constraint schema with high autonomy within constraints. |
| Neuroscience | Neural oscillatory coupling | Phase-locked oscillations synchronise distant brain regions without a central clock. Synchronisation emerges from reciprocal coupling dynamics. | Temporal coordination of asynchronous agent processes through periodic synchronisation points rather than continuous oversight. |

---

## 2. Balancing Exploration and Exploitation

**Structural dynamic:** A system must allocate resources between searching for new options and extracting value from known options.

| Domain | System | Mechanism | Transplant Potential |
|---|---|---|---|
| Ecology | Foraging theory | Marginal value theorem — leave a patch when the rate of return drops below the average rate across all known patches. The decision to explore is triggered by declining local returns, not by curiosity. | Research project switching: when diminishing returns on current experiment drop below average return across projects, switch. Quantifiable threshold. |
| Metallurgy | Simulated annealing | Temperature-dependent randomness. High temperature = high exploration (accept worse solutions). Temperature gradually decreases, reducing exploration and locking in the best found solution. | Research programme design: early phases get high exploration freedom, later phases get progressive convergence constraints. |
| Immunology | Adaptive immune system | Clonal selection with hypermutation. When a partially matching antibody is found, the system *both* exploits it (clonal expansion) *and* explores variations of it (somatic hypermutation). Exploration and exploitation happen simultaneously on different copies. | Parallel research threads: run the current best approach AND systematically mutate it. Spontaneous thread multiplication (common in pattern-recognising thinkers) may already be doing this naturally; the task is to harvest the variants rather than abandon them. |
| Game theory | Multi-armed bandits / UCB | Upper Confidence Bound — choose the option with the highest upper confidence bound (balances estimated value with uncertainty). Options with high uncertainty get explored; options with known high value get exploited. | Experiment prioritisation: rank candidate experiments by (estimated information value + uncertainty bonus). Under-explored directions get a boost. |

---

## 3. Managing Uncertainty

**Structural dynamic:** A system must make decisions and take actions despite incomplete, ambiguous, or contradictory information.

| Domain | System | Mechanism | Transplant Potential |
|---|---|---|---|
| Military strategy | Boyd's OODA loop | Observe-Orient-Decide-Act with faster tempo than the adversary. The advantage comes from cycling faster, not from having more information per cycle. | Research iteration speed: fast cheap experiments that resolve uncertainty quickly, even if individually imprecise. Speed of learning beats precision of measurement. |
| Bayesian statistics | Posterior updating | Prior beliefs + new evidence → updated beliefs. The mechanism provides a principled way to change your mind proportionally to the strength of new evidence. | Epistemic tagging in this skill: claims start as [SPECULATIVE], get promoted to [PLAUSIBLE] with mechanism stories, and reach [GROUNDED] with empirical evidence. Each piece of evidence updates the tag. |
| Ecology | Bet-hedging | Organisms produce offspring with variable phenotypes as insurance against environmental uncertainty. Reduces expected fitness to reduce variance in fitness. | Research portfolio design: maintain threads across multiple projects as insurance against any single project failing. The "scatter" is the hedge. |
| Navigation | Dead reckoning + landmark correction | Navigate by internal model (dead reckoning), periodically correct against external reference points (landmarks). Combines speed of model-based navigation with accuracy of observation-based correction. | Theory-driven research with periodic empirical correction. Build from the model, then check against data. Don't wait for complete data before navigating. |

---

## 4. Detecting Weak Signals in Noise

**Structural dynamic:** Important information is embedded in a much larger volume of irrelevant or misleading information.

| Domain | System | Mechanism | Transplant Potential |
|---|---|---|---|
| Signal processing | Matched filtering | Correlate incoming signal against a template of the expected signal. Maximises signal-to-noise ratio by tuning the detector to the specific shape of what you're looking for. | Literature review: search with structural templates (from Structural X-Ray) rather than keyword matching. Find papers that share dynamics, not vocabulary. |
| Immunology | Pattern recognition receptors | Detect conserved molecular patterns (PAMPs) rather than specific pathogens. Responds to structural features shared across threat categories. | Cross-domain innovation detection: look for structural patterns (coordination failure, measurement conflation, premature convergence) rather than topic-specific keywords. |
| Journalism | Triangulation | Require three independent sources before treating information as confirmed. Each source reduces false-positive probability multiplicatively. | Research validation: a finding confirmed by three independent methods (different models, different metrics, different experimental designs) is qualitatively more trustworthy than one confirmed by three runs of the same method. |

---

## 5. Preventing System Capture / Drift

**Structural dynamic:** A system must maintain its intended function despite pressures that would co-opt or gradually redirect it.

| Domain | System | Mechanism | Transplant Potential |
|---|---|---|---|
| Governance | Constitutional constraints | Foundational rules that are deliberately harder to change than ordinary policy. Creates a hierarchy of mutability: easy to change tactics, hard to change strategy, nearly impossible to change core values. | Skill architecture: core constraints (what the skill does NOT do) are stated in the first and last 15% and are immutable. Workflow steps are flexible. |
| Biology | Homeostasis | Negative feedback loops that detect deviation from a set point and activate corrective mechanisms proportional to the deviation. | The Adaptive Controller in this skill: expansion counter detects deviation from productive exploration and activates compression proportional to the overshoot. |
| Quality management | Statistical process control | Monitor process outputs continuously. Distinguish common-cause variation (inherent, acceptable) from special-cause variation (assignable, requires intervention). Act only on special-cause variation. | Meta-Evaluation calibration: distinguish productive tangential thinking (common-cause variation in normal exploration) from genuinely unproductive spiralling (special-cause). Only intervene on the latter. |

---

## 6. Scaling Without Losing Quality

**Structural dynamic:** A system must grow in scope or complexity without proportional degradation in output quality.

| Domain | System | Mechanism | Transplant Potential |
|---|---|---|---|
| Software | Modular architecture | Decompose into independent modules with defined interfaces. Each module can be developed, tested, and replaced independently. Quality is maintained because failures are contained within module boundaries. | Research programme structure: each project is a module with defined interfaces (what it produces, what it consumes). A failure in one project doesn't contaminate others. |
| Military | Mission command (Auftragstaktik) | Communicate intent and constraints, not detailed procedures. Subordinate units have full autonomy in execution as long as they achieve the commander's intent. | Skill ecosystem design: skills get intent and constraints, not step-by-step scripts. High-uncertainty tasks get high autonomy. |

---

## 7. Structural Adaptation Under Pressure

**Structural dynamic:** A system must change its own structure in response to environmental conditions without losing coherence.

| Domain | System | Mechanism | Transplant Potential |
|---|---|---|---|
| Biology | Phenotypic plasticity | Same genotype produces different phenotypes depending on environmental conditions. The adaptation rules are encoded, but the specific adaptation is triggered by context. | Morphodynamic Intelligence: same agent team reconfigures topology based on task demands. The reconfiguration rules are specified, but the specific configuration is triggered by task properties. |
| Materials science | Shape-memory alloys | Material deforms under stress but returns to its original shape when the stress is removed. Structural memory enables temporary adaptation without permanent distortion. | Research programme resilience: pivoting to pursue a surprising result without losing the original research direction. The tangent context stack is the structural memory. |
| Urban planning | Adaptive reuse | Buildings designed for one purpose are repurposed for another when conditions change. The structural investment is preserved; the function changes. | Framework reuse: a framework validated in one domain (org psych for multi-agent systems) is repurposed for another (org psych for addiction recovery measurement). The structural investment is preserved. |
