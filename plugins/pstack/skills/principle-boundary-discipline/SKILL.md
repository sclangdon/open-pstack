---
name: principle-boundary-discipline
description: "Apply when wiring validation, error handling, or framework adapters. Concentrate guards at system boundaries (CLI, config, network, external APIs); assert internal invariants instead of re-validating them, and keep business logic in pure functions."
user-invocable: false
---

# Boundary Discipline

Validate, narrow types, and handle errors where data crosses a system boundary (CLI args, config files, external APIs, network). Inside, never validate or handle bad data again. Assert it, per [Assert Internal Correctness](../principle-assert-internal-correctness/SKILL.md): no re-validation, and no nil check that handles a bad value the boundary already rejected. An assertion that stops the program is not such a check. Parse raw data into domain types at the boundary, and keep transport and framework types out of the public surface. Business logic lives in pure functions with no framework dependencies. The shell that calls them is thin.

Two tests. Is this data crossing a boundary right now? If not, the validation is redundant, so assert it instead. Can this be a pure function the shell just calls? If yes, extract it.
