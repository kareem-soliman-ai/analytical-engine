# Customising analytical-engine

The skill works out of the box. This document covers the ways you can adapt it to your own work.

## 1. Personal project portfolio (recommended)

The engine becomes considerably sharper when it knows what you're working on, because it can scan every output for resonance with your active projects and surface connections you might otherwise miss.

**Setup:**

1. Open `analytical-engine/references/active-projects.template.md`.
2. Copy it to `analytical-engine/references/active-projects.md` (same directory, same name minus `.template`).
3. Replace the example entries with your own active work.
4. Update it as projects start, change status, or wind down.

**The most important field is `Structural dynamics`.** Write it in structural language — what *kind* of problem the project is solving, stripped of its domain jargon. That's what the engine matches against when running Cross-Domain Search and Mechanism Import.

If you don't want this feature, leave `active-projects.md` absent. Core functionality is unaffected.

## 2. Companion skills

The engine routes outputs by role rather than by skill name. The roles it knows about:

- `divergent-exploration skill` — for creative threads surfaced during stress testing
- `experiment-design skill` — for testable hypotheses
- `novelty-assessment skill` — for "this might be novel" signals
- `academic-writing skill` — for academic publication drafts
- `public-writing skill` — for blog posts, threads, short-form publication
- `documentation skill` — for session-end recording
- `research-strategy skill` — for "what should I work on next"
- `portfolio-strategy skill` — for strategic / coalition decisions
- `venture / business-model skill` — for commercialisation questions
- `prompt-optimisation skill` — for prompt or agent-instruction tuning
- `LLM-as-judge skill` — for evaluating competing claims or outputs

If you have a skill that plays one of these roles, the engine will hand off to it. If not, the compressed output is itself the deliverable.

To add or rename roles, edit the routing table in `analytical-engine/SKILL.md` under **Phase 5: Compression and Routing**.

## 3. Strategy library

`analytical-engine/references/strategy-library.md` contains 84 strategies numbered E-01 through E-84, organised across 13 taxonomy levels. Each entry follows the same schema:

```
### E-NN: Strategy Name
**Signature:** the one-sentence operational move
**Produces:** what this strategy outputs when deployed
**Best on:** the problem types where this strategy adds most value
**Trace signature:** what the reasoning output looks like
```

**To add a strategy:**

1. Pick the next available `E-NN` number.
2. Place it in the appropriate taxonomy level.
3. Fill in all four schema fields. The Best-on field determines which problem-type menus in `strategy-selection-map.md` should reference it.
4. Optionally update `strategy-selection-map.md` to include your strategy in the relevant problem-type menus.

**To remove or rename a strategy:** be aware that other reference files cite strategies by `E-NN` number; grep for the old number before changing it.

## 4. Problem types

`analytical-engine/references/problem-types.md` defines the seven problem types the engine classifies tasks against. If your work routinely involves a problem type that doesn't fit cleanly into the seven, you can add an eighth — just make sure to add corresponding entries in:

- `problem-types.md` (the type itself)
- `termination-criteria.md` (when is the work done?)
- `strategy-selection-map.md` (which strategies fit?)
- `adversarial-toolkit.md` (which attack classes are mandatory?)

## 5. Adversarial toolkit

`analytical-engine/references/adversarial-toolkit.md` lists six attack classes used in Phase 3. The mandatory selection per problem type is encoded in the selection matrix at the bottom of that file. To strengthen rigour for a particular problem type, add attack classes to its row in the matrix.

## 6. Voice and conventions

The skill defaults to Australian English with no em dashes. To change this, edit the **Voice and Authenticity** section near the bottom of `SKILL.md`. Other adjustable conventions in the same section:

- Naming the pipeline phase as it runs (verbose vs. silent execution)
- Whether to surface the strategy selection or just deploy
- Hedging policy

## 7. Friction compensators

`analytical-engine/references/friction-compensators.md` defines the anti-spiral rules. Two are likely to need tuning for your workflow:

- **Expansion Counter thresholds.** Default is 3 expansion operations before the controller intervenes; raise this if you want more rope, lower it if the engine routinely runs too long.
- **Push triggers in the Context Stack.** The default trigger phrases (`"oh wait"`, `"actually"`, `"where were we"`) reflect common conversational pivots; add your own if you have characteristic phrases the engine should recognise.

## 8. Repackaging the `.skill` bundle

After editing source files, regenerate the packaged `.skill` distribution:

```bash
cd analytical-engine-repo
rm analytical-engine.skill
zip -r analytical-engine.skill analytical-engine/
```

(On Windows PowerShell: `Compress-Archive -Path analytical-engine -DestinationPath analytical-engine.skill -Force`.)

If you only use the source-folder install path (Option A in the README), you can ignore the `.skill` bundle entirely.
