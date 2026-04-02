# Capability Card Schema

**Purpose**: Defines the internal format used by skill-router to summarize installed skills in its capability index.

**Design constraint**: These cards are **derived and maintained by skill-router**, not authored by individual skills. The router reads each installed skill's SKILL.md and populates these fields. No per-skill metadata file is required in v1.

---

## Required Fields

### name
**Type**: string
**Description**: Skill display name, exactly as it appears in the skill's SKILL.md `name` field.

---

### description
**Type**: string (1–2 sentences)
**Description**: One-line summary of what the skill does, derived from the SKILL.md body or purpose section.
**Routing use**: First-pass match against task intent.

---

### good_for
**Type**: list of string
**Description**: Explicit list of task types this skill handles well.
**Routing use**: Primary matching field. If `task_intent ∩ good_for ≠ ∅`, skill is a candidate.
**Rule**: Prefer specific over generic entries. "SQL query optimization" > "database work".

---

### not_for
**Type**: list of string
**Description**: Explicit list of task types this skill does NOT cover. This is the most important field for routing precision — it prevents false positive matches.
**Routing use**: Hard filter. If `task_intent ∈ not_for`, skill is excluded.
**Rule**: Every skill should have at least 1 entry here. Be specific.

---

### typical_triggers
**Type**: list of string
**Description**: Phrases, patterns, or slash commands that typically invoke this skill.
**Routing use**: Heuristic辅助 field for ambiguous cases. Not a primary matching signal.

---

### risk_level
**Type**: enum: `low` | `medium` | `high` | `critical`
**Description**: Risk level of tasks this skill typically handles.
**Routing use**:
- `high` / `critical` tasks: never route via native model fallback.
- `medium` tasks: use native fallback only with explicit disclaimer.
- `low` tasks: native fallback acceptable without special notice.

| Level | Meaning | Native Fallback Allowed? |
|---|---|---|
| low | Read-only, reversible, no external side effects | Yes |
| medium | May produce non-trivial output, minor side effects | With disclaimer |
| high | Externally state-changing or permission-adjacent | No |
| critical | Credential-handling, deployment, auth, destructive | Absolutely not |

---

## Optional Fields

### specificity
**Type**: enum: `narrow` | `broad`
**Default**: `broad` if not specified
**Description**: Whether the skill covers a narrow vertical or a wide horizontal.
**Routing use**: When two candidates both match, prefer the more specific one.
**Example**: `django-expert` is `narrow` (Django only). `python-expert` is `broad` (Python ecosystem broadly).

---

### last_seen
**Type**: timestamp (ISO 8601)
**Description**: When this skill was last confirmed present in the skill ecosystem.
**Routing use**: Staleness check. If `last_seen` is older than the session, consider re-confirming presence before delegating.

---

### last_refreshed
**Type**: timestamp (ISO 8601)
**Description**: When this index entry was last updated (derived from skill metadata or manual update).
**Routing use**: Determines whether a targeted or full refresh is needed before routing.

---

### owner
**Type**: string
**Description**: Name or identifier of who maintains this skill.
**Routing use**: Informational only. Does not affect routing decisions.

---

### version
**Type**: string (semver)
**Description**: Skill version. Updated on breaking changes.
**Routing use**: Staleness signal. If the installed version differs from indexed version, refresh entry.

---

## Example Derived Card

```yaml
name: django-expert
description: Full-stack Django development — models, views, ORM, admin, and DRF APIs.
good_for:
  - Django model design
  - Django REST Framework APIs
  - Django ORM query optimization
  - Django admin customization
  - Django migration planning
not_for:
  - Flask or FastAPI projects
  - Async Django outside of channels
  - Frontend React/Vue work
  - Database-agnostic ORM questions
typical_triggers:
  - "/django"
  - "Django model"
  - "Django REST"
  - "Django admin"
risk_level: medium
specificity: narrow
last_seen: "2026-04-01T10:00:00Z"
last_refreshed: "2026-04-02T08:30:00Z"
owner: community
version: "2.1.0"
```

## v1 Constraints

- Cards are **derived by the router**, not authored per-skill.
- `good_for` and `not_for` are inferred from SKILL.md content in v1.
  This means imprecise SKILL.md frontmatter produces imprecise cards.
- `typical_triggers` is inferred from skill name and slash command patterns in v1.
- A future version may adopt per-skill authored cards for higher precision.
