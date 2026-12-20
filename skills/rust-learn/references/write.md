# Write a proven lesson

Build the full answer in a separate workspace, prove it, then write the guide from the tested code.

## 1. Prepare
1. Read the ticket (status proposed). Confirm open decisions; keep answers already given.
2. App track: read the installed docs for every API the lesson uses (`docs-path.sh`, then the guide from the `writing-laravel-rust-apps` table) and sibling files in the layers you'll touch. Rust track: nothing to read beyond the ticket.
3. Record `git status --short` and `git rev-parse HEAD` in the owner's project.

## 2. Answer key workspace
**Rust track.** A throwaway crate, never the owner's: `cargo new --lib "$TMPDIR/rust-learn-ref"` (reuse if present). Copy in the owner's `src/lib.rs` and earlier lesson files so `mod` lines match.

**App track.** A git worktree at `refPath` (default sibling `<project>-ref`):
```text
git worktree add --detach <refPath> HEAD
```
Reuse it if it exists: `git -C <refPath> checkout --detach <owner HEAD>`, then copy in needed uncommitted changes. Never copy `.env`.
1. Write `<refPath>/.env` and `<refPath>/.env.testing` from the owner's `.env` without printing it, replacing only the database name in `DATABASE_URL` with `refTestDatabase`. Create that database once (`createdb <refTestDatabase>`; it's the agent's own, not the owner's).
2. Print just the database names of the ref `.env.testing` and the owner's `.env` and confirm they differ before any test.
3. `.cargo/config.toml` shares the `build-dir`, so the worktree build reuses compiled crates. Run `npm install` in the worktree only if the lesson touches `.tsx`.

## 3. Build and prove
Before finalizing the answer key, review all eight areas in rust-quality.md. Trace a caller through the solution, including any failure path. In the guide, explain one relevant choice at the step that introduces it. Use a concrete consequence, such as whether the caller can reuse a value. Keep tests focused on observable requirements.

1. Run the existing tests first; record baseline failures.
2. Write the solution at the same paths the guide will use, with the same `laravel make:*` commands the guide teaches. Read what each generator created.
3. Write the tests, one per acceptance criterion and each refusal. App: HTTP feature tests in `tests/<resource>.rs` per `testing-laravel-rust-apps`. Rust: `tests/lNN_slug.rs` with `use rust_basics::lNN_slug::*;` and tests named `<what>`.
4. **Tests must compile when they land.** Rust doesn't compile half a test crate, so a test naming a missing type breaks every `cargo test`. Rust track: step 1 of the guide has the owner type every signature with a `todo!()` body (this compiles; the tests fail red), and each later step fills one body. App track: copy a test file in at the step that creates the types it names (say so in that step), or use only HTTP calls until then. Check each step by test name: `cargo test --test <file> <name>`.
5. Run every gate. A newly failing old test gets fixed, not hidden.

## 4. Write the docs in `learn/NN-slug/`
1. `GUIDE.md` and the lesson README from [templates.md](templates.md). Guide code is copied from tested files.
2. First-seen Rust ideas go into the cheat sheet in the Rust home, `<rustHome>/learn/rust-concepts.md` (format in teach.md). Check headings first with `grep "^## "`.
3. Read the finished guide against teach.md#technical-terms: every concept in the code has its term named at first use, and listed under "Key terms" in the lesson README.
4. More than 8 steps: split the ticket. Never cut teaching to fit.

## 5. Start the lesson
1. Copy the lesson's test files into the owner's project now, or at the step named in the guide (see 3.4). Never overwrite a changed file; show a diff.
2. Set the ticket to in-progress. Update the project's `learn/README.md`.
3. Reply: ticket path, what was proven (tests, gates, baseline), anything not proven, then step 1 per done.md. Say a fresh session saves tokens, and the cue is **start**.
