---
name: architect
description: "Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for /architect, 'architect this', 'design this', or non-trivial work where jumping to code would lock in the wrong shape."
---

# Architect

Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

Write down each requirement with its measurable target and the target's source, per the **requirements-come-from-the-domain** principle skill. Speed against the alternative is one, per **favour-performance**. A shape that copies another project's design names the assumption that design rests on and shows each requirement holds under it, per **compare-external-designs**. Start each collection as an array, per **prefer-arrays**, and state invariants as assertions, per **assert-internal-correctness**. A shape that misses a requirement is not viable, so its miss is never a tradeoff. One measured miss caused by an assumption the design rests on is enough to redesign, per **requirements-are-not-trade-offs**.

For a large or contested design, run the **arena** skill instead of sketching alone.
