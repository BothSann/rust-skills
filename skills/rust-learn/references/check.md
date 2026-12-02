# "check" and "check and fix"

## Review
1. Read the owner's changes: `git diff`, plus `git status --short` for new files.
2. Run the read-only checks from boundaries.md: `cargo check`, `cargo clippy` (App: `--all-targets`), `cargo fmt --check`, and the lesson's tests (App: only under the test database rule).
3. Compare in order: ticket criteria, then the project's `AGENTS.md` and `.agents/skills/*` rules (App), then the checklist below. The answer key is a guide, not the only right answer.
4. Report **Works**, **Breaks**, then **Style**, with `file:line` and why. Say what you ran and what you didn't. Change nothing.

A Breaks finding needs a failing test, a criterion, a compiler or clippy error, or a project rule. A Style finding without a rule or clippy lint is optional.

## Check and fix
Fix only what the review found. Show a `File:line | Was | Now | Why` table, then rerun the checks.

## Rust checklist
| Smell | Better |
|---|---|
| `.unwrap()` / `.expect()` on input, a query, or anything that can fail at runtime | `?`, or `match` with a real error/404 |
| `.clone()` just to silence the borrow checker | borrow `&` and explain why the borrow works |
| `String` parameter that's only read | `&str` |
| `&Vec<T>` parameter | `&[T]` |
| `if let Some(x) = a { x } else { return ... }` | `let Some(x) = a else { return ... };` |
| index loop `for i in 0..v.len()` | `for item in &v` or an iterator |
| `mut` that never changes | drop `mut` (the compiler warns) |
| vague names (`data`, `process`, `handle_it`) | domain names (`post`, `publish`) |

## App checklist
| Area | Check |
|---|---|
| Handlers | Standard actions only (`index`, `show`, `create`, `store`, `edit`, `update`, `destroy`); lean; no business rules inline that belong on the model |
| Models | Model, its factory and its policy live in the same file |
| Input | Typed `Valid<T>` bodies, never reading raw JSON by hand |
| Auth | Author-only actions go through the policy, not an inline `if` |
| Tests | HTTP feature tests through `app.get` / `app.post`; no tests of framework behaviour |
| Comments | Only a non-obvious why |
