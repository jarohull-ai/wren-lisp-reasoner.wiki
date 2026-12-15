# Research note — why Lisp?

This branch is a laboratory extension of Wren: a proof of concept and proof
of work for a separate symbolic reasoning layer.

## The research question

Can an agent become more explicit, inspectable, and controllable if its model
is used for proposals while a deterministic Lisp-based layer handles facts,
rules, queries, and proof traces?

Lisp is not intended to replace the language model. The model proposes,
the Reasoner evaluates explicit symbolic material, and Wren remains
responsible for the final decision.

## Why Lisp is worth testing

- Code and data share the same simple S-expression structure.
- Rules are compact, explicit, and inspectable.
- Reasoning can be deterministic and replayable.
- Proof traces can show which facts and rules supported a result.
- Lisp systems can redefine selected rules or procedures while running.

That last property makes it possible to study controlled evolution of an
agent's logical layer without changing model weights or rebuilding the whole
host.

## Scope and limits

This is laboratory work: a proof of concept, not a finished AGI system and
not unrestricted self-modifying autonomy. In the current experiment,
evolution must remain bounded by validation, tests, versioned history,
rollback, and Wren's safety gates. The host should remain stable; only
explicitly selected logical material may evolve.

The purpose of the branch is to test the idea honestly, record what works,
and expose the limits before considering broader integration.
