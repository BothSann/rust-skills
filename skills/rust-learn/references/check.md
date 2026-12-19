# "check" and "check and fix"

## Review
1. Read the owner's changes: `git diff`, plus `git status --short` for new files.
2. Run the read-only checks from boundaries.md: `cargo check`, `cargo clippy` (App: `--all-targets`), `cargo fmt --check`, and the lesson's tests (App: only under the test database rule).
3. Compare in order: ticket criteria, then the project's `AGENTS.md` and `.agents/skills/*` rules (App), then the checklist below. The answer key is a guide, not the only right answer.
4. Report **Works**, **Breaks**, then **Style**, with `file:line` and why. Say what you ran and what you didn't. Change nothing.

A Breaks finding needs a failing test, a criterion, a compiler or clippy error, or a project rule. A Style finding without a rule or clippy lint is optional.

## Check and fix
Fix confirmed problems within scope. Leave optional style changes to the owner unless requested. Show a `File:line | Was | Now | Why` table, then rerun the checks.

## Rust checklist
Review the changed code against all eight sections of [Rust engineering decisions](rust-quality.md). Report only relevant findings. For each, point to a specific input, caller or operation, explain the consequence and give the smallest useful change.

| Area | Review question |
|---|---|
| Idiomatic Rust | Do the types, branches and iteration express the intended cases? |
| Clean code | Can the reader identify the rule, units and side effects from the names and structure? |
| Error handling | Can valid absence, bad input and operational failure be distinguished where needed? |
| Ownership and borrowing | Who needs the value next, and does a move, borrow or copy meet that need? |
| Performance | What work repeats as input grows, and what evidence supports the claim? |
| Architecture | Does the rule live with the code responsible for enforcing it? |
| Public API design | Can an external caller use the documented interface without relying on implementation details? Would existing calls still compile and behave as promised? |
| Async Rust | What can block, what survives cancellation, who observes task errors, and can a lock prevent progress? |

## App checklist
| Area | Check |
|---|---|
| Handlers | Standard actions only (`index`, `show`, `create`, `store`, `edit`, `update`, `destroy`); lean; no business rules inline that belong on the model |
| Models | Model, its factory and its policy live in the same file |
| Input | Typed `Valid<T>` bodies, never reading raw JSON by hand |
| Auth | Author-only actions go through the policy, not an inline `if` |
| Tests | HTTP feature tests through `app.get` / `app.post`; no tests of framework behaviour |
| Comments | Only a non-obvious why |
