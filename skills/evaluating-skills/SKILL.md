---
name: evaluating-skills
description: "Evaluates whether an agent skill is effective by analyzing threads where it was used. Use when asked to review a skill, assess skill quality, or improve an existing skill's design."
argument-hint: "Skill name to evaluate"
---

# Evaluating Skills

> **Status: Early sketch.** This skill captures initial thinking about how to assess whether agent skills actually work well. Expect the process to evolve significantly with use.

## Overview

Assess whether a skill produces the outcomes it promises by examining how it performs across real usage. The goal is to improve the skill itself — its structure, prompts, phases, and guidance — not the work it was applied to.

## The Process

### Phase 1: Understand the Skill

- Read the skill's SKILL.md
- Note its stated purpose, phases, and expected outputs
- Identify what "success" looks like for this skill (what should a good invocation produce?)

### Phase 2: Find Usage Evidence

- Use `find_thread` to locate threads where the skill was used
- If no threads found, note this — an unused skill is its own finding
- Select 2-3 representative threads (ideally varied: one that went well, one that struggled)

### Phase 3: Analyze Each Usage

For each thread, use `read_thread` and examine:

**Adherence:**
- Did the agent follow the skill's phases in order?
- Were any phases skipped or rushed? Why?
- Did the agent announce skill usage as instructed?

**Effectiveness:**
- Did each phase produce useful output, or was it pro forma?
- Were the skill's prompts/questions specific enough to elicit good answers?
- Did the skill's structure help or get in the way?

**Outcomes:**
- Did the skill produce its promised deliverable (report, plan, code, etc.)?
- Was the deliverable actionable? Did the user act on it?
- Did the user seem satisfied, or did they have to redirect/correct?

**Context cost:**
- How much of the thread's context did the skill consume?
- Was the skill too long for the task? Too short?
- Did the agent lose context partway through the skill's phases?

### Phase 4: Identify Structural Issues

Look for patterns across usages:

- **Dead phases** — phases that consistently produce nothing useful → candidates for removal or merging
- **Vague prompts** — questions that consistently produce generic answers → need sharpening
- **Missing guidance** — moments where the agent improvised because the skill didn't cover a situation → gaps to fill
- **Scope mismatch** — skill is too heavyweight for small tasks or too shallow for complex ones → consider scaling guidance
- **Ordering issues** — phases that work better in a different sequence than prescribed

### Phase 5: Produce Evaluation Report

```
## Skill Evaluation: [skill name]

### What the Skill Promises
[1-2 sentences on stated purpose]

### Usage Reviewed
- Thread [ID]: [brief description, outcome]
- Thread [ID]: [brief description, outcome]

### What Works
- [specific structural elements that are effective]

### What Doesn't
- [specific issues with impact]

### Suggested Changes
- [ ] [concrete edit to SKILL.md — with what to change and why]
- [ ] [...]

### Open Questions
- [things we're unsure about that need more usage data]
```

### Phase 6: Offer to Implement

Ask: "Would you like me to apply any of these changes to the skill?"

If yes, edit the skill's SKILL.md directly.

## Limitations (Honest Assessment)

This skill is itself unproven. Known gaps in this early sketch:

- **Sample size** — 2-3 threads may not be enough to draw conclusions. We don't yet know what "enough" looks like.
- **Attribution** — Hard to separate "the skill was bad" from "the agent had a bad day" or "the task was unusually hard."
- **Outcome tracking** — We can see if the skill produced recommendations, but tracking whether those recommendations *actually helped later* requires longitudinal analysis we haven't designed yet.
- **Turtles** — This skill can evaluate itself, but at some point human judgment is the ground truth. That's fine.

## Principles

- **Evidence over opinion** — Base findings on what actually happened in threads, not what seems theoretically right
- **Structural, not personal** — The skill's design is the subject, not the agent's competence
- **Iterate, don't redesign** — Suggest small edits, not rewrites. Skills improve incrementally.
- **Admit uncertainty** — Mark findings as confident or speculative. "Not enough data" is a valid conclusion.
