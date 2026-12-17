# Citation Standard

**Version:** v1.0  
**Applies to:** All agents, all outputs, all sessions  
**Cannot be changed via the self-improving instruction system — this is a global immutable**

---

## Why This Exists

A claim without a source is an opinion. An opinion presented as fact in a pitch document, a product decision, or a sprint output can cause a wrong decision and damage credibility when challenged. Every number, assertion, behavioral claim, and external fact in an agent output must carry enough information for the reader to:

1. Verify the claim is real
2. Understand how current or reliable the source is
3. Distinguish validated data from a working hypothesis

---

## Source Type Taxonomy

Every claim must be tagged with one of the following:

| Tag | What it means | Required reference |
|-----|---------------|-------------------|
| `[internal::file]` | Data or context from a local file in this repo or project | Relative file path, e.g. `~/CLAUDE.md` |
| `[internal::data]` | Internal company data provided by the user in conversation | Describe what was provided, e.g. "user-stated in session" |
| `[external::claude-knowledge]` | From Claude's training data — subject to knowledge cutoff | State the cutoff risk: "training data, cutoff Aug 2025" |
| `[external::web-search]` | From a live web search performed during this session | Include the URL or source name |
| `[external::mcp]` | Retrieved via an MCP server tool call | Name the MCP server and tool |
| `[external::skill]` | Retrieved via a skill invocation | Name the skill |
| `[hypothesis]` | No external source — a reasoned estimate or assumption | Must state: what would validate this, and what decisions it affects |
| `[rule::public]` | From a published public standard, regulation, or industry rule | Document name + issuer, e.g. "WCAG 2.2 — w3.org/TR/WCAG22" |

---

## Format

### Inline citation (in body text)
Append the tag immediately after the claim:

> "Weekly active users are currently at 12,400."  
> `[internal::file] ~/CLAUDE.md — 2026 OKRs`

> "WCAG 2.2 requires a contrast ratio of at least 4.5:1 for normal text."  
> `[rule::public] WCAG 2.2 Level AA, Success Criterion 1.4.3 — w3.org/TR/WCAG22`

> "A typical user completes the onboarding form in 60–90 seconds."  
> `[hypothesis] Based on UX context reasoning. Validation: time-on-page analytics or a usability study.`

### Appendix reference (in formal documents)
When producing a document intended for external sharing (pitch decks, strategy briefs, leadership reviews), all cited sources must also appear in an **## Appendix: Sources** section at the end. Format:

```
## Appendix: Sources

[1] internal::file — ~/CLAUDE.md (the user's 2026 OKRs, retrieved session-002, 2026-04-11)
[2] rule::public — WCAG 2.2 Level AA, Success Criterion 1.4.3 (Contrast). Available: w3.org/TR/WCAG22
[3] rule::public — GDPR Article 17 (Right to erasure). Available: gdpr-info.eu
[4] hypothesis — Onboarding form duration (60–90s). Source: UX context reasoning. Not yet validated.
```

---

## Enforcement Rules

### What is blocked without a source tag
- Any specific number (percentage, dollar amount, time duration, user count)
- Any behavioral claim about users ("users do X", "they check Y")
- Any competitive claim ("Competitor A doesn't support offline mode", "Competitor B's free tier caps at 5 seats")
- Any technical assertion presented as fact ("the API responds in under 200ms")

### What is allowed without a tag
- Structural reasoning ("if A is true, then B follows")
- Process descriptions that are the agent's own output
- Questions and hypotheses explicitly framed as such

### What happens to a hypothesis
A `[hypothesis]` tag is NOT a shortcut to skip sourcing. It is a formal flag that means:
1. The claim cannot be used as evidence in a product decision without validation
2. It must appear in the `open_items` section of the session log
3. It should be converted to `[internal::data]` or a real source type once validated

---

## Applying This to Internal Client Data

When a number comes from internal client data (OKRs, activation rates, conversion rates, user counts), the citation must:
1. Reference the specific document or communication where it was stated
2. Note whether it is a target (goal), baseline (measured), or estimate
3. Distinguish between public-facing and internal-only numbers — do not put internal metrics in externally shared documents without explicit user confirmation

**Example:**
> "Onboarding completion rate target: 65% → 72%."  
> `[internal::file] ~/CLAUDE.md — 2026 OKRs (target, not measured baseline)`  
> *Note: Internal OKR. Do not include in externally shared documents without authorization.*

---

## Applying This to Claude's Own Knowledge

Claude's training data has a **knowledge cutoff of August 2025**. Any claim sourced from `[external::claude-knowledge]` carries these risks:
- Rules, rates, or regulations may have changed since the cutoff
- Company-specific information (pricing, product features) may be outdated
- External standards and regulations (accessibility guidelines, privacy law, API specs) publish periodic updates

When using `[external::claude-knowledge]`, always add: *"Verify against current documentation before citing externally."*

---

## Recruiting New Agents

Any agent file created in `~/ai-factory/agents/` must include the following in its **Immutable Anchors** section before the agent may be used:

```
- **Always attribute claims** — every statistic, number, behavioral assertion, or
  external fact in an output must carry a source tag per CITATION_STANDARD.md.
  Unattributed claims are invalid outputs. [hypothesis] tags must appear in the
  session's open_items.
```

This anchor is non-negotiable and cannot be removed via the self-improving instruction system.
