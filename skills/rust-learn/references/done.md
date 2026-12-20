# "done": check, then give the next step

For start or resume, skip to step 2.

## 1. Check the finished step
Run the step's check yourself when it's read-only (boundaries.md). Otherwise ask the owner to paste the output.

| Step kind | Quick check |
|---|---|
| Typed Rust | Read the file for the step's one idea, then the step's `cargo test --test <file> <name>` |
| `cargo add` | The crate is in `Cargo.toml` and `Cargo.lock` changed |
| `laravel make:*` | The files it creates exist at the expected paths |
| Route | `laravel route:list` shows it |
| Migration | Owner pastes `laravel migrate` output; read the migration |
| Page in the browser | Owner says what they saw, or paste the response from a GET |

Passes: one line saying what now works ("`GET /posts` now lists posts"). Fails: what you saw in one or two lines and the cause in plain words; don't give the next step. A compiler error goes through teach.md#compiler-errors.

## 2. Give the next step
Read only that step's section of `GUIDE.md` (`grep -n "^## Step" GUIDE.md`, then that range). Give:
- "Step N of M: <title>" and its Goal.
- "Type the code in `learn/NN-slug/GUIDE.md`, step N." Don't paste the code unless asked.
- The opener with its new idea, by its technical term and plain meaning, and the "In short" line. A first-seen Rust idea also links its cheat-sheet heading.
- Run, and You should see.
- The cue: **done** or **check**.

## 3. Update the README
In the project's `learn/README.md` "Where you are now": lesson, step, what's verified (with the command), next action.

No steps left: say **ship it**.
