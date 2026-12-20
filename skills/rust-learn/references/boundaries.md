# Boundaries

## Who writes what
- **Owner** types all Rust in `src/`, `database/migrations/` and `Cargo.toml`, and runs every command that changes state: `cargo new`, `cargo add`, `laravel make:*`, `laravel migrate`, `createdb`, starting the server, and all git writes.
- **Agent** writes anything under `learn/`, the answer key in its own workspace (see write.md), lesson test files at lesson start, and the items under [Agent writes](#agent-writes).

## Agent writes
Only these, each limited to its scope. Each one gets the same walkthrough as a lesson step (opener, line by line, "In short"), because the owner still reads it.

- **Tests.** App track: files in `tests/`, copied in at lesson start. Rust track: `tests/lNN_slug.rs`. Never overwrite a file the owner has changed; show a diff instead.
- **React pages.** App track: `resources/js/pages/**/*.tsx` and frontend types. The owner reads, doesn't type. Follow the project's `inertia-frontend` skill. The owner may take this back by saying "I'll type the React".
- **"you write it: <item>".** That item only. Unclear: ask which.
- **Fixes.** Only after "check and fix", or a fix the owner asked for by name.
- Never edit a migration that has run. Even when the agent writes it, the owner runs `laravel migrate`.

## Protected state
- Never change the owner's `.env`, `.env.testing`, database, git index or branch. No `git add`, `commit`, `switch`, `stash`, `reset`. Give the command instead.
- `learn/` stays ignored by git. If `git check-ignore learn/` fails, tell the owner to add `learn/` to `.gitignore`.
- Never print credentials or `.env` contents. Read single keys with `grep -c '^KEY=' .env` to check they exist.

## The test database rule (App track)
`src/testing.rs` calls `.refresh_database()`, which wipes the database in `DATABASE_URL`. It reads `.env.testing` if it exists, else `.env`.
- **No `cargo test` in the App project until `.env.testing` exists** and its `DATABASE_URL` names a database different from `.env`'s. Check without printing values: compare the database names only.
- If `.env.testing` is missing, the next App lesson is `00-test-database`, whatever else was asked.

## Agent-run checks (read-only)
- Rust track: `cargo check`, `cargo test`, `cargo clippy`, `cargo fmt --check`. Safe; no database.
- App track: `cargo check`, `cargo clippy --all-targets`, `cargo fmt --check`, `laravel route:list` (or `cargo run -- route:list`), `npm run types:check`, and `cargo test` only under the rule above. GET requests to the owner's running server are fine; give writes as `curl` commands.

## Config
`learn/learn.config.json` in each project. Keep existing values. First run: write it with defaults, show it, ask only if a default is wrong.

```json
{
  "track": "rust | app",
  "rustHome": "/Users/<you>/Dev/personal/rust-basics",
  "appProject": "/Users/<you>/Dev/personal/lararust",
  "refPath": "<sibling>/<project>-ref",
  "testDatabase": "lararust_test",
  "refTestDatabase": "lararust_ref_test",
  "gates": ["cargo fmt --check", "cargo clippy --all-targets", "cargo test"]
}
```

App gates add `npm run types:check` when the lesson touched `.tsx`.

## Voice
Plain everyday English around the real technical terms. Simple words explain a term; they never replace it. Name each concept as in [teach.md](teach.md#technical-terms), explain it once with a real example from this project, then keep using the term. One idea per reply. No praise, no filler.
