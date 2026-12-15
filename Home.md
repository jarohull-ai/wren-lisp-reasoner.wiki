# Wren Lisp Reasoner

Clean Wren development line with a deterministic Lisp-based Reasoner.

## What this project is

Wren remains the host application and companion runtime. The Reasoner is a
separate advisory layer for facts, rules, S-expressions, proofs, and explicit
uncertainty.

The core contract is simple:

1. Wren gathers or refreshes facts.
2. The Reasoner evaluates a validated atom.
3. The Reasoner returns `OK`, `UNKNOWN`, or `ERROR` and, when available, a proof.
4. Wren decides what to do. The Reasoner does not execute actions.

## Current verified defaults

- `autonomous_loop=false`
- `autonomy_mode=PLAN_ONLY`
- `reasoning_mode=ADVISORY`
- focused Reasoner/bridge tests: 44 passed, 2 skipped

## Pages

- [[Architecture]] — components and data flow
- [[Safety]] — autonomy limits and operating rules
- [[History]] — project origin and development milestones
- [[Research-Note]] — why Lisp and what this laboratory branch tests

## Source documentation

The canonical, versioned documentation lives in the main repository:

[wren-lisp-reasoner on GitHub](https://github.com/jarohull-ai/wren-lisp-reasoner)

See also `PROJECT_CONTEXT.md`, `REASONER_ARCHITECTURE.md`,
`LIMITATIONS_REASONER.md`, and `TEST_REPORT_REASONER.md`.
