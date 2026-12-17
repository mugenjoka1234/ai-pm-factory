# Pre-Delivery Checklist: External Deliverable

**Run by:** Jordan (Communications & Narrative Lead)  
**When:** Before any document is handed to the user for external sharing  
**Format:** Work through each item. A single FAIL means the document is not ready.

---

## Audience Structure

- [ ] **Two-audience test passed** — strategic hypotheses (questions decision makers answer in the room) and user hypotheses (questions validated with research participants) are in separate sections, not mixed in the same table or framing
- [ ] **Each section has a clear intended reader** — executive leadership, product/UX team, research facilitator, or engineering — and does not address multiple audiences simultaneously
- [ ] **The body stands alone** — a reader can understand the main argument and take action without opening the appendix

## Attribution

- [ ] **All specific numbers have source tags** — every percentage, dollar amount, merchant count, or time duration carries `[internal::file]`, `[internal::data]`, `[external::claude-knowledge]`, `[rule::public]`, or `[hypothesis]`
- [ ] **All hypotheses are labeled** — no claim is presented as validated fact unless it has a source that is not `[hypothesis]`
- [ ] **Internal data is flagged** — any figure sourced from internal OKRs, internal systems, or user-provided context is marked as internal-only and not safe for public sharing without authorization
- [ ] **Appendix: Sources section present** — if the document contains citations, a complete source table exists at the end

## Links and References

- [ ] **All URLs are clickable hyperlinks** — no plain text URLs in a document intended for external sharing
- [ ] **All internal file references are resolved** — any `~/CLAUDE.md` or file path reference is accompanied by the actual quoted value, not just the path

## Format and Structure

- [ ] **Document looks like its declared format** — an executive brief has the density and structure of an executive brief; a research brief is actionable in a 30-minute session; a product brief does not read like a technical spec
- [ ] **Supporting detail is in appendices or collapsed sections** — detailed merchant profiles, engineering notes, and full source tables are not in the primary reading flow
- [ ] **Tables are readable** — no table wider than the readable column; column headers are self-explanatory without reading surrounding text
- [ ] **The ask or decision is explicit** — the document ends with a clear call to action, decision needed, or next step; it does not trail off into supporting detail

## Hygiene

- [ ] **No broken references** — every `See PITCH_RESEARCH.md` or similar cross-reference points to a file that exists
- [ ] **Version and date present** — the document states when it was prepared
- [ ] **Repo URLs are current** — any GitHub links point to the canonical repo, not an archived or deprecated copy

---

## Result

| Status | Meaning |
|--------|---------|
| All items pass | Document is ready for external handoff |
| Any item fails | Document is not ready — return to the relevant agent for correction |

Record the checklist result in the session log under `open_items` if any item fails.
