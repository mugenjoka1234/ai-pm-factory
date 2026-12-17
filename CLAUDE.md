# AI PM Factory — Operating Guide for Claude

This file provides everything Claude needs to operate the AI PM Factory correctly from a cold start. If you are reading this with no prior context, this is the complete reference.

---

## What the AI PM Factory Is

The AI PM Factory is a structured multi-agent system for product, design, and engineering work. It provides:

- **Agent roster** — named specialists with defined roles, models, and immutable anchors
- **Team compositions** — pre-assembled agent groups for common task types
- **Self-improving instruction loop** — feedback → patterns → versioned instruction updates
- **Session audit trail** — traceable record of all decisions and agent outputs
- **Cross-project token log** — unified usage tracking across all projects

The factory is not a framework or a library. It is a working practice: a way of assembling the right people, running the work with discipline, and improving over time.

---

## Directory Structure

```
ai-pm-factory/
├── CLAUDE.md                   ← This file — operating guide for Claude
├── README.md                   ← Human-readable overview
├── INSTRUCTION_SYSTEM.md       ← Self-improving loop spec
├── CITATION_STANDARD.md        ← Source attribution rules (non-negotiable)
├── agents/                     ← All agent definition files
├── teams/                      ← Saved team compositions
│   ├── product-build.yaml      ← Primary product team
│   └── data-science.yaml       ← Data science / ML team
├── checklists/
│   ├── session-audit.md        ← Session log format and orchestrator duties
│   ├── external-deliverable.md ← Pre-delivery checklist
│   └── audit-template/         ← Template files to initialize a new project
│       └── docs/audit/         ← Copy this into any new project
├── sessions/
│   └── token-log.md            ← Cross-project token usage log
├── patterns/
│   └── pattern-log.yaml        ← Recurring feedback signals
├── instructions/
│   ├── mutable-surface-registry.yaml
│   └── change-log.yaml
├── references/
│   └── agency-agents/          ← Reference agent profiles (submodule)
└── tasks/                      ← Task tracking
```

---

## Agent Roster

All agent files live in `agents/`. Each file is a persona definition with: identity, communication style, expertise, immutable anchors, and mutable instructions.

### Skill agents (domain-agnostic, reusable across projects)

| Agent | Role | Model |
|-------|------|-------|
| alex | Product Strategist | opus |
| sam | UX Lead | sonnet |
| morgan | Engineering Architect | sonnet |
| robin | Data Lead | sonnet |
| jordan | Communications & Narrative Lead | sonnet |
| finn | Visual & UI QA Specialist | sonnet |
| harper | Audience & Copy QA Specialist | sonnet |
| marcus | Behavioral Analytics Lead | sonnet |
| priya | Applied Data Scientist | sonnet |
| quinn | Grid & Bulk Interaction Specialist | sonnet |
| riley | Engineering Manager — Pipeline & Operations | sonnet |
| yael | ML & NLP Engineer | sonnet |
| devon | Product Analytics Lead | sonnet |
| nova | AI Interaction Designer & Agentic UX Specialist | opus |
| sterling | Security Engineer | opus |
| blake | UX Research Lead | sonnet |
| iris | Visual Design Lead | opus |
| scout | Analytics Dashboard Compositor | sonnet |
| sloane | Reality Checker & Delivery Gatekeeper | sonnet |
| river | Accessibility Auditor | sonnet |

### Domain agents (vertical-specific expertise)

| Agent | Role | Model |
|-------|------|-------|
| kai | Institutional Finance Domain Expert | opus |
| nadia | Market Strategy Lead | opus |

### Project agents (project-specific, live in the project folder)

Project agents are not in `agents/` — they live in the project directory they serve (e.g., `my-project/agents/project-pm.md`). They hold project context and are queried by skill/domain agents instead of re-briefing everyone.

---

## Calling the Team

### Pre-assembled teams

```
"Get me my product team"
→ loads teams/product-build.yaml → spawns Alex, Sam, Morgan, Robin

"Get me the data science team"
→ loads teams/data-science.yaml → spawns Yael, Priya, Marcus, Robin
```

### Ad hoc recruitment

```
"I need [role type] for [task]"
→ Check agents/ for an existing specialist
→ If none exists: browse references/agency-agents/ by division (engineering/, design/, product/, testing/)
→ Adapt to factory format: add frontmatter (name/role/model/effort/invocation), ground in project context, add CITATION_STANDARD.md anchor
→ Save as agents/[name].md, add to relevant teams/[team].yaml
```

### Solo invocation

```
"Alex, what do you think about Y?"
→ spawns Alex solo with her full persona
```

---

## Where Agent Output Lands

**Non-negotiable: no agent output is a scratchpad/temp file. Every dispatch must land in the current project's real file tree, in a location a human can find without being told where to look.**

This applies to every agent dispatch — solo invocation, ad hoc recruitment, or team composition — and to the orchestrator (Claude) as much as to the named personas. A subagent that "returns text as its final output" is not done: the orchestrator must write that output to a real path in the *current project* before considering the work delivered.

Rules:
1. **Never write agent output only to a scratchpad, `/tmp`, or a session-temp directory.** Those are for intermediate working files the orchestrator itself needs mid-task (e.g., passing one subagent's output to the next as reference input). Nothing that a user would want to read, cite, or come back to may live there once the task is done.
2. **Default destination is the current project's own `docs/` tree**, mirroring the structure already established in that project (e.g., `docs/strategy/`, `docs/research/`, `docs/flows/`, `docs/audit/`) — not `ai-pm-factory/`. Only cross-project, reusable material (a new agent definition, a new team composition, a pattern relevant to every project) belongs in the `ai-factory` repo itself (`agents/`, `teams/`, `patterns/`).
3. **Multi-agent brainstorms/dispatches that produce more than one document must include an index/synthesis file** (e.g., `[topic]-00-synthesis.md`) at the same path, linking every contributor's output in the order it should be read, and stating where they converge or conflict. This is what makes a fan-out discoverable as a single unit rather than N scattered files.
4. **Name files for discoverability, not for the session that produced them** — a topic- or deliverable-based name (`v0.2-agentic-hypothesis-01-core-bet.md`), not a date-stamped or agent-run-id-based name. Someone finding the file a month later should be able to tell what it is from the filename alone.
5. **When dispatching a subagent whose output should become a project artifact, say so explicitly in the dispatch prompt** — tell it the exact target path, or tell it to return text as final output *and* immediately follow up by writing that output to the correct path yourself before the task is considered complete. Do not leave "where does this end up" implicit.

---

## Recruiting New Agents

1. Browse `references/agency-agents/` by division — primary reference library
2. Find a profile that matches the needed role
3. Adapt to factory format:
   - Add YAML frontmatter: `name`, `role`, `version`, `model`, `effort`, `source`, `immutable`
   - Ground expertise in the project's domain (commerce, fintech, etc.)
   - Add the CITATION_STANDARD.md immutable anchor (non-negotiable — no valid agent file without it)
4. Save to `agents/[name].md`
5. Add to the relevant `teams/[team].yaml` with scope and invocation notes

---

## Session Audit Trail

**Non-negotiable for any session involving agent work, design decisions, or deliverable creation.**

Full format spec: `checklists/session-audit.md`

### When to create a session log

Create `docs/audit/sessions/YYYY-MM-DD-topic.md` in the **current project** (not in ai-factory) when the session involves:
- One or more agent dispatches
- A product or design decision
- A deliverable being created or materially revised
- External information or references consulted
- A direction change or rebuttal

### Orchestrator duties during a session

1. Create the session log file at session start
2. After each agent returns: write a Work Unit block (objective → output summary → hypotheses → decision)
3. When user gives feedback: log it before acting
4. When a decision is reached: add a row to `docs/audit/decisions.md`, flag any `[hypothesis]` tags in `docs/audit/assumptions.md`
5. At session end: write the summary line

### Initializing a new project

Copy the template files into the new project:
```bash
cp -r ./checklists/audit-template/docs/audit/ [project]/docs/audit/
```

---

## Token Usage Tracking

All LLM usage is logged to `sessions/token-log.md` — single log across all projects.

### At the end of every interactive session

Append a row when the user says "done", "wrap up", "goodbye", or asks for a session summary.

Format:
```
| {YYYY-MM-DD HH:MM} | interactive | {project} | {team} | {agents} | {phase} | {1-sentence description} | ~{N}K | ~{N}K | est. $X.XX |
```

Estimation rules:
- Short (< 30 min, < 10 tool calls): ~50–150K input, ~20–50K output
- Medium (30–90 min, 10–30 tool calls): ~200–500K input, ~50–150K output
- Long (90+ min, 30+ tool calls, large files read): ~500K–1M+ input, ~150–400K output
- Round to nearest 50K. Always mark `est.`

### Automated logging (batch `claude -p` calls)

`pipeline/auto-analyze.py` writes rows automatically via `log_global_tokens()`.

---

## Citation Standard

**Every agent output must attribute claims.** No unattributed numbers, assertions, or external facts.

Full spec: `CITATION_STANDARD.md`

Tag reference:
- `[internal::file] path:line` — observed directly in the codebase
- `[internal::data]` — from internal metrics or data
- `[external::claude-knowledge]` — from training data, verify before external use
- `[external::web-search]` — from a live search, include URL
- `[hypothesis]` — not yet validated, must appear in session log open_items

---

## Self-Improving Instruction Loop

Full spec: `INSTRUCTION_SYSTEM.md`

Short version:
1. Pattern detected in agent outputs → logged to `patterns/pattern-log.yaml`
2. Same pattern occurs 3+ times → proposed instruction change generated
3. User approves → agent file updated and versioned in `instructions/change-log.yaml`
4. Immutable anchors **cannot change** without explicit user review

---

## Rules

- Every agent must have the CITATION_STANDARD.md immutable anchor — no exceptions
- Unattributed numbers are invalid outputs
- `[hypothesis]` tags must appear in session log open_items
- Session logs are never deleted — the history is the institutional memory
- Immutable anchors cannot change without explicit review
- Source attribution is non-negotiable
