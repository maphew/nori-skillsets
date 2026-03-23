---
name: running-retrospectives
description: "Analyzes a completed agent thread to identify process improvements. Use when asked to run a retrospective on a thread, review how a thread went, or improve agent workflows based on past work."
argument-hint: "Thread ID or URL to retrospect on"
---

# Running Retrospectives on Agent Threads

## Overview

Analyze a completed agent work thread to understand how the work was done and identify process improvements. Combines hansei (honest self-reflection) with kaizen (continuous improvement). **The goal is not to evaluate outcomes — it's to examine the agent's process and make future work better/faster/more harmonious.**

**Announce at start:** "Running a retrospective on thread [ID] to find process improvements."

## The Process

### Phase 1: Ingest the Thread

- Use `read_thread` to load the referenced thread
- Goal for extraction: "Extract the full sequence of actions taken, tools used, decisions made, errors encountered, backtracking, user corrections, and the overall arc of the work from start to finish"
- If the thread references other threads, note but don't chase them unless asked

### Phase 2: Reconstruct the Timeline

Map out what actually happened, in order:

- What was the user's request?
- What did the agent do first? Was that the right opening move?
- Where did the agent spend the most effort (tool calls, iterations, exploration)?
- Where did the agent backtrack, retry, or change approach?
- Where did the user have to intervene, correct, or redirect?
- How did the work conclude? Was there a clean landing or did it trail off?

Present this as a concise narrative timeline, not a tool-call log.

### Phase 3: Analyze Process Patterns (Hansei)

Examine each area honestly:

**Planning & Approach:**
- Did the agent understand the task before acting, or dive in prematurely?
- Was there an appropriate plan, or was it make-it-up-as-you-go?
- Were assumptions validated or just assumed correct?

**Tool Usage:**
- Were the right tools chosen? Were any misused or underused?
- Were there redundant tool calls (reading the same file twice, searching for things already found)?
- Could parallel tool calls have been used where sequential ones were?
- Was context managed well, or did the agent lose track of earlier findings?

**Iteration & Recovery:**
- When something didn't work, how did the agent respond?
- Were errors diagnosed or just retried blindly?
- How many attempts did it take to get things right? Why?

**Communication:**
- Did the agent explain what it was doing and why?
- Were user questions answered directly or talked around?
- Was the agent's output appropriately concise or unnecessarily verbose?

**Scope & Focus:**
- Did the agent stay on task or drift into unrequested work?
- Were there over-engineering tendencies (adding features, refactoring, "improving" things not asked for)?
- Was the agent appropriately autonomous vs. appropriately consultative?

### Phase 4: Identify Improvements

For each notable finding, assess:

- **Observation:** What happened in the thread
- **Impact:** Time wasted, user friction, or quality loss
- **Root cause:** Why the agent behaved this way
- **Improvement:** What should change for future threads

Categorize improvements by type:
- **Instructions** — Things to add/change in project instruction files (AGENTS.md, CLAUDE.md, etc.)
- **Skills** — Workflows that should be codified as reusable skills
- **Conventions** — Patterns the agent should adopt (tool selection heuristics, communication style)
- **Tooling** — Missing tools, scripts, or automation that would help

### Phase 5: Produce the Retrospective Report

Output a structured summary:

```
## Retrospective: [brief description of what the thread did]
Thread: [ID]

### Timeline Summary
[2-4 sentence narrative of how the work unfolded]

### What Went Well
- [specific things the agent did effectively]

### What Could Improve
- [specific findings with impact and suggested change]

### Recommended Actions
- [ ] [concrete, actionable improvement — with where to implement it]
- [ ] [...]
```

### Phase 6: Offer to Implement

Ask: "Would you like me to implement any of these improvements now?"

If yes, make the changes directly:
- Edit instruction files
- Create new skills in `{{skills_dir}}/`
- Update conventions or documentation
- File issues for larger changes using the project's tracker

## When to Revisit Earlier Phases

- Phase 4 reveals gaps in understanding → return to Phase 2 to re-examine the timeline
- A pattern in Phase 3 raises questions about what actually happened → return to Phase 1 and re-read the thread with a more specific extraction goal
- Don't force forward linearly when going backward would give better results

## Principles

- **Honest, not harsh** — Note what went well alongside what didn't
- **Specific, not vague** — "Agent read the same file 3 times" not "could be more efficient"
- **Actionable, not philosophical** — Every finding should lead to a concrete change
- **Process, not outcomes** — A thread that produced correct output can still have a terrible process
- **Compound gains** — Small improvements to agent instructions/skills accumulate over many threads
