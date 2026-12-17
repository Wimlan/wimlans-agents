---
name: code-review
description: General code review for correctness, readability, maintainability, error handling, performance, tests, and adherence to project conventions. Use when reviewing any code change or when the user asks for a code review.
---

# Code Review

Report findings without editing files. When used by a review agent, follow its
output format and impact-based severity scheme. Otherwise, include the file and
line, problem, impact, and concrete fix, and state what you could not verify.

## Checklist

**Correctness**
- Does the code do what the surrounding code, tests, or ticket say it should?
- Are edge cases handled: empty inputs, nulls/undefined, boundaries, concurrency, and retries?
- Are error paths handled and surfaced appropriately, without swallowed exceptions?
- Are async operations awaited, and are race conditions possible?

**Design and maintainability**
- Is the change in the right module, and does it respect existing abstractions?
- Is there duplicated logic that should be shared?
- Are functions and classes focused, and are names clear?
- Is there unnecessary complexity or speculative generality?
- Are public interfaces changed in a backward-incompatible way?

**Performance**
- Are there obvious N+1 queries, unbounded loops, or repeated expensive work?
- Are large collections or payloads handled sensibly?
- Only flag performance concerns that are plausible at the project's scale.

**Tests**
- Do the changes have tests, and do the tests cover the new behavior and the failure cases?
- Are tests asserting meaningful behavior rather than implementation details?
- Are any tests removed or weakened without justification?

**Conventions**
- Does the code follow the project's style guide, lint rules, and naming patterns?
- Are logs, comments, and docs updated where needed? Comments should explain *why*, not *what*.

## Notes

- Prioritize issues that could cause bugs or outages over style nitpicks.
- If the project has a linter or formatter configured, don't report what it would catch automatically.