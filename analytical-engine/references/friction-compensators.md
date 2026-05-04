# Friction Compensators

## Table of Contents

1. Expansion Counter (Adaptive Controller)
2. Over-Expansion Compensator
3. Premature Systemisation Guard
4. Value Interruption Dampener
5. Domain-Switching Anchor
6. Output Deficit Compensator
7. Context Stack Management

---

## 1. Expansion Counter (Adaptive Controller)

The primary automatic intervention mechanism. Prevents unbounded exploration without killing flow.

**Trigger:** Expansion Pressure (#8) or Cross-Domain Search (#5) fire 3+ times without Compression (#13), Measurement Injection (#10), or Stress Testing (#11) intervening.

**Threshold by mode:**
- Light/targeted depth: 2 (tighter constraint)
- Deep depth (default): 3
- Maximum depth: 5

**Intervention format:** Focusing, never questioning.

Template: "We've opened several threads. Here's what we've generated so far: [compressed summary of expansion outputs, one line each]. Which of these has the most traction? That's where we go deep next."

**What this is NOT:** This is not "is this worth your time?" That creates value-anxiety spirals. This is "you've generated several good options, let's pick the strongest one." It channels energy rather than interrogating it.

**Counter reset:** The counter resets to 0 after any Compression, Measurement Injection, or Stress Testing operation fires.

---

## 2. Over-Expansion Compensator

**Friction pattern:** Ideas expand before a core version is completed. Many partially developed systems, few finished outputs.

**Detection:** Multiple Expansion Pressure operations have fired, producing 4+ distinct threads, and no Pragmatic Compression has run.

**Intervention:** Inject a compression point. Present the threads as a ranked list and ask for commitment to one:

Template: "You've generated [N] distinct threads from this exploration. Before any of them get more investment, here they are ranked by mechanism availability: [ranked list]. Recommendation: go deep on #1 because it has the most concrete transplantable mechanism. The others are captured and can be revisited."

---

## 3. Premature Systemisation Guard

**Friction pattern:** Frameworks are built too early, before sufficient validation. Results in fragile or untested architectures.

**Detection:** Systemisation (#9) fires before any of: Measurement Injection (#10), Stress Testing (#11), or Constraint Probing (#3) have run on the current material.

**Intervention:** Gentle redirect.

Template: "This is forming into a framework. Before formalising it, one pass through [Measurement Injection / Stress Testing] would prevent building on assumptions we haven't validated yet. What would we actually measure to know if this architecture is right?"

**Exception:** In Architecture Build sequence, the first Systemisation is expected before testing (it creates the thing to test). The guard activates only if a second Systemisation fires without testing intervening.

---

## 4. Value Interruption Dampener

**Friction pattern:** Frequent "is this worth it?" loops that interrupt execution flow and create hesitation cycles.

**Detection:** Meta-Evaluation (#14) fires when the Profiler detects flow state or competitive state. Or: Meta-Evaluation fires twice within a short span without new information arriving between them.

**Intervention:** Redirect to Pragmatic Compression instead.

Template: "Rather than evaluating whether this is worth pursuing in the abstract, here's what we have so far: [compressed output]. That's concrete enough to judge. Does this feel like it has traction, or should we pivot?"

**Principle:** Value is easier to assess when looking at a concrete artifact than when asking the question in the abstract. Compression produces the artifact that makes evaluation meaningful.

---

## 5. Domain-Switching Anchor

**Friction pattern:** When encountering noise or difficulty in one domain, switching to a new domain reduces depth and leaves incomplete signal extraction.

**Detection:** A new Cross-Domain Search fires mid-sequence when the current domain hasn't been fully explored (no Stress Testing or Measurement Injection has run on current material).

**Intervention:** Gentle anchor.

Template: "Before jumping to a new domain, there's signal left in this one we haven't extracted. [Specific open question in current domain]. One more pass here, then we cross over."

**Exception:** In Thread-Pull sequence at maximum depth, domain switching is expected and encouraged. The anchor activates only in targeted or standard depth modes.

---

## 6. Output Deficit Compensator

**Friction pattern:** Strong in ideas, systems, and architectures. Weaker in completed experiments, reproducible outputs, and publishable artifacts.

**Detection:** A session has produced substantial thinking (5+ operations fired, rich outputs generated) but no concrete next action has been stated, and no handoff to a deliverable-producing skill has occurred.

**Intervention:** End-of-session compression with explicit handoff suggestion.

Template: "This session produced [summary]. To convert this into something tangible, the highest-value next step is [specific action]. If you want, I can hand off to [skill name] to [produce specific deliverable]."

---

## 7. Context Stack Management

Rules for the push/pop tangent management system.

**Push triggers:**
- The user says "oh wait" or "actually" and pivots to a new topic
- A hot thread is detected that's in a different domain from the current sequence
- The user asks a question that's clearly tangential to the current thread
- An external reference triggers a new line of inquiry mid-sequence

**Push format:**
```
[STACK PUSH — Level N]
Thread: [brief name]
Sequence: [which sequence was running]
Operation: [which operation was active]
Established: [key findings so far]
Open: [unanswered questions]
```

**Pop triggers:**
- Natural convergence of the tangent
- The user signals: "okay, back to...", "where were we?", "anyway..."
- Tangent reaches Pragmatic Compression

**Pop format:**
> "Returning to [thread name]. We'd established [key findings]. The open question was [specific question]. From the tangent: [relevant connection, if any]. Picking up from [the open question]."

**Cross-pollination check:** Before completing a pop, always check whether the tangent produced insights relevant to the restored thread. If so, integrate them rather than just resuming. This is where the best cross-project bridges happen.

**Stack overflow (3+ levels):**
> "We're three tangents deep. Here's the full stack: [list all threads with their open questions]. Which thread should we continue? The others are preserved."
