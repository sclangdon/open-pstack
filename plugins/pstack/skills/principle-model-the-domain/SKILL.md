---
name: principle-model-the-domain
description: "Apply when writing stateful logic, or when code branches a lot or repeats a shape assumption across files."
user-invocable: false
---

# Model the Domain

Encode the domain in a data structure instead of scattering it across conditionals. The right structure makes invalid states unrepresentable and deletes branches.

Reach for a state machine instead of scattered booleans or phase checks, a typed model instead of loose parameters, and a lookup table or tagged union instead of branching spread across files. Hold any collection in an array. Use a queue, cache, index, map, tree, or graph only where a measurement shows it beats the array, per [Prefer Arrays](../principle-prefer-arrays/SKILL.md).

Do not force it. Keep boring code, per [Be Boring](../principle-be-boring/SKILL.md), when the shape is clear, local, and unlikely to grow, and distrust an abstraction that adds indirection without removing branches or invalid states.

The sign that you skipped this: a feature that grows an if/else chain by one more branch, or a second boolean that must stay in sync with the first.
