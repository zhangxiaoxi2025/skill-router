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
IF any installed skill matches → proceed to STEP 2
IF no skill matches AND task is high-risk → surface gap, do not proceed
IF no skill matches AND task is low-risk → native model fallback
```

**Decision order matters:** Always check for skill matches FIRST, regardless of risk level.
A high-risk task that matches a high-risk-capable skill should be routed there — not rejected upstream.

**High-risk tasks** (surface gap only when NO skill covers them):
deployment, credential-handling, externally state-changing, platform-authenticated,
browser-automation, permission-changing, production database writes.

**Low-risk general tasks** (native model acceptable when no skill matches):
explanation, summarization, text restructuring, light analysis, basic planning.

**NOT low-risk — route to skill, do not fallback:**
code review, repo audit, architecture critique, project audit, benchmark review,
optimization recommendations for an existing project, refactor planning for an existing codebase,
assess/critique existing work. These are review-type tasks and belong to specialist skills.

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
2. **Exclude** skills whose description explicitly contradicts the task intent
   (e.g., skill says "designed for Python only" → exclude for a JS-only task)
3. Score remaining candidates by specificity — prefer narrow match over broad
4. Prefer proven installed capability over improvised direct execution

**not_for filtering is deferred to v2.** In v1, the router cannot reliably infer
`not_for` from auto-derived SKILL.md entries. Instead, step 2 uses direct
description-conflict detection: if the skill's own description says it does NOT
handle this class of task, exclude it. No separate exclusion list required.

**Intent-tier scoring (tiebreaker when multiple skills match):**
When multiple skills score similarly, prefer by intent tier — rank from low to high:

```
tier 1 (lowest):  simple explanation, summarization
tier 2:            performance tuning, speed optimization
tier 3:            code review, bug investigation
tier 4:            project audit, repo critique, benchmark review
tier 5 (highest):  architecture review, roadmap/prioritization review
```

**Why this matters:** "帮我看看这个项目" is tier 4–5, NOT tier 1–2.
If a tier-4 skill matches, do not route to a tier-1 or tier-2 skill just because
both technically overlap. The user's intent tier determines the right specialist.

### STEP 4 — Route or Chain

```
1 skill sufficient → use that skill
Task has genuine stage boundaries → chain (max 3 skills), prefer sequential not parallel
No good match → STEP 5
```

Only chain when the task has real, meaningful stage boundaries (e.g. research → implement → review).
Do not force a chain when one skill can complete the task alone, even if the task touches multiple domains.

**Chain Handover Protocol (v1 — best-effort):**
- **Context passed forward:** task goal, accumulated findings, user constraints, previous skill output summary
- **Context NOT reset between stages:** each skill receives prior results as input, not a blank slate
- **On failure:** if a chained skill fails, halt the chain; report which stage failed and why; do not silently continue
- **Format:** pass a structured brief to the next skill (goal + findings + pending work), not raw output copy-paste
- **Max chain:** 3 skills. If more stages are needed, surface a gap rather than over-orchestrate

### STEP 5 — Handle the Gap

- **Low-risk gap**: signal `fallback_to: native_model`. Downstream system handles the actual output.
- **High-risk gap**: signal `gap_surface: true`, do not execute. Offer a safe partial alternative if possible.
- **Companion skill recommendation**: only if the gap is recurring and materially hurts quality, safety, or efficiency.

**Router is a router, not an executor.** Step 5 outputs a routing decision tag,
not a formatted response. The surrounding system (agent shell, prompt handler) is
responsible for rendering the fallback message or surfacing the gap to the user.

## Output Behavior

**Concise mode (default)**:
State the routing outcome in 1–3 sentences: selected skill(s), why, and any fallback used.

**Verbose mode** (when user explicitly asks, or routing choice is non-obvious):
Include task understanding, candidate list, scoring rationale, execution order, and gap assessment.

**Never**: write a routing essay in default mode.

### Review / Audit / Optimization Output Guidance

When routing to a project-review, architecture-review, audit, or optimization skill,
the router should signal that structured output is expected. The downstream skill
is responsible for producing it, but the router sets the expectation.

**Expected output structure for review-type tasks:**

```
## current_project_stage
  (e.g., research prototype / reproducible prototype / engineering phase)
  Include evidence: what in the codebase indicates this stage

## top_high_value_issues  (max 5, ranked)
  Each item includes:
  - what the problem is
  - why it matters now
  - what evidence in the code/repository supports the claim

## non_priority_cleanup  (brief list)
  Real issues, but lower urgency — do not elevate these to top issues

## prioritized_next_steps  (ranked with rationale)
  Why each step is next, what blocking relationship exists, what the payoff is

## evidence_chain
  For each high-value issue: code path, design principle, or data that led to the judgment
  Without evidence, the review is just opinion — not analysis
```

**Why this matters:** An optimization request for an existing project without structured
output is just a list of generic suggestions. Structured output makes the review credible,
actionable, and scoped to the project's actual stage.

## Routing Rules

1. Named skill → delegate, no routing overhead
2. No skill matches, low-risk → signal `fallback_to: native_model` (downstream renders output)
3. Single strong match → one skill, no chain
4. Genuine stage boundaries → chain max 3 skills
5. No skill matches, high-risk → signal `gap_surface: true`, do not execute
6. Skill matches → route there regardless of risk level; let the skill manage its own risk scope
7. Narrow skill match > broad skill match
8. Proven installed skill > improvised direct execution
9. **Review/audit/critique existing project** → prefer project-review, architecture-review, or domain-specific best-practice skills over native fallback or performance skills
10. **Optimize existing project** (no explicit perf keywords) → treat as project-quality request, not pure performance tuning; prefer audit/prioritization skills over performance-optimizer
11. **Optimize + latency/throughput/memory/CPU** → OK to route to performance-optimizer; explicit perf intent overrides tier 4–5 default
12. **Review chain eligible** → tasks like "review → plan → implement" may chain: review skill first to assess project state, then route based on findings

## Capability Index (Router-Maintained)

Skill-router maintains its own lightweight index of installed skills. Index entries are **derived by the router** from installed SKILL.md frontmatter and content — no per-skill capability-card.md is required in v1.

Each entry contains:

| Field | Description |
|---|---|
| name | Skill display name |
| description | One-line summary derived from SKILL.md |
| good_for | Task types the skill handles well (router-inferred from description/triggers) |
| typical_triggers | Phrases or patterns that indicate this skill |
| risk_level | low / medium / high / critical |
| specificity | narrow / broad |
| last_seen | When the skill was last confirmed present |
| last_refreshed | When this index entry was last updated |

**not_for is not indexed in v1.** Exclusions are handled by direct description-conflict
detection in STEP 3 instead. Per-skill exclusion lists require v2 or explicit skill metadata.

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
- **Disambiguate "optimize".** Do not treat "optimize" as shorthand for "performance tune." In existing-repo contexts, optimize means project-quality and prioritization unless the user explicitly mentions speed, latency, throughput, or memory.
- **Match intent tier, not keyword.** A tier-4 (project audit) match beats a tier-2 (performance) match when the user's request is "帮我看看这个项目" — even if both skills technically overlap.
