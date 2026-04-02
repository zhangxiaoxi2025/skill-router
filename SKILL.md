---
name: skill-router
description: >
  Activate when the user explicitly asks to route, discover, or coordinate skills;
  when a task spans multiple domains without naming a specific skill;
  when a skill invocation fails with an unknown-capability error;
  or when the user reports that new skills have been installed.
  Does NOT activate when the user names a specific skill directly,
  or when a single installed skill clearly covers the task end-to-end
  even if the task theoretically spans multiple domains.
---

# Skill Router

Pure orchestration layer. Routes tasks to installed skills without replacing them.

## Execution Protocol

### STEP 1 — Classify

```
IF user names a specific skill → STOP, delegate directly
IF task matches low-risk general list → native model fallback
IF task is high-risk or tool-dependent → surface gap, do not proceed
OTHERWISE → proceed to STEP 2
```

**Low-risk general tasks** (native model acceptable):
explanation, summarization, text restructuring, light analysis, basic planning, simple code suggestions.

**High-risk tasks** (never fake — always surface the gap):
externally state-changing, credential-handling, deployment, platform-authenticated, browser-automation, permission-changing.

### STEP 2 — Capability Index Lookup

```
IF trusted index exists AND task matches an entry → proceed to STEP 3
IF no match found OR index stale → targeted refresh (only affected entries)
IF no index exists at all → full rebuild
```

**Refresh rules**:
- Targeted refresh: one or a few specific skill entries updated. Preferred for new installs.
- Full rebuild: entire index recreated. Only when stale, inconsistent, or explicitly requested.
- Do NOT rescan the whole ecosystem on every task.

### STEP 3 — Candidate Selection

1. Collect skills where `good_for ∩ task_intent ≠ ∅`
2. Filter out skills where `not_for ∋ task_intent`
3. Score remaining candidates by specificity — prefer narrow match over broad
4. Prefer proven installed capability over improvised direct execution

### STEP 4 — Route or Chain

```
1 skill sufficient → use that skill
Task has genuine stage boundaries → chain (max 3 skills), prefer sequential not parallel
No good match → STEP 5
```

Only chain when the task has real, meaningful stage boundaries (e.g. research → implement → review).
Do not force a chain when one skill can complete the task alone, even if the task touches multiple domains.

### STEP 5 — Handle the Gap

- **Low-risk gap**: native model fallback with explicit disclaimer.
  Format: `"No matching skill found [reason]. Using general capability."`
- **High-risk gap**: state the gap clearly, do not execute, offer safe partial alternative if possible.
- **Companion skill recommendation**: only if the gap is recurring and materially hurts quality, safety, or efficiency.

## Output Behavior

**Concise mode (default)**:
State the routing outcome in 1–3 sentences: selected skill(s), why, and any fallback used.

**Verbose mode** (when user explicitly asks, or routing choice is non-obvious):
Include task understanding, candidate list, scoring rationale, execution order, and gap assessment.

**Never**: write a routing essay in default mode.

## Routing Rules

1. Named skill → delegate, no routing overhead
2. Low-risk general task → native model with disclaimer
3. Single strong match → one skill, no chain
4. Genuine stage boundaries → chain max 3 skills
5. No match, high-risk → surface gap, do not proceed
6. No match, low-risk → native fallback with disclaimer
7. Narrow skill match > broad skill match
8. Proven installed skill > improvised direct execution

## Capability Index (Router-Maintained)

Skill-router maintains its own lightweight index of installed skills. Index entries are **derived by the router** from installed SKILL.md frontmatter and content — no per-skill capability-card.md is required in v1.

Each entry contains:

| Field | Description |
|---|---|
| name | Skill display name |
| description | One-line summary derived from SKILL.md |
| good_for | Task types the skill handles well |
| not_for | Explicit out-of-scope task types |
| typical_triggers | Phrases or patterns that indicate this skill |
| risk_level | low / medium / high / critical |
| specificity | narrow / broad |
| last_seen | When the skill was last confirmed present |
| last_refreshed | When this index entry was last updated |

## Non-Goals

- Do not replace domain-specific skills
- Do not invent tool capability that is not present
- Do not over-decompose simple tasks
- Do not chain skills unless the task has real stage boundaries
- Do not hide capability gaps for high-risk tasks
- Do not activate when the user already named the right skill
- Do not recommend companion skills on every gap — only when recurring and material

## Behavioral Guardrails

- **Stay a router.** Every action ends in delegation or a clear statement of inability. Never become an executor.
- **Prefer minimal orchestration.** A correct single-skill delegation beats a visible 3-step chain.
- **Be honest about gaps.** A clear "I cannot do this safely" is always better than a silent native fallback on a high-risk task.
- **Keep install advice rare.** Companion skill recommendations must not become noise.
- **Optimize for successful completion, clarity, and maintainability.**
