---
name: principle-budget-verification
description: "Apply when you plan, delegate, or run tests, reviews, benchmarks, or re-measurements, and whenever a check takes longer than the change it checks. Run each check once per commit, by one owner, at the smallest size that decides, and give the test suite a time budget."
user-invocable: false
---

# Budget Verification

Checks spend the same hours as the work they check. A check proves something once per commit. A second run on the same commit, or a full-size run where a small one decides, delays the work and proves nothing new.

**Failure mode:** A long program splits into units, each with an author, a reviewer and a fix round, and a lead who lands it. Each role runs the whole suite on the same commit to be safe. The slowest cases run in every configuration, and the agents queue for the one machine that runs them. Most of the agents' time goes to running or waiting on checks, and almost none to editing code. The commit that lands is still not the one the gate passed, and one new design lands with no review.

**Pattern:**
- **One owner per check, once per commit.** Before the work starts, write down who runs each check and when. The author runs the cases the change reaches. The integrator runs the whole suite once, on the exact commit that lands. Record each result with its commit hash, and reuse it for that hash. After a later commit, rerun only the checks it can reach.
- **A review reads and probes.** A reviewer reads the diff and runs the probes that test its own findings. It reruns no suite whose result exists for that hash. A fix round's check is the finding's own reproduction. A new full review is for a new design.
- **Run the smallest check that decides.** While working, run the one test that exercises the change. Run a randomized or repeated check at the fewest seeds, inputs and repeats that can change the decision. A rejected design gets only the run that rejects it. Measure a design in full only when you keep it.
- **Give the suite a time budget.** Before the suite grows, split it into a fast tier and a full tier. The fast tier reaches every code path at the smallest sizes and runs in every configuration. The full tier holds the slow and large cases and runs once, in the configuration whose results they check. Cache expensive reference results under a hash of their inputs. Give each test file a time budget that a script enforces. When a check costs more than the change it checks, make the check cheaper before you run it again.
- **Time on a quiet machine, once.** A wall-clock bar fails at random beside other work. Keep timed checks out of the runs that share the machine, and run them once, at the integration point, with the machine to themselves.
- **Spend the saved time on coverage.** List each new design and the review or test that reached it. A design that no check reached needs a check more than a passed check needs a rerun.
