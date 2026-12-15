---
name: receiving-code-review
description: "Work through review feedback with technical rigour rather than agreement. Use when review comments arrive, when asked to apply reviewer suggestions, or when feedback seems wrong — verify each finding before implementing it."
---

# Receiving Code Review

Review feedback is a claim, not an instruction. Treat it the way you would
treat any claim: check it against the code, then either implement it or explain
why it does not hold.

The failure mode this prevents runs both ways. **Performative agreement** —
"Good catch! Fixed." — ships changes that were never understood, and sometimes
implements findings that are simply wrong. **Defensive dismissal** — "that's
intentional" — discards real defects because the review felt like criticism.

## Verify before implementing

For each finding:

1. **Locate the claim in the code.** Read the lines the reviewer cites. Does
   the code do what they say it does?
2. **Construct the failure.** If the finding says "X breaks when Y", establish
   whether that path is reachable. A finding with an unreachable failure is not
   a defect.
3. **Decide**: implement, or refute with evidence.

Do not implement a finding you could not reproduce or explain. "The reviewer
said so" is not a reason — and if the suggested change is wrong, applying it
makes the code worse while looking responsive.

## When a finding is wrong

Say so plainly, with the evidence, in the same place the finding was raised.
Reviewers are working from a diff and often lack context you hold: the plan,
the earlier task, the reason a shape was chosen. Give them that context.

> **Refuting is a first-class outcome.** A reviewer whose incorrect finding is
> argued down has done their job — they found a place where the reasoning was
> not obvious. The cost is in silently implementing it anyway.

Worked example: a reviewer reported that a flag was "always false in this
codebase". The implementer checked the expression, found it evaluated to
`true`, and registered it as "not a behavioural divergence" instead of copying
the wrong description into the source. The refutation was correct, and the
reviewer's next pass confirmed it and cited stronger evidence for the adjacent
finding that *did* hold.

## When a finding is right, but the fix is not

Separate the two. Accept the defect, push back on the remedy — especially when
the remedy contradicts a constraint the reviewer cannot see (a plan decision, a
compatibility requirement, an upstream contract). Implement the smallest change
that addresses the defect without violating the constraint, and say what you
kept and why.

## Findings that conflict with the plan

If review says to change something the plan mandates, that is a decision for
the plan's owner, not something to resolve by picking the reviewer. Stop and
surface both: the finding, the plan text that mandates the current shape, and
what you would do under each. An unescalated conflict gets resolved silently,
which is how a plan's intent leaks away one "good catch" at a time.

## Speed

Review loops are expensive in wall-clock and context. Two habits keep them
short:

- **Batch the response.** Answer all findings in one pass rather than one
  exchange per finding.
- **Distinguish severity in your reply.** Which findings change behaviour, which
  are comments, which are stylistic. A reviewer who knows that three of five
  findings are comment-level can approve the code immediately.

## Anti-patterns

- **Performative agreement**: "Absolutely right, fixing now" before checking.
  The reviewer learns nothing about whether their finding was sound.
- **Silent implementation of a wrong finding**: burns a round trip when the
  next review catches the regression, and obscures who decided what.
- **Blanket deference**: treating review as authority. The reviewer saw the
  diff; you saw the whole task.
- **Grudging compliance**: implementing under protest without saying so. If you
  disagree, say it; if you agree, say why.
