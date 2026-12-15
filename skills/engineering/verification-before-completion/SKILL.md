---
name: verification-before-completion
description: "Verify work before claiming it is complete, fixed, or passing. Use when about to report success, commit, open a PR, or move to the next task — evidence before assertions."
---

# Verification Before Completion

A claim of "done" is a factual claim about the world. Make it only after running
the command that proves it, in this turn, and reading the full output.

The failure this prevents is not laziness — it is **plausible-sounding status
reports that were never checked**. A report of "tests pass" that came from
inference rather than execution costs more than saying "unverified": the other
party acts on it, and the rework lands later and larger.

## The gate

Before any success claim:

1. **Identify** the command that would prove it.
2. **Run** that command — full, fresh, this turn.
3. **Read** the output: exit code, failure count, the actual lines.
4. **Compare**: does the output support the claim?
5. **Then** state the claim, quoting the evidence.

Skipping a step turns a status report into a guess.

## What each claim requires

| Claim | Requires | Not sufficient |
|---|---|---|
| Tests pass | Test output: 0 failures | A previous run; "should pass" |
| Build succeeds | Build command exits 0 | Typecheck passing; logs look fine |
| Bug fixed | The original symptom's test now passes | Code changed; cause understood |
| Regression test works | Red → green verified (revert the fix, watch it fail, restore) | The test passes once |
| Linter clean | Linter output: 0 errors | Partial run; extrapolation |
| Requirements met | Line-by-line check against the spec | Tests passing |
| Subagent finished | The diff shows the change | The subagent reported success |

## Red→green, specifically

A test that has only ever passed proves nothing about the bug. To verify a
regression test:

1. Write the test.
2. Run it — **watch it fail**, with the failure you expect (not a typo, not an
   import error).
3. Apply the fix.
4. Run it — watch it pass.

Step 2 is the one that gets skipped, and it is the one that makes the test
worth keeping. A test written after the fix has never been shown to detect
anything.

## Language that signals a skipped step

- "should work now", "probably passes", "seems fixed"
- Satisfaction before verification ("Done!", "All good") — the emotion is
  cheap; the evidence is the deliverable
- "the linter passed" as evidence for compilation
- "the subagent said it succeeded"
- "I ran it earlier" (a different code state)
- Any hedge that would let you retract the claim later

When the output does not support the claim, say what the output actually
showed. An accurate "3 of 5 tests pass, the 2 failures are X and Y" is worth
more than an optimistic summary.

## When verification is impossible

If the command cannot be run — no environment, no credentials, a flaky
external service — say so and name what would be needed. "Unverified because
the staging DB is unreachable" is an honest status. Silence, or a claim
dressed as a summary, is not.

## Scope

Applies to: completion claims, expressions of satisfaction, commit messages,
PR descriptions, task handoffs, and reports about delegated work. Paraphrases
count. So do implications — describing the next step as if the current one
succeeded implies it did.
