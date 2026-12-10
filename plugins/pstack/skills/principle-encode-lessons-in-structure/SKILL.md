---
name: principle-encode-lessons-in-structure
description: "Apply when you catch yourself writing the same instruction a second time, or notice a recurring correction. Encode the rule as a lint, metadata flag, runtime check, or script instead of more text."
user-invocable: false
---

# Encode Lessons in Structure

If the lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure mode.

**Corollary:** If the fix is structural, only use the structural fix. The instruction is the symptom.

**Bound the cost, not the command.** A rule that bans one costly action moves the cost to the next one. Ban the full test suite, and agents run the next slowest check in its place, so the time spent on checks does not fall. Cap the resource the lesson is about, such as wall time per round or runs per commit, and make a script enforce the cap.
