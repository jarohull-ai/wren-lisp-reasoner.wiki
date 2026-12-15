# Architecture

## Layers

- **Wren** — host process, UI, memory, tools, permissions, and final decisions.
- **Snapshot** — selected runtime facts, refreshed from real filesystem state.
- **Reasoner** — deterministic facts, rules, atom evaluation, and proof traces.
- **Advisory adapter** — validates requests, calls the Reasoner, classifies
  coverage, and records evidence in the journal.

## Data flow

`runtime state → snapshot → validated S-expression → Reasoner → status/proof → Wren decision`

`OK` means the atom is supported by the snapshot and rules. `UNKNOWN` means
there is not enough evidence. `ERROR` means a technical or protocol failure.
These statuses are not interchangeable.

## Lisp role

Lisp is used as a compact representation for facts, rules, atoms, and proof
records. The current project uses S-expressions; it does not claim that all of
Wren is written in Lisp.

## Main integration points

- `tools/reasoner_client.py` — plugin client
- `tools/reasoner_advisory.py` — advisory interpretation
- `tools/reasoner_snapshot.py` — runtime snapshot generation
- `tools/qt_bridge.py` — `/reason`, `/prove`, `/reason-refresh`
- `tools/autonomous_loop.py` — loop and safety-gate integration
