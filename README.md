# Skill Router

A pure orchestration skill that discovers installed skills, maintains a lightweight capability index, and routes tasks to the most suitable skill(s) — without replacing them.

## What it does

- Scans for installed skills and builds a router-maintained capability index
- Classifies incoming tasks by intent, risk level, and complexity
- Routes to the best matching installed skill (or chain of up to 3 skills for genuinely multi-stage work)
- Falls back to native model capability for low-risk general tasks with an explicit disclaimer
- Surfaces capability gaps clearly for high-risk or tool-dependent tasks instead of silently guessing

## What it does not do

- Does not replace domain-specific skills
- Does not execute tasks directly unless no skill matches and the task is low-risk general work
- Does not require every installed skill to ship its own metadata file
- Does not chain skills by default — chains only for tasks with real stage boundaries
- Does not recommend companion skills on every gap — only when the gap is recurring and materially impactful

## Recommended companion skill categories

Skill-router treats these as optional companions — uses them when installed, does not assume they exist:

- **Planning / decomposition skills** — help break down large tasks before routing
- **General execution skills** — handle straightforward end-to-end work
- **Investigation / browser skills** — surface context before routing decisions
- **Parallelization skills** — split embarrassingly parallel work across skill calls

## Graceful degradation

| Situation | Behavior |
|---|---|
| No index exists | Full rebuild before first routing decision |
| No skill matches, low-risk task | Native model with explicit disclaimer |
| No skill matches, high-risk task | State gap clearly, do not execute |
| Skill invocation fails | Attempt re-route to next best candidate; if none, surface gap |
| User names a skill directly | Skip routing entirely, delegate immediately |

## Refresh model

The capability index is refreshed lazily, not proactively:

- **On new skill install reported by user** → targeted refresh of new entry only
- **On routing failure with no match** → targeted refresh of relevant area
- **On explicit user request** → full rebuild
- **On index corruption or staleness detected** → full rebuild
- **Default** → do not rescan; trust the existing index

## Example prompts

```
# Explicit routing request
"Which installed skills should handle this PR review?"

# Multi-skill orchestration request
"帮我分析这个 PR，然后更新 CHANGELOG，再推送"

# New skill notification
"I just installed the codex skill"

# Discovery request
"What can all my installed skills do right now?"

# Task spanning domains
"Deploy this app and then run the smoke tests"
→ routes to appropriate deploy skill if one exists
```

## MVP limitations

- **Capability cards are router-derived, not skill-authored.** The router infers each skill's capabilities from its SKILL.md. This means skills with unclear or missing frontmatter will have imprecise index entries. A future version may adopt per-skill authored capability cards.
- **No skill-to-skill communication protocol.** When chaining, the router passes context explicitly but there is no formalized schema for structured inter-skill output. Chaining is best-effort.
- **No scoring model.** Candidate selection uses simple specificity preference and `good_for` / `not_for` filtering. No weighted scoring system in v1.
- **No long-term memory.** The capability index lives for the session duration. It is not persisted across sessions in v1.
