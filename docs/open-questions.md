# Open Questions — `docs/specs/docmend.md`

## Important Notes

- **Document Handling Rules and Guidelines:** [How to maintain this document](#how-to-maintain-this-document)
- **Terminology:**
  - _open question_ (`OQ-###`) is a decision still to be made — the primary unit of this document.
  - _resolved question_ (`RQ-###`, already settled) lives in the companion file [`resolved-questions.md`](resolved-questions.md).
- **Priority scale:** open questions carry a `P0 blocker` / `P1 near-blocker` / `P2 decision` label; the gap-analysis-sourced ones also carry a High / Medium / Low gap-analysis priority. The full ranked register with downstream-impact analysis lives in [`gap-analysis.md`](reviews/gap-analysis.md).
- **Status:** OQ-001..041 and OQ-043 are settled — see [`resolved-questions.md`](resolved-questions.md), RQ-001..041 and RQ-043. OQ-042 is settled for now by RQ-042. **Open: the rest of OQ-042.**

## Table of Contents

- [Open Questions — `docs/specs/docmend.md`](#open-questions--docsspecsdocmendmd)
  - [Important Notes](#important-notes)
  - [Table of Contents](#table-of-contents)
  - [Open questions](#open-questions)
    - [OQ-042 — A leading `---` pair whose content is not a YAML mapping](#oq-042--a-leading-----pair-whose-content-is-not-a-yaml-mapping)
  - [How to maintain this document](#how-to-maintain-this-document)

## Open questions

OQ-001..041 and OQ-043 are settled; see [`resolved-questions.md`](resolved-questions.md), RQ-001..041 and RQ-043. New decisions are added here as OQ-### per the rules below.

OQ-042 comes from the 2026-07-19 project review, which called it OQ-1. That report left the tree on 2026-08-02; read it with `git show 457a1fa^:docs/fable-review/2026-07-19-docmend-review.md`.

### OQ-042 — A leading `---` pair whose content is not a YAML mapping

**Priority:** P2 decision  
**Owner:** owner  
**Needed by:** the end of the rollout's first read-only pass  
**Spec references:** `docs/specs/docmend.md` FR-016, §21 OQ-042; `adr-0011-frontmatter-optional-minimal-split`; RQ-042

RQ-042 keeps the strict rule for now: `verify` reports a leading `---` pair whose content is not a YAML mapping. Should that rule stay once the rollout's first read-only pass has shown how many documents it affects?

#### Agent notes

- **Strict (in force):** ordinary text that starts with a horizontal rule is reported too.
- **Lenient:** treat such a block as "no frontmatter", which adr-0011 allows. That removes the false findings, but a damaged frontmatter block that docmend wrote itself would then pass silently.
- **What decides it:** the number of real documents that the strict rule reports although they carry no frontmatter.
- The lenient rule needs an adr-0011 amendment and a changed test; the strict one is already pinned by a test.

#### My Comments

## How to maintain this document

These rules govern **both** files: this one (open) and its companion [`resolved-questions.md`](resolved-questions.md) (settled).

- Read **[Open questions](#open-questions)** for anything that still needs a call. Everything settled lives in [`resolved-questions.md`](resolved-questions.md) — you should not have to read it to know what's outstanding.
- When a question is settled, move it to [`resolved-questions.md`](resolved-questions.md). If a question is partially settled, move the decided half there and leave a focused open question here covering _only_ the remaining fork.
- Once an ADR is written for a settled question, the resolved decision can be safely condensed to an ADR pointer or removed from `resolved-questions.md` to control its size. The ADR is the canonical record of the decision.

**Rules:**

1. **Open questions first, distilled.** Each open question states _only_ the unresolved decision — not the history behind it. The history lives in `resolved-questions.md` and in the research reports.
2. **When a question is settled, move it to `resolved-questions.md`.** Relocate its substance there (record the decision + any ADR) and remove it from this file. Never leave a settled item in Open questions.
3. **Split partially-settled items.** If a gap is half-decided, move the decided half to `resolved-questions.md` and leave a focused open question here covering _only_ the remaining fork.
4. **Two comment layers per open question, kept separate:**
   - `#### Agent notes` — research/reconciliation context, maintained by the assistant.
   - `#### My Comments` — the owner's notes and decisions; **the assistant does not edit this block.** (When an OQ is relocated to `resolved-questions.md`, its owner comments are preserved verbatim.)
5. **Cross-reference by stable ID.** `OQ-###` = open question and `RQ-###` = resolved question. ADRs, the spec, and TODO link here by those IDs — keep them stable. Heading anchors derive from heading _text_, so moving an item between files changes file-qualified links such as `open-questions.md#oq-001--...`; update every referring ADR/TODO/spec/research link in the same change. If you must renumber, update the referencing docs in the same change.
6. **Not a log:** Do not append a log of routine maintenance or administrative changes. This is a _decision record_, not a change log. Use the Git history for that and `docs/handoff/` and/or `TODO.md` where appropriate.
