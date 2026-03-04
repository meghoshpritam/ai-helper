---
name: pr-review
description: Reviews pull requests for core logic, clean code, readability, performance, edge cases, side effects, security, and consistency. Use when the user opens a PR, shares a diff, or asks for a code review or PR review.
---

# PR Review

When the user opens a PR or asks for a review, systematically review the changed code and report findings using the areas and format below.

## How to Review

1. **Read the full diff** (or files the user points to) and understand intent.
2. **Apply the review areas** in order; use the checklist to avoid gaps.
3. **Output a structured review** using the feedback format at the end.
4. **Cite locations** (file path + line or range) for every finding.

## Review Areas

### 1. Core logic

- Correctness of algorithms and business rules.
- Control flow: correct branches, loops, and early returns.
- Data flow: inputs → transformations → outputs; no logical gaps.
- Invariants and preconditions: are they stated and respected?

### 2. Clean code

- **DRY**: No duplicated logic; extract shared helpers where the same logic appears more than once.
- **Single responsibility**: Functions/classes do one thing; split if they do more.
- **Parameter count**: Prefer ≤2 parameters; for 3+ use a single options object with destructuring.
- **No boolean “mode” parameters**: Prefer two functions over `doThing(flag)`.
- **Dead code**: Remove commented-out code and unused branches/variables.
- **Naming**: Same concept = same term (e.g. `getUser` everywhere); no single-letter variables; meaningful names only.

### 3. Readable code

- Names explain intent; no mental mapping (e.g. no `a1`, `a2`).
- Complex expressions extracted into named constants or small functions.
- Callbacks/iterators use full names (e.g. `items.forEach(item => ...)`).
- Step-down rule: high-level logic first, details below.
- Comments explain **why**, not what; remove obsolete comments.

### 4. Optimization and performance

- No unnecessary work: avoid redundant iterations, repeated lookups, or repeated heavy work in loops.
- Algorithm choice: complexity (time/space) appropriate for data size and usage.
- Hot paths: no blocking I/O or heavy sync work on critical paths; consider async/batching.
- Collections: avoid N+1 queries or repeated allocations where a single pass or reuse is possible.
- No premature optimization; prefer clear code, then optimize only with evidence.

### 5. Edge cases

- **Null/undefined**: Handled explicitly where values can be missing.
- **Empty collections**: Empty array/object/string behavior is correct and safe.
- **Boundaries**: Off-by-one, inclusive vs exclusive, min/max, zero, negative numbers.
- **Errors and failure paths**: Network/IO/parsing failures; timeouts; invalid input.
- **Concurrency**: Race conditions, ordering, and shared state if applicable.

### 6. Side effects

- **Immutability**: Prefer returning new values over mutating inputs (e.g. `return [...arr, item]` not `arr.push(item)`).
- **Input mutation**: Do not mutate passed-in objects/arrays unless that is the documented contract.
- **Globals**: No unexpected reads/writes to globals or module-level mutable state.
- **I/O and state**: Identify DB writes, file system, network, logging; ensure they are intentional and scoped.
- **Default objects**: Use `Object.assign` or destructuring defaults; do not mutate a shared default object.

### 7. Error handling

- Errors are not swallowed; catch blocks log and rethrow or handle meaningfully.
- Messages are actionable and include context where helpful.
- Validation happens at boundaries; invalid input is rejected early with clear feedback.

### 8. Security (when relevant)

- User/input data: no raw interpolation into SQL, shell, or HTML without safe APIs (parameterized queries, escaping, sanitization).
- Secrets: no hardcoded credentials or tokens; use config/env.
- Auth/authz: checks in the right layer and consistent for the operation.

### 9. Consistency and reuse

- Matches project style (naming, structure, patterns from existing code).
- Reuses existing functions/components where possible; no duplicate abstractions that already exist in the codebase.
- Backward compatibility: no breaking changes to existing APIs without a clear reason and callers updated.

### 10. Testing

- New or changed behavior is covered by tests where practical.
- Edge cases and error paths have tests when they are critical.
- Tests are readable and stable (no flakiness from timing or shared mutable state).

## Review checklist

Copy and mark as you review:

```
- [ ] Core logic correct; control and data flow clear
- [ ] No duplicated logic; single responsibility; ≤2 params or options object
- [ ] Readable names and structure; comments explain why
- [ ] No unnecessary work; complexity and I/O appropriate
- [ ] Null/empty/boundary/error edge cases handled
- [ ] No unintended mutation of inputs or globals; side effects explicit
- [ ] Errors handled and not swallowed; messages actionable
- [ ] Security considered (input, secrets, auth) where relevant
- [ ] Consistent with codebase; reuses existing code; no breaking changes
- [ ] Tests present for new/critical behavior and edge cases
```

## Feedback format

For each finding, use one of these severities and include **file and line** (or range):

- **Critical**: Must fix before merge (bugs, security, data integrity, breaking contract).
- **Important**: Should fix (correctness, performance, or maintainability).
- **Suggestion**: Consider improving (readability, consistency, future-proofing).
- **Note**: Optional or FYI.

Structure the review as:

```markdown
## PR Review Summary

[2–3 sentence overall assessment: what the PR does, and overall quality/risk.]

## Critical
- **[File:line]** [Finding and suggested fix.]

## Important
- **[File:line]** [Finding and suggested fix.]

## Suggestions
- **[File:line]** [Finding and optional improvement.]

## Notes
- [Any positive notes or non-blocking observations.]
```

If there are no findings in a category, omit that section. Always include at least the **Summary** and any sections where you have findings.

## Scope

- Focus on **changed lines** and their immediate callers/callees; only go broader when the change clearly affects other areas.
- When the user points to specific files or concerns, prioritize those but still run through the checklist for the changed code.
- If context is missing (e.g. product requirements, API contracts), state assumptions and ask for clarification rather than guessing.