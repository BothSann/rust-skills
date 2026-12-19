# Rust skills

Agent skills for learning Rust by typing real code, alone or with the [Laravel for Rust](https://crates.io/crates/laravel-rust) framework. Built for Claude Code and other agents that read `SKILL.md` files.

## Skills

| Skill | Use it to |
|---|---|
| `rust-learn` | Learn plain Rust in small exercises, or build a Laravel for Rust blog lesson by lesson, with an agent that teaches, reviews, and proves every lesson first |

## Install

```bash
npx skills add BothSann/rust-skills
```

Needs Rust (`cargo`) and Git. The app track also needs a Laravel for Rust project and PostgreSQL.

## Two tracks

| Track | Where | Lessons |
|---|---|---|
| **Rust**: plain Rust, no framework | a small `rust-basics` library crate | setup plus 15 lessons, from `let` to shared state in async Rust |
| **App**: Laravel for Rust | your Laravel for Rust project | 10, from a test database to author-only edits, 30 to 60 minutes each |

Rust ideas are taught just in time: each app lesson teaches the one Rust idea it needs, and suggests the matching Rust lesson without making you do it first. Both tracks add to one cheat sheet, `learn/rust-concepts.md`.

## How a lesson works

1. **"rust lesson" / "blog lesson" / "what next".** The agent offers the next lesson and writes a ticket.
2. **"write the lesson".** The agent builds the full answer in a separate workspace (a throwaway crate, or a Git worktree with its own test database), proves the tests pass, then writes the guide.
3. **You type.** One idea per step, each line explained, then one command that checks it. Rust lessons start with `todo!()` placeholders: every test is red, and each step turns one green.
4. **"ship it".** You run the gates and make one local commit.

| You say | The agent |
|---|---|
| `done` | Checks the step, then gives the next one |
| `check` | Reviews your code without changing it |
| `check and fix` | Reviews, fixes what it found, and shows what changed |
| `you write it: <item>` | Writes that one item and explains it |
| `explain <idea>` | Explains one idea with your project's names |

Paste a compiler error any time: you get the cause in one plain sentence, the smallest fix, and a check. No hint game.

## Rules it keeps

- You type all Rust and run every command that changes state. The agent writes the tests and, on the app track, the React pages.
- On the app track, no `cargo test` until a `.env.testing` points at a separate test database, because the test setup wipes the database it connects to.
- Framework facts come only from the installed `laravel-rust` docs, never guessed from Laravel PHP.

## License

MIT
