# Session Audit Checklist — AI Factory Standard

**Version:** v1.0 | **Applies to:** All projects using the AI Factory agent model

---

## When to create a session log

Create a session log for any session that involves:
- One or more agent dispatches
- A design or product decision
- A deliverable being created or materially revised
- External information or references being consulted
- A rebuttal or direction change

Do NOT create one for: single-question lookups, trivial edits, or read-only research with no output.

---

## Where logs live

Each project maintains its own audit trail:

```
docs/audit/
  sessions/
    YYYY-MM-DD-topic.md     ← one file per session
  decisions.md              ← running register of all decisions
  assumptions.md            ← all open hypotheses across sessions
  README.md                 ← context for new contributors
```

---

## Session log format

```markdown
# Session Log: YYYY-MM-DD — Topic
**Project**: [project name]
**Working directory**: [path]
**Agents active**: [comma-separated list with roles]
**Session summary**: [one sentence — what was the outcome]

---

## [HH:MM] Work Unit: [Short title]

### Objective
[What was asked, what problem was being solved, or what decision needed to be made.]

### Agent Outputs

**[Agent Name]** — [role]
> [3–5 sentence summary of what they proposed, designed, or produced. Capture the key claim, not every detail.]

- Key assumptions flagged: [list with `[hypothesis]` tags, or "none"]
- External references used: [sources cited, or "none — internal reasoning only"]

**[Agent Name]** — [role] *(if multiple agents)*
> [Summary]

- Key assumptions flagged: [list]
- External references: [list]

### Feedback & Rebuttals
- **[User / Agent name]**: [what they pushed back on or asked to change]
- **[Agent name]**: [how they responded, what they revised]

*(Skip this section if the output was accepted without rebuttal.)*

### Decision
- **Decided**: [what was chosen, in plain language]
- **Rationale**: [what evidence or argument carried the decision]
- **Rejected alternatives**: [what was not chosen and why]
- **Open assumptions**: [what remains unvalidated — use `[hypothesis: description]` format]
- **Explicitly deferred**: [what was scoped out and why]

---
```

Repeat the `## [HH:MM] Work Unit` block for each distinct piece of work in the session.

---

## Decisions register format

File: `docs/audit/decisions.md`

```markdown
# Decision Register

| Date | Work unit | Decision | Proposed by | Key rebuttal | Rationale | Open assumptions |
|------|-----------|----------|-------------|--------------|-----------|-----------------|
| YYYY-MM-DD | [topic] | [what was decided] | [agent/user] | [who pushed back, on what] | [why this won] | [hypothesis tag] |
```

Add one row per decision. If a decision was later reversed, add a new row — do not edit old rows.

---

## Assumptions index format

File: `docs/audit/assumptions.md`

```markdown
# Assumptions Index

| # | Assumption | Session | What would prove it wrong | Validation path | Status |
|---|------------|---------|--------------------------|-----------------|--------|
| 1 | [statement of the assumption] | [session link] | [falsifying condition] | [who to ask / what to test] | open / validated / invalidated |
```

When a `[hypothesis]` tag appears in any session log, add a row here. Mark "validated" when evidence confirms it. Mark "invalidated" and document what changed.

---

## Orchestrator responsibilities (Claude's role)

At session start:
1. Create `docs/audit/sessions/YYYY-MM-DD-topic.md` with the header block
2. Note the agents being activated

After each agent returns results:
3. Write a Work Unit block summarizing their output (do this immediately, not at end of session)
4. Extract any `[hypothesis]` tags from their output and note them

When the user gives feedback or a rebuttal:
5. Log the feedback in the Work Unit block before acting on it

When a decision is reached:
6. Complete the Decision section of the Work Unit
7. Add a row to `decisions.md`
8. Add any new open assumptions to `assumptions.md`

At session end:
9. Write the session summary line at the top
10. Append a row to `~/ai-factory/sessions/token-log.md` (per existing CLAUDE.md instructions)

---

## What counts as a "decision"

Log to `decisions.md` when:
- A design or architectural direction is chosen over alternatives
- A scope boundary is drawn (something explicitly included or excluded)
- A persona, framing, or problem statement is adopted
- An agent's recommendation is overridden by user feedback
- A hypothesis is validated or invalidated

Do NOT log: purely mechanical implementation choices with no strategic implication.

---

## On external references

Any time an agent uses external information (market data, competitor information, research, historical examples), the session log must note:
- What the reference was
- Whether it was verified or assumed (`[external::claude-knowledge]` = from training data, unverified)
- The citation tag per `CITATION_STANDARD.md`

If an agent cites something tagged `[hypothesis]` or `[external::claude-knowledge]`, flag it in the Open assumptions section so the user knows where to apply scrutiny.

---

## Template files

Copy these into any new project to initialize the audit structure:
`~/ai-factory/checklists/audit-template/`
