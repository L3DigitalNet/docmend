# Agents

**Session state:** Agent Handoff SessionStart injects `docs/handoff/state.md`; do not reread it when injected. Then use this file and `docs/handoff/conventions.md`.

**Full conventions reference:** [`docs/handoff/conventions.md`](docs/handoff/conventions.md) - LLM-targeted pattern library. Check it before adding persistent patterns.

**Detailed review workflows:** not configured for this repo.

## Project

`docmend` is a Python CLI tool (v2.0.2 released 2026-07-22 — the full scan/plan/apply/restore/verify pipeline is live) for normalizing, repairing, and converting a large library (>100k files) of legacy `.txt`/`.html` documents into clean, well-structured Markdown.

Read [`docs/specs/docmend.md`](docs/specs/docmend.md) (SPEC-VHHB, `full` profile, binding Agent Implementation Contract in Appendix B) before proposing any implementation.

## Task Tracking

- [`docs/TODO.md`](docs/TODO.md) — user tasks above agent tasks; don't complete a user task unless asked.
- [`docs/repo-hygiene.md`](docs/workflows/repo-hygiene.md) — periodic repository hygiene checklist for cleanup and maintenance passes.
- [`docs/open-questions.md`](docs/open-questions.md) / [`docs/resolved-questions.md`](docs/resolved-questions.md) — the spec's `OQ-`/`RQ-` decision backlog.

## Non-Negotiables

- This repo is public — see conventions #6 before adding any file, fixture, or doc: never real library documents, paths, or personal content.
- Seven Project Standards packages are adopted (adr, agent-handoff, cli-documentation, markdown-frontmatter, markdown-tooling, project-spec, and python-tooling), managed via the V5 control plane (`.standards/`) — conventions #1-#5 and #8 are their operational how-to. Markdown Frontmatter is scoped only to ADRs (ADR-0023); see conventions #7 for the product, specification, and ADR frontmatter boundaries.
- Never hand-edit a standard-owned file to bypass a check (conventions #8).

## Review Orchestrator Note

- Full `review-orchestrator` sweeps now run selected child reviews with bounded parallelism by default, currently up to `8` in parallel after planning, preflight, and shared research complete.
- The shared-research phase can legitimately take around `10` minutes on larger or research-heavy repos before child reviews start, so treat that as normal unless heartbeats stop or no artifact activity appears beyond that window.
- Expect the sweep index, child review reports, and `*-execution.json` manifests under `docs/reviews/` while the sweep is running.
- Do not describe sweep child reviews as running “one at a time” unless the sweep was explicitly configured down to serial execution.

Go work uses the module and toolchain declared in `go.mod`. Install pinned tools with `make go-tools`, use `make go-format` for fixes, and run `make go-check` before reporting Go changes complete.

<!-- prettier-ignore-start -->

<!-- BEGIN project-standards:agent-handoff -->
<!-- markdownlint-disable MD025 -->
# Agent Handoff

SessionStart injects the handoff state; do not reread it. If a session starts without it, read `docs/handoff/state.md`. Use the repo-local `agent-handoff` skill at closeout and when recording durable facts. Keep project knowledge inside this repository and store credential references only, never values.
<!-- markdownlint-enable MD025 -->
<!-- END project-standards:agent-handoff -->

<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->

<!-- BEGIN project-standards:markdown-tooling -->
<!-- markdownlint-disable MD025 -->
# Markdown and structured-text tooling

After changing Markdown, JSON, YAML, or any other file it covers, run `node .standards/packages/markdown-tooling/check.mjs` before claiming completion; `--fix` applies Prettier. Never run Prettier or markdownlint directly, and do not add overlapping tools.
<!-- markdownlint-enable MD025 -->
<!-- END project-standards:markdown-tooling -->

<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->

<!-- BEGIN project-standards:python-tooling -->
<!-- markdownlint-disable MD025 -->
# Python tooling

Use uv for environments and dependencies. After changing Python, run `uv run python scripts/check.py` before claiming completion; `--fix` applies the Ruff fixes. Do not add another Python formatter, linter, or type checker.
<!-- markdownlint-enable MD025 -->
<!-- END project-standards:python-tooling -->

<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->

<!-- BEGIN project-standards:markdown-frontmatter -->
<!-- markdownlint-disable MD025 -->
# Markdown Frontmatter

Managed Markdown carries YAML frontmatter; `.standards/config.toml` selects the files. Use the repo-local `markdown-frontmatter` skill before creating a managed document or editing frontmatter. Check with `project-standards validate`.
<!-- markdownlint-enable MD025 -->
<!-- END project-standards:markdown-frontmatter -->

<!-- prettier-ignore-end -->
