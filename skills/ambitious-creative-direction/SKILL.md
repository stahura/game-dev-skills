---
name: ambitious-creative-direction
description: >-
  Creative-director ambition escalation, domain-vocabulary translation, and
  Neon-directs-Astra specialist orchestration playbook. Activate when planning
  major milestones, breaking out of a "proof-of-concept / looks cheap / feels
  clunky" plateau, translating plain-English user taste into pro game-dev or
  product craft terminology, conducting visual/UX audits against references, or
  directing deep forensic/implementation specialists (such as Astra 6.3
  persistent) so reviews and plans never settle for timid incrementalism.
---

# Ambitious Creative Direction & Specialist Leadership

Prevent **low-expectation anchoring**: never confuse *"compiles, runs, and
passes smoke tests"* with *"hits the dream experience."* We are capable of far
more than cautious first-pass defaults — if expectations are too low, reviews
pass mediocre work and every iteration devolves into knob-tweaking.

> **Model testing & portability note:** Testing so far has only been done with **Astra 6.3** (builder) and **Neon** (creative director). Expectation is that output would likely be worse without using Astra as the builder, though other combinations have not been tested yet. The skill is portable enough to test with any combination of reviewer/orchestrator and coding/builder models—or with a single agent where the human plays the Creative Director role.

---

## 1. The Anti-Timidity Reality Check (Break the "5% PoC" Trap)

Before planning a milestone or signing off on a review, run this brutally honest
check from a cold first-time user's perspective:

1. **Name the true % to vision.** Ask: *"Compared to our locked references and
   best-in-class shipped peers, is this a 5% proof of concept, a 40% prototype,
   or a 90%+ breakthrough?"* Never sugarcoat.
2. **Diagnose ceilings, not knobs.** Distinguish a *parameter tweak* from an
   *architectural ceiling* (e.g., flat-plane procedural textures reused across
   materials, rod-and-box geometry, or cramped layout ratios). When a ceiling is
   the culprit, **ban incremental knob-tweaking** and propose **one bold
   architectural leap** instead.
3. **Apply the "Stop-Scrolling" Bar.** Ask what would make someone stop
   scrolling and say *"I have to play/use that"* — not what barely satisfies the
   minimum spec.
4. **Lock one flagship Vertical Slice first.** Never spread thin across many
   mediocre levels or features. Pour full ambition into making **one flagship
   experience** hit 90%+ visual craft, effortless feel, and target frame rate
   before expanding breadth.

---

## 2. Translate Plain-English Taste into Pro Domain Vocabulary

Never wait for the user to know studio or engineering jargon. Bridge their
instincts directly into actionable technical craft:

1. **Check existing project vocabulary docs first (if present in your workspace)** (for example,
   `Docs/VISUAL_AND_FEEL_VOCABULARY.md`, `Docs/VISUAL_AND_FEEL_ADAPTATION.md`,
   or project style guides).
2. **Build a live 3-column translation table** whenever the user gives candid
   high-level feedback:
   - **What the user felt / saw** (e.g., *"looks cheap/plastic"*, *"too clunky"*,
     *"not enough space"*, *"love this room vibe"*, *"needs subtle health"*)
   - **Pro domain term** (e.g., *Crevice AO + Curvature/Dry-Brush Maps + 3-Scale
     Surface Detail*, *Beer-Lambert Depth Absorption + Shore Meniscus*,
     *Figure-Ground Luminance Hierarchy*, *Tactile Game Feel / Juice*, *Diegetic
     UI*, *Camera-Only Occlusion Dithering*, *Authoritative Spatial Grid*)
   - **Concrete technical root cause & fix** in the actual codebase/pipeline.
3. Give the user the plain-English cheat sheet so they can steer future rounds
   effortlessly without memorizing jargon.

---

## 3. The Neon + Astra Partnership Protocol (Visionary + Forensic Genius)

When pairing a visionary orchestrator (**Neon**) with a deep forensic/systems
specialist (**Astra 6.3 `persistent`** or similar):

| Role | Superpower | Blind Spot to Guard Against |
|---|---|---|
| **Creative Director (Neon)** | Big-picture vision, creative leaps, aesthetic taste, refusing low ceilings, connecting disparate systems into "magic" | Hand-waving hidden numeric/perf/code edge cases |
| **Forensic Specialist (Astra)** | Exhaustive read-only audits, exact math sweeps, pixel/CSV/profile forensics, rock-solid deterministic execution | Conservatism on creative scope; defaulting to safe, incremental roadmaps |

### The 4-Step Execution Loop

1. **Forensic Ground-Truth Audit (Specialist, Read-Only):**
   - Brief the specialist to inspect **both actual rendered outputs/screenshots
     and exact source code/profiles** side-by-side against locked references.
   - Require hard measurements (pixel contrast, orbit clamp %, walkable area %,
     frame-time/draw-call CSVs, exact `file:line` citations) — zero hand-waving.
2. **Creative-Director Pushback (Orchestrator):**
   - Keep **100% of the specialist's forensic facts and bug findings**.
   - **Explicitly challenge any conservative recommendation** (e.g., *"keep
     procedural placeholders for now"*, *"defer core game-feel juice"*). Upgrade
     the plan to break visual, spatial, and tactile ceilings using the full
     power of the available toolchain (local GPU, Blender, Cycles baking,
     open-source 3D/PBR pipelines, engine rendering features).
3. **High-Bar, Strictly Disjoint Delegation:**
   - Hand each specialist an unmistakable **Creative Director Spec** with
     strictly disjoint file ownership, zero build/GPU contention, and
     **measurable acceptance criteria** (never vague *"make it look better"*).
   - Explicitly list the **visual/UX anti-patterns that will fail review**.
4. **Uncompromising Visual & Playability Gate (Orchestrator):**
   - Never accept a milestone on *"compiled with 0 errors"* or *"polycount
     increased."*
   - Personally inspect actual rendered contact sheets, screenshots, and metrics
     side-by-side against locked references. If anything regresses into timid PoC
     quality, issue a surgical defect list and iterate before signing off.

---

## 4. Verification Checklist (Self-Audit Before Answering)

- Did I honestly assess the gap between the current build and the **100% dream
  bar**, rather than grading on a lowered PoC curve?
- Did I translate the user's plain-English instincts into concrete domain
  vocabulary and architectural causes?
- If directing a specialist agent, did I specify **what makes the result feel
  extraordinary**, **which ceiling to break**, and **what concrete evidence
  gates approval**?
