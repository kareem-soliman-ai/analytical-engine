# Active Projects (Template)

This file is the **optional personalisation surface** for analytical-engine. When a copy named `active-projects.md` exists alongside this template, the skill silently scans every substantive output for resonance with the projects listed and surfaces cross-project connections inline.

## How to use

1. Copy this file to `active-projects.md` in the same `references/` directory.
2. Replace the example entries below with your own active work.
3. Update it as projects start, change status, or close out.

If you don't want this feature, leave `active-projects.md` absent. The skill's core functionality is unaffected.

## Schema

Each entry follows the same structure so the skill can pattern-match efficiently:

```
### Project Name
**Status:** Active / Paused / Wind-down — short phase note (e.g. "manuscript prep", "v0.3 in progress")
**Structural dynamics:** One-sentence description in *structural* language — what kind of problem this project is solving, stripped of domain jargon. This is the field the engine matches against during Cross-Domain Search.
**Key constructs:** Named concepts, methods, or artefacts internal to the project. Used for direct keyword matching.
**Cross-project links:** Other projects in this file that share substrate, methods, or downstream consumers.
```

The **Structural dynamics** field is the most important one for cross-project resonance. Write it so a reader who knows nothing about your domain can still recognise the structural shape of the problem.

---

## Example Entries (replace these)

### Research Programmes

#### Example: Time-Series Anomaly Detection
**Status:** Active — Phase 2, evaluating three candidate methods on industrial sensor data
**Structural dynamics:** Distinguishing meaningful signal from common-cause variation in continuous monitoring data, where false positives are expensive and false negatives are catastrophic.
**Key constructs:** Statistical process control, change-point detection, regime classification, calibration drift
**Cross-project links:** Example: Forecasting Pipeline (shares preprocessing), Example: Alerting Service (downstream consumer)

#### Example: Multi-Agent Coordination Study
**Status:** Active — running benchmarks across 5 model families
**Structural dynamics:** Distributed decision-making under partial observability, where individual agent rationality must aggregate to system-level coherence without central control.
**Key constructs:** Communication protocol, role assignment, escalation, deadlock recovery
**Cross-project links:** Example: Time-Series Anomaly Detection (shared regime classifier)

### Product / Applied

#### Example: Internal Knowledge Search
**Status:** Active — v1 in production, v2 retrieval rewrite in progress
**Structural dynamics:** Surfacing the right document from a large corpus given a query that may not share vocabulary with the target.
**Key constructs:** Hybrid retrieval, reranking, evaluation harness, query rewriting
**Cross-project links:** —

### Tools

#### Example: Data Validation Library
**Status:** Stable — minor maintenance only
**Stack:** Python, pydantic
**Cross-project links:** Used by Example: Time-Series Anomaly Detection and Example: Internal Knowledge Search

---

## Meta-Frameworks (Optional)

If you have recurring conceptual patterns or unifying insights that cut across multiple projects, list them here. The skill will treat them as candidate connections during Meta-Pattern Crystallisation.

### Example: "Variation has structure"
A recurring lesson across the example projects above: what looks like noise in one frame is signal in another. Acting on this requires explicit treatment of the variation rather than averaging it away.

### Example: "Decision quality > model accuracy"
Across the applied work, gains from better decision frameworks have outpaced gains from better point predictions. Reflects when picking metrics for new projects.

---

## Field guidance

- Keep entries to ~5 lines each. Long entries dilute the pattern-match signal.
- Update structural dynamics fields when the project's problem-shape changes (not when its tactics change).
- Cross-project links are bidirectional in spirit but only need to be listed in one direction; the skill traverses both ways.
- Archive completed projects to a separate file rather than deleting them, if their structural dynamics still inform current thinking.
