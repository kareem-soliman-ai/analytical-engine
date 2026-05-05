# analytical-engine

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-blueviolet)](https://claude.com/claude-code)
[![GitHub stars](https://img.shields.io/github/stars/kareem-soliman-ai/analytical-engine?style=social)](https://github.com/kareem-soliman-ai/analytical-engine/stargazers)

A **Claude Code skill** for rigorous, adversarial problem-solving. Given any hard problem — a bug, an optimisation, a decision, a stress test, a validation — it runs a gated six-phase pipeline: classifying the task, selecting from 84 strategies, deploying them through verification gates, applying mandatory adversarial stress, and compressing to an epistemically tagged, actionable output.

It is the convergent counterpart to a divergent-exploration skill. Where exploration opens possibility space, this engine narrows it under adversarial pressure.

## What it does

Given a hard problem — a debug, an optimisation, a stress test, a validation, a decision, an execution plan, or a post-failure debrief — analytical-engine runs a six-phase pipeline:

1. **Phase 0 — Terrain Read.** Silently classifies the task across problem type, rigour demand, and evidence state.
2. **Phase 0.5 — Strategy Selection.** Picks 5–7 strategies from a library of 84, spanning at least four taxonomy levels.
3. **Phase 1 — Problem Isolation.** Cleanly states what the problem is, its scope, dependencies, and the success criterion.
4. **Phase 2 — Strategy Deployment.** Runs each selected strategy in sequence, accumulating structure rather than triggering further proliferation.
5. **Phase 3 — Adversarial Stress (mandatory).** Attacks the work with at least two of six attack classes; produces an explicit vulnerability map.
6. **Phase 4 — Termination Check.** Verifies the problem-type-specific stopping criterion is met.
7. **Phase 5 — Compression and Routing.** Distils the work into a dense, epistemically tagged output with a concrete next action.

Every substantive claim is tagged `[GROUNDED]`, `[PLAUSIBLE]`, or `[SPECULATIVE]`.

## When to invoke it

Trigger phrases the description matches against:

- *"Stress test this", "validate this", "is this actually true", "what breaks this"*
- *"Optimise this", "which one should I pick", "how do I ship this"*
- *"Debug this", "why did this fail", "what's the root cause"*
- *"Help me decide", "make this rigorous", "am I fooling myself"*

Or any time you have a result that needs rigour, a claim that needs validation, a plan that needs stress-testing, or a decision that needs commitment.

## Install

This skill follows the Claude Code skill format. Two install paths:

### Option A — drop the source folder into your skills directory

Copy the `analytical-engine/` directory into your Claude Code skills location:

- macOS / Linux: `~/.claude/skills/analytical-engine/`
- Windows: `C:\Users\<you>\.claude\skills\analytical-engine\`

The skill becomes available the next time Claude Code starts a session.

### Option B — install the packaged `.skill` bundle

The repo ships a packaged `analytical-engine.skill` bundle (a zip archive of the same source) for runtimes that consume packaged skills directly.

> **Note:** if you edit the source files in `analytical-engine/`, regenerate the `.skill` bundle with:
>
> ```bash
> cd analytical-engine-repo
> zip -r analytical-engine.skill analytical-engine/
> ```

## Repo layout

```
analytical-engine-repo/
├── README.md                          ← you are here
├── CUSTOMISATION.md                   ← how to personalise the skill
├── analytical-engine.skill            ← packaged distribution (zip)
└── analytical-engine/
    ├── SKILL.md                       ← skill manifest + main pipeline
    └── references/
        ├── problem-types.md           ← the 7 problem types
        ├── strategy-library.md        ← 84 strategies, E-01 through E-84
        ├── strategy-selection-map.md  ← which strategies fit which problem types
        ├── adversarial-toolkit.md     ← 6 attack classes for Phase 3
        ├── termination-criteria.md    ← per-type stopping conditions
        ├── operation-catalogue.md     ← 14 tactical primitives
        ├── friction-compensators.md   ← anti-spiral rules
        ├── mechanism-catalogue.md     ← cross-domain mechanisms for transplant
        └── active-projects.template.md ← optional personalisation surface
```

## Optional personalisation

If you copy `references/active-projects.template.md` to `references/active-projects.md` and fill it in with your own portfolio, the skill will silently scan every output for resonance with your active projects and surface cross-project connections inline. See [CUSTOMISATION.md](CUSTOMISATION.md) for details.

This is purely additive — without `active-projects.md`, the skill works exactly the same minus the cross-project scan.

## Companion skills

This skill names handoff targets by *role* (e.g. "divergent-exploration skill", "experiment-design skill"). If you have a skill that plays the role, the engine will route there at the end of a pipeline. If not, the compressed output is itself the deliverable — act on it directly.

## Conventions

- The skill writes in Australian English and avoids em dashes by default. If you prefer different conventions, edit the **Voice and Authenticity** section near the bottom of `SKILL.md`.
- All claims are epistemically tagged. If you remove the tagging instruction, you lose the audit trail.
- Adversarial stress is non-negotiable; that's the property that distinguishes exploitation from exploration.

## Contributing / forking

Strategy additions, attack-class additions, and new termination criteria are all welcome. Keep new strategies numbered in the `E-` prefix space and ensure they specify the four schema fields (Signature, Produces, Best on, Trace signature).

If you hit unexpected behaviour, [open an issue](https://github.com/kareem-soliman-ai/analytical-engine/issues) — include the problem type and which phase broke down.

## License

MIT — see [LICENSE](LICENSE).
