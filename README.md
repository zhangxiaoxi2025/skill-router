# skill-router

**Make installed skills actually usable.**

`skill-router` is an orchestration skill for environments with many installed skills.
It answers one practical question fast:

> **“Given this task, which skill should handle it?”**

Instead of making users remember skill names, guess trigger phrases, or manually coordinate multi-step work, `skill-router` discovers installed skills, builds a lightweight capability index, and routes each task to the best available skill.

It is not another executor.
It is the layer that keeps a growing skill library from turning into a junk drawer.

---

## Why this exists

Once you install more than a handful of skills, the UX starts to break:

- You **forget what is installed**
- You **don’t know which skill is the best fit**
- Multiple skills seem relevant, but **their boundaries are unclear**
- Some tasks naturally span stages like **research → plan → implement**, but users should not have to orchestrate that manually
- When no matching skill exists, agents often **guess badly instead of admitting the gap**

`skill-router` fixes that.

It gives you a routing layer that is:

- **practical** — picks the best installed skill for the job
- **honest** — surfaces capability gaps instead of faking competence
- **minimal** — stays out of the way when the answer is obvious
- **composable** — chains a small number of skills only when the task truly has stage boundaries

---

## What problem it solves

### Before
A user says:

> “Analyze this codebase, make a plan, then implement the fix.”

The agent now has to guess:

- Is there one installed skill that already covers this?
- Should it call a planner skill first?
- Should it chain research + planning + implementation?
- Should it just improvise with the base model?
- Is that safe?

### After
`skill-router` handles the decision:

- checks whether the user already named a skill
- classifies the task by intent and risk — but always checks for skill matches FIRST
- looks up the best installed skill(s)
- routes directly when one skill is enough
- chains up to 3 skills only when the task has real stage boundaries
- falls back only for low-risk general tasks when no skill matches
- clearly says **”no suitable skill exists”** for high-risk gaps when no skill covers them

Users get the benefit of a rich skill ecosystem **without needing to memorize or manage it manually**.

---

## Core idea

`skill-router` is a **router, not a replacement**.

It does **not** try to become the universal skill.
It does **not** compete with specialist skills.
It does **not** do work just because it can talk.

Its job is simple:

1. understand the task shape
2. inspect available installed skills
3. choose the best match
4. delegate cleanly
5. stay honest when no safe match exists

---

## What it does

- Discovers installed skills and maintains a lightweight capability index
- Routes tasks to the best matching installed skill
- Prefers a **single strong skill** over unnecessary orchestration
- Supports **small multi-stage chains** only when the task genuinely has stage boundaries
- Uses native model fallback only for **low-risk general work**
- Surfaces **high-risk or tool-dependent gaps** instead of bluffing
- Routes **project-review, architecture-review, and audit tasks** to specialist skills — not to performance tuners or native fallback

---

## What it does *not* do

- Does **not** replace domain-specific skills
- Does **not** execute high-risk tasks when no appropriate skill exists
- Does **not** chain skills by default
- Does **not** require every installed skill to ship custom metadata files
- Does **not** recommend new companion skills every time a gap appears
- Does **not** add routing overhead when the user already named the right skill
- Does **not** default "optimize" to "performance tune" — in existing-repo contexts, optimize means project-quality unless latency/throughput/memory/CPU is explicitly mentioned

## Minimal dependency ecosystem

`skill-router` has **routing judgment**, not independent planning or execution power.
On its own, it cannot turn a weak skill ecosystem into a strong one.

To be useful in practice, it should sit on top of a minimal ecosystem with at least:

1. **one planning skill** — for decomposition and sequencing
2. **one general execution skill** — for straightforward end-to-end work
3. **one investigation / browser skill** — for gathering missing context

A **parallel dispatch skill** helps, but is not required.

In other words: `skill-router` is the traffic controller, not the construction crew.
It can expose ecosystem gaps clearly, but it cannot fill them by itself.

---

## Design principles

### 1. Minimal orchestration wins
If one installed skill can do the job end-to-end, route there.
No ceremony. No routing theater.

### 2. Narrow beats broad
Prefer the precise specialist over the vague generalist when both technically match.

### 3. Never fake high-risk capability
For deployment, auth, browser automation, credentials, or other externally state-changing work, surface the gap rather than improvise.

### 4. Fall back only when the risk is low
Explaining, summarizing, restructuring text, or light analysis is fine for native fallback.
Production-impacting actions are not.

### 5. Refresh lazily
Update the index when it matters, not on every turn.

---

## How it works

### Step 1 — Classify the task
- Did the user explicitly name a skill?
- Does any installed skill match? (check FIRST — always)
- Is this high-risk and no skill covers it? → surface gap
- Is this low-risk and no skill matches? → native fallback

### Step 2 — Check installed capabilities
- Use the current capability index if it is fresh
- Refresh targeted entries when needed
- Rebuild fully only when the index is missing, stale, corrupted, or explicitly requested

### Step 3 — Select candidates
- Match task intent against inferred skill strengths
- Exclude skills whose out-of-scope areas clearly conflict
- Prefer specific matches over generic ones
- When multiple skills match, rank by intent tier: explain < performance < audit < architecture/roadmap

### Step 4 — Route or chain
- **One strong match** → route directly
- **Real stage boundaries** → chain up to 3 skills
- **No suitable match** → handle the gap honestly

### Step 5 — Handle gaps safely
- **Low-risk gap** → signal `fallback_to: native_model` (downstream renders output)
- **High-risk gap** → signal `gap_surface: true`, do not execute; offer safe partial help if possible

---

## Example outcomes

### User names a skill directly
> “Use the code-reviewer skill to review PR #42”

Result:
- Router does not interfere
- Delegates directly

### One obvious skill matches
> “Run a health check on this codebase”

Result:
- Routes to the installed health-related skill
- No chain

### Multi-stage task
> “Analyze this codebase, generate a plan, then implement the changes”

Result:
- Routes as a chain like:
  `analyze → plan → implement`
- Limited to a maximum of 3 skills

### No skill exists, but task is low-risk
> “Explain this regex”

Result:
- Explicitly says no matching skill was found
- Falls back to general model capability

### No skill exists, and task is high-risk
> “Rotate all production API keys and push them to all services”

Result:
- States that no installed skill safely covers this
- Does **not** improvise

### Review/optimize existing project
> “帮我看看这个项目还有哪些可以优化”

Result:
- Recognized as tier 4 (project audit) — NOT tier 2 (performance tune)
- Routes to project-review or architecture-review skill
- Does NOT route to performance-optimizer (no perf keywords present)
- Does NOT fall back to native model (code review / repo audit is not low-risk)

### Optimize with explicit performance intent
> “这个接口 latency 太高了，帮我优化一下”

Result:
- Recognized as tier 2 (performance tuning) via explicit perf keywords
- Routes to performance-optimizer

---

## Capability index

`skill-router` maintains its own lightweight capability index.

This index is:

- **derived by the router** from installed `SKILL.md` files
- **not** authored separately by every skill in v1
- meant to be **good enough for routing**, not a full ontology

Typical indexed fields include:

- `name`
- `description`
- `good_for`
- `typical_triggers`
- `risk_level`
- `specificity`
- `last_seen`
- `last_refreshed`

`not_for` is not indexed in v1 — exclusions are handled via description-conflict detection instead.

This keeps adoption friction low: existing skills do not need to be rewritten just to participate.

---

## Refresh model

The router refreshes capabilities **only when needed**:

- **New skill installed** → targeted refresh
- **Routing fails with no match** → targeted refresh in the relevant area
- **User asks explicitly** → full rebuild
- **Index looks stale or corrupted** → full rebuild
- **Normal case** → trust the current index

This keeps routing fast and avoids pointless rescans.

---

## Best-fit use cases

Use `skill-router` when:

- you have **multiple installed skills** and want sane coordination
- users do **not know skill names** in advance
- tasks often span **2–3 real stages**
- you want **honest handling of capability gaps**
- you want specialist skills to stay small and focused instead of making each one responsible for ecosystem-wide coordination

---

## Non-goals

`skill-router` is not trying to:

- become a universal mega-skill
- replace expert skills
- solve autonomous planning in the large
- create a heavy metadata standard for every skill
- add complicated scoring models in v1
- persist a global routing memory across sessions in v1

---

## MVP constraints

- Capability cards are **router-derived**, not skill-authored
- Skill-to-skill chaining uses a best-effort handover protocol: structured brief passed forward,
  failure halts the chain, max 3 stages (no formal inter-skill contract in v1)
- Candidate selection uses simple specificity and scope filtering, not a weighted scoring model
- The capability index is **session-scoped** in v1
- `not_for` exclusion lists are not indexed in v1; exclusions handled by description-conflict
  detection instead

---

## In one sentence

`skill-router` makes a skill ecosystem usable by deciding **which installed skill should act, when to chain, and when to admit no safe match exists**.
