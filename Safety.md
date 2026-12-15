# Safety and autonomy

## Important warning

This project is not a full sandbox and is not production-safe for unrestricted
autonomy. If stronger autonomy is enabled, model-generated actions may modify
or delete files. Use an isolated clone or disposable test directory, make a
backup, inspect plans and journal entries, and keep a tested stop/rollback path.

## Current boundary

The verified baseline uses:

- `autonomous_loop=false`
- `autonomy_mode=PLAN_ONLY`
- `reasoning_mode=ADVISORY`

`PLAN_ONLY` and the deterministic gates reduce exposure; they do not prove
that future autonomous execution is safe. The Reasoner never grants
permission by itself. In particular, `UNKNOWN` means “insufficient proof”,
not “allowed”.

## Trust model

Treat live filesystem checks and deterministic Reasoner output as ground truth.
Treat model text as an explanation, never as proof of system state.
