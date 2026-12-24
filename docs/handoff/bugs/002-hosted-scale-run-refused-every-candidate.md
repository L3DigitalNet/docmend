---
bug_id: '002'
date: 2026-12-24
title: Hosted scale run refused every candidate
services: [scale-qualification]
status: fixed
---

# Hosted scale run refused every candidate

## Cause

All 23 weekly runs of the "Scale qualification" workflow failed between 2026-07-20 and 2026-12-21. GitHub then switched the schedule off for inactivity. Two harness rules were responsible, one hidden behind the other.

**Build requirement, 22 runs, exit 2.** `scale_build.py` demanded exactly `uv_build==0.11.6` in the committed `pyproject.toml`. The Project Standards migration in 2.0.2 (`834f075`) widened that line to a range, and that control plane owns the table. The harness refused every candidate, and `main()` dropped the message.

**RAM minimum, exit 1.** Preflight stopped every run below 16 GiB. A hosted 16 GB runner reports less, which the evidence of the first green run confirms. This most likely ended the first run, whose commit still had the exact pin. Its logs have expired, so that part is not proven.

The test fixtures carried their own copy of the old requirement, so CI stayed green the whole time.

## Fix

Pull request #53 (`67cbda2`, spec revision 0.46):

- The harness accepts a `uv_build` range that admits the qualified version and passes the exact pin to uv as a build constraint.
- A `--diagnostic` run records an unmet RAM minimum and reports `reference-mismatch`. Binding runs still stop.
- Every nonzero qualification exit states its reason on stderr.
- One test checks the build contract against the repository's own `pyproject.toml`.

Hosted run 51586440277 then finished 100,000 files with exit 0 in 26 minutes, with a peak of 2,071 MiB and no swap.

## Lesson

A contract that reads a file owned by another tool needs a test against the real file, because a synthetic copy hides the drift. A refusal must state its reason. When runs of one job end with different exit codes, look for a second cause before calling the first one the answer.
