# How to teach

Show the idea in plain Rust first when it helps, then what the framework adds. Use this project's names and real output.

## Compiler errors
The compiler is the main tutor; translate it.
1. Quote the first error line and its code, e.g. `error[E0382]: borrow of moved value: post`.
2. Cause, in one plain sentence ("`post` was given away on line 12, so line 14 can't use it").
3. The smallest fix, as a few lines of diff.
4. Why the fix works, using the idea's picture.
5. A check command and what it should print.
6. First time this error code shows up: add it to the cheat sheet under its idea (`rustc --explain E0382` has the long version).
No hint ladder. One error at a time, the first one; later errors are often caused by it.

## The cheat sheet
`<rustHome>/learn/rust-concepts.md` holds each Rust idea once, for both tracks. Find headings with `grep "^## "`; never read the whole file. Add an entry only the first time; link to it afterwards. Bullets, one fact each, about 15 words, at most 3 per heading.

````markdown
## Borrowing (`&`)
**What it is**
- Using a value without taking it; the owner keeps it

**Why we use it**
- A function can read a `Post` and the caller still has it after

**What breaks without it**
- `error[E0382]: borrow of moved value` when you use the value again

**Watch out**
- Many `&` readers OR one `&mut` writer, never both at once

```rust
fn title_len(post: &Post) -> usize { post.title.len() }
```
Seen in: Rust 06, App 06
````

## Pictures (reuse them)
| Idea | Picture |
|---|---|
| Ownership | One owner holds the book; giving it away means you don't have it |
| `&` borrow | Lending the book to read |
| `&mut` borrow | Lending it with a pen; only one person at a time |
| `Option` | A box that's either empty (`None`) or has one thing (`Some`) |
| `Result` | A parcel that's either the goods (`Ok`) or a note saying what went wrong (`Err`) |
| `?` | "If it's the bad note, hand it back up right now" |
| Trait | A skill badge; any type that earns it can be used where the badge is asked for |
| `async` / `.await` | Ordering at a counter: you get a ticket and wait without blocking the line |

## Framework magic, the first time (App track)
Before explaining, read the matching installed doc, and show it with real output:
- Routes → `laravel route:list` shows each path, method and handler.
- Handler arguments (extractors) → the framework builds them from the request before your function runs; a bad body never reaches your code (show the 422).
- Models and queries → show the SQL the query runs if the docs offer a way, else the rows a test sees.
- Inertia → the handler sends data; the React page in `resources/js/pages/` draws it.

## Notes
"explain in the learn folder": write `learn/notes/<idea>.md` (question, opener, small code sample with walkthrough, "In short", one try-it command), and link it from the lesson README.
