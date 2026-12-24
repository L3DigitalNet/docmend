# TODO.md

## User tasks

## Agent tasks

- [ ] Support the owner's first staged real-library rollout under spec section 18.4.

  Scan read-only, review the plan and skip pile, apply a filtered subset, then widen. Expand the weird-document corpus only through the adr-0015 re-synthesis procedure so no real library bytes or paths enter this public repository.

  After the read-only pass, count the documents that `verify` reports only because they start with a `---` divider, and put OQ-042 to the owner with that count.
