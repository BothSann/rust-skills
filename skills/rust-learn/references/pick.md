# Pick the next lesson

1. Find the track (SKILL.md). Read that project's `learn/README.md` and the ticket statuses: `grep -h "^status:\|^id:" learn/*/TICKET.md`.
2. An in-progress lesson is always first: offer to resume it.
3. Otherwise offer the next lesson from the track's list below, marked **next**, plus up to two alternatives (a skipped lesson, or the matching lesson from the other track). Name the Rust idea each teaches. Wait for the choice.
4. Write only `learn/NN-slug/TICKET.md` (template below). End: "Read the ticket, change anything, then say **write the lesson**."

The lists are a default order, not a cage. The owner may reorder, skip, or ask for a lesson not listed; keep one new idea per lesson.

## Rust track (plain Rust)
| NN | Slug | New Rust idea | Practice |
|---|---|---|---|
| 00 | setup | `cargo new`, `cargo test`, modules per file | owner runs `cargo new --lib rust-basics` (a library, so `tests/` can use it), adds `learn/` to `.gitignore` |
| 01 | variables | `let`, `mut`, shadowing, number and `bool` types | temperature converter |
| 02 | functions | functions, expressions vs statements, no `return` at the end | word-length helpers |
| 03 | structs | `struct`, `impl`, methods, `&self` | a `Post` with `summary()` |
| 04 | enums | `enum`, `match`, data inside variants | post `Status`: Draft / Published |
| 05 | option-result | `Option`, `Result`, `?`, `unwrap` traps | parse a slug, find a post |
| 06 | ownership | move, borrow `&`, `&mut`, clone | why the compiler says "value moved" |
| 07 | collections | `String` vs `&str`, `Vec`, `HashMap`, iterators, closures | count tags, filter published |
| 08 | traits | `trait`, `impl Trait for`, `#[derive(Debug, Clone, PartialEq)]` | `Summary` trait on posts |
| 09 | modules | `mod`, `use`, `pub`, files as modules | split posts into a module |
| 10 | async | `async fn`, `.await`, why the framework is async | fake "load post" with `tokio` |
| 11 | public_api | Public interface conventions | expose a PostTitle getter and consuming conversion, test as an external caller |
| 12 | concurrency | Concurrent polling | join independent post and tag loads using a barrier to prove overlap |
| 13 | cancellation | Dropping a future | race a pending request against shutdown and verify cleanup |
| 14 | blocking | Blocking work on a separate thread | run a synchronous parser with spawn_blocking and observe its result |
| 15 | shared_state | Lock scope | update a view count from two tasks and release the guard before notifying |

Rust-track files: `src/lNN_slug.rs`, declared in `src/lib.rs` with `pub mod lNN_slug;`. Tests in `tests/lNN_slug.rs`, written by the agent. Check: `cargo test --test lNN_slug`.
Later, on request only: lifetimes, generics in depth, `Box`/`Rc`, error enums with `thiserror`.

## App track (Laravel for Rust blog)
| NN | Slug | Feature | New Rust idea | Matching Rust lesson |
|---|---|---|---|---|
| 00 | test-database | `.env.testing` on `lararust_test`, `git init` | none (safety first) | 00 |
| 01 | hello-route | `GET /hello` returns text | `fn`, `mod`, `use`, `async fn` | 02, 09 |
| 02 | post-model | posts migration + `Post` model + factory | `struct`, `#[derive]`, `Option` | 03 |
| 03 | posts-index | list posts | `Result`, `?`, `.await`, `Vec` | 05, 07 |
| 04 | posts-show | one post or 404 | `match`, `Option` → not found | 04, 05 |
| 05 | posts-store | create + store with validation | `serde`, traits, `Valid<T>` | 08 |
| 06 | posts-update | edit + update | `&` vs `&mut`, borrowing | 06 |
| 07 | posts-destroy | delete | ownership recap | 06 |
| 08 | post-author | posts belong to a user (Author) | relationships | 07 |
| 09 | author-only | only the Author may edit or delete | `#[policy]`, `impl` | 08 |

Suggest, never block: when a lesson's "Matching Rust lesson" isn't done in the Rust home, say once: "Uses `<idea>`. Want Rust lesson NN first (~20 min)?" Then continue either way.
App lesson 00 is the one hard prerequisite (boundaries.md, test database rule).

## TICKET.md
```markdown
---
id: R-NN | A-NN
status: proposed
kind: rust | app
---
# Ticket <id>: <small task>

## Story
<App: As <actor>, I want <behavior>, so that <reason>.  Rust: What you'll be able to write after this.>

## New idea
<The one Rust idea, and the one framework idea for App lessons.>

## Scope
In: <one slice>. Out: <next slice>.

## Acceptance criteria
1. <Observable outcome with real values, e.g. `GET /posts/999` → 404.>
2. <Named tests pass: `cargo test <name>`.>
3. Gates pass.

## Decisions
| Question | Proposal | Why |
|---|---|---|
```
Statuses: proposed, in-progress, done, dropped.
