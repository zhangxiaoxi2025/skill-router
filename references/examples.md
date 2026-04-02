# Routing Examples

## 1. Explicit skill named → router does not activate

**User**: "Use the code-reviewer skill to review PR #42"

**Router behavior**: STOP. User named the skill directly. Delegate immediately.

**Output**: `[delegates to code-reviewer, no routing overhead]`

---

## 2. Single-skill routing

**User**: "Run a health check on this codebase"

**Router behavior**:
- Index lookup finds `health` skill
- Single strong match → route directly
- Concise output: "Routing to `health` skill. Coverage: test runner, linter, type checker, dead code."

**Output**: `[delegates to health skill]`

---

## 3. Multi-stage routing (genuine boundaries)

**User**: "Analyze this codebase, generate a plan, then implement the changes"

**Router behavior**:
- Task has three real stages: research → plan → implement
- Candidates: `code-archaeologist` (analyze), `planner` (plan), `frontend-developer` / `backend-developer` (implement)
- Chain: analyze → plan → implement
- Max 3 skills enforced

**Output**: "Routing to `code-archaeologist` → `planner` → `backend-developer`. Reason: three-stage task with clear boundaries. Chaining limited to 3."

---

## 4. Low-risk native fallback

**User**: "Explain what this regex does: `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`"

**Router behavior**:
- No installed skill specifically handles regex explanation
- Task is low-risk, general-purpose (explanation)
- Native model fallback with explicit disclaimer

**Output**: "No matching skill found. Using general capability. This regex validates an email address..."

---

## 5. High-risk capability gap (do not fake)

**User**: "Rotate all production API keys and push the new values to all connected services"

**Router behavior**:
- Task is high-risk (credential-handling, externally state-changing)
- No installed skill matches
- Surface gap clearly. Do not proceed with native model.

**Output**: "This task involves credential rotation across production services — a high-risk, externally state-changing operation. No installed skill covers this. I cannot safely complete this task. Consider a dedicated secrets-management skill if this is a recurring workflow."

---

## 6. New skill installed → targeted refresh

**User**: "I just installed the `connect-chrome` skill"

**Router behavior**:
- Targeted refresh: read the new skill's SKILL.md, derive capability card
- Update index entry for `connect-chrome`
- Confirm registration

**Output**: "`connect-chrome` registered. Capability: launches real Chrome with Side Panel extension. Good for: authenticated browser testing, observing live agent actions. Risk: medium."

---

## 7. Task spans domains but one skill handles it end-to-end

**User**: "Refactor this Django model and update all related migrations"

**Router behavior**:
- Appears to touch Django backend + database schema
- `django-expert` skill covers both model design and migration generation end-to-end
- Do NOT chain `django-orm-expert` + separate migration skill
- Route to single strong match

**Output**: "Routing to `django-expert`. Covers model refactoring and migration generation in one skill."

---

## 8. No suitable skill exists (low-risk)

**User**: "Write a haiku about async Python"

**Router behavior**:
- No installed skill for creative writing
- Task is low-risk, general-purpose
- Native model fallback with disclaimer

**Output**: "No matching skill found for creative writing. Using general capability. [haiku output]"

---

## 9. Narrow skill preferred over broad skill

**User**: "Find all SQL injection vulnerabilities in this codebase"

**Router behavior**:
- Candidates: `cso` (general security audit), `code-reviewer` (general review)
- `cso` is narrow and specific to security — preferred
- Route to `cso`, not `code-reviewer`

**Output**: "Routing to `cso`. Reason: narrow match for security vulnerability scanning. More specific than general code-reviewer."

---

## 10. Failed skill invocation → re-route attempt

**User**: "Run the django-expert skill to generate API endpoints"

**Router behavior**:
- Initial delegation to `django-expert` fails (skill not found or error)
- Attempt re-route: check index for alternative
- Next best candidate: `django-api-developer`
- Route to alternative if found

**Output**: "`django-expert` unavailable. Re-routing to `django-api-developer`."

---

## 11. Task requires refresh before routing decision

**User**: "Use the newest installed skill for API design"

**Router behavior**:
- "Newest" implies a recent install not yet in index
- Targeted refresh: scan for recently added skills
- Index updated → route to appropriate skill

**Output**: "Found `api-architect` (installed 2 days ago). Routing there. Refreshing index first."

---

## 12. Explicit routing explanation request → verbose output

**User**: "Walk me through your routing decision for this task in detail"

**Router behavior**:
- User explicitly requested verbose mode
- Expand all steps: task classification, candidate list, scoring rationale, execution order, gap assessment

**Output**: Full verbose routing explanation as requested.
