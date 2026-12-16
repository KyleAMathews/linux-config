---
name: evaluate-review
description: Evaluate an external pull-request review for technical accuracy, reviewer quality, and closure of the underlying bug class. Preserve every finding in a lossless audit. Routes to oracles-evaluate-review when the change touches @tanstack/oracles work. Use when review findings need code verification, fixes, an omission audit, or a separate PR readiness verdict.
---

# evaluate-review

Pick one workflow. Read it in full and follow it for the current request.

**Oracles workflow.** Use it when the repository uses `@tanstack/oracles` (a
`package.json` lists it, or the repository is TanStack/oracles) and the
reviewed change touches an oracle or code that an oracle owns. If you are
not sure, use it. Read the first of these that exists:

1. The `oracles-evaluate-review` skill, if this session lists it.
2. `node_modules/@tanstack/oracles/skills/oracles-evaluate-review/SKILL.md` in
   the package that owns the reviewed code. In a monorepo, this is
   `packages/<name>/node_modules/...`.
3. `packages/oracles/skills/oracles-evaluate-review/SKILL.md` in the
   TanStack/oracles repository.

If none exists, the dependencies are probably not installed. Tell the user,
and do not install them without asking.

**Generic workflow.** Use it for every other review, including reviews of
property-based or model-based tests that do not use `@tanstack/oracles`. Read
[references/workflow.md](references/workflow.md).

The review to evaluate:

$ARGUMENTS
