---
name: harden
description: >-
  Harden an existing project, subsystem or workflow against real-world failures.
  Use for /harden, broad reliability reviews and production readiness checks.
  Rank risks from evidence and verify fixes in small batches.
  Prefer a narrower workflow for a single reported bug, a diff review or purely visual polish.
license: MIT
---

# Harden

Find where the project could fail its users and protect the expected behaviour with reproducible checks.

## Choose the scope

- `/harden [target]` reviews the requested area, reports findings, then makes and verifies scoped, reversible local fixes.
- `/harden audit [target]`, review requests and questions about readiness are read-only.
  Report findings and proposed tests in chat without editing the project.
- For a follow-up such as `/harden fix 2 and 3`, recheck those findings against the current code and limit changes to that selection.

Honour the user's wording over these defaults.
With no target, start from the project's critical workflows, including unchanged code.
For a large project, prioritise paths where failure loses work, corrupts state, interrupts common tasks or makes recovery difficult.
State which areas you sampled and which remain unverified.

## Establish the baseline

Read project instructions, relevant contracts, tests and run commands.
Check for existing local changes and preserve them.
Use history or incident reports when available to guide attention.
Run relevant checks early enough to distinguish prior failures and flakiness from regressions.
Use disposable data and isolated local services for failure scenarios.
If a check would affect real users, production or external state, use a local substitute or report the gap unless explicitly authorised.

## Trace likely failures

Follow each selected workflow from its entry point through state changes and side effects to the outcome a caller or user observes.
Name what must remain true, then test where that guarantee could break.
For example, if a save succeeds but its acknowledgement is lost, what does retrying do to the stored data?

Consider the following questions where they apply.

| Area | What to check |
| --- | --- |
| Correctness | Do empty, boundary and unexpected inputs, stale state or interrupted actions violate the documented or tested contract? |
| Reliability and recovery | When a dependency fails, a request times out or a user cancels, does work stop and can the user recover safely? |
| Data integrity and concurrency | What persists after overlapping writes, duplicate requests, out-of-order results or a restart between steps? |
| Performance and resources | How do latency, work and resource use grow with realistic workloads? |
| Maintainability | Do duplicated rules disagree, or does unclear ownership of state contribute to a concrete failure? |
| Regression coverage | Would a test through a public interface catch the observed failure and protect the normal path? |
| Operations | Can the project start with documented settings, signal failures clearly and recover from interrupted upgrades or failed releases? |

## Report before editing

Rank findings by impact, likelihood and difficulty of recovery.
Group symptoms with a common cause and use stable numbers for follow-up.
For each finding, give the trigger, consequence, evidence with a code location or reproduction, and the smallest useful fix and verification.
Distinguish reproduced failures from conclusions supported by a code path and from hypotheses that still need a check.
Keep unconfirmed concerns separate and avoid speculative fixes.
If no material issues surface, report what passed and what remains uncertain.

In audit mode, stop here.
Otherwise share the ranked findings as a progress update and proceed within the authorised scope.
Ask before destructive, irreversible, production, externally visible or materially costly actions if permission is missing.
Continue with independent safe work.

## Fix and verify

Work on one failure mechanism at a time, highest impact first.
Reproduce user-visible failures end to end where practical.
If that is impractical, explain why and exercise the closest reliable boundary.
Capture a failing regression check before changing behaviour, or record a repeatable measurement for performance work.
Use controlled ordering for races and timeouts so the check does not depend on luck.

Fix the cause while preserving unrelated behaviour and public contracts.
Rerun the original reproduction, the normal path and relevant neighbouring tests after each batch.
Investigate unexpected failures before layering further changes on the same code.
Run the appropriate wider project checks at the end.

Summarise which findings were fixed, the evidence each fix worked, outstanding risks and any pre-existing or unverified checks.
When manual verification remains, include exact start commands, steps and expected results.
