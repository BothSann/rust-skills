# Templates

## learn/README.md (one per project)
```markdown
# Learning log: <project>

Track: rust | app
Cheat sheet: <rustHome>/learn/rust-concepts.md

## Lessons
| NN | Lesson | Status |
|---|---|---|

## Where you are now
- Lesson: NN-slug, step N
- Verified: <what passed, with the command>
- Next: <one action>
```

## learn/NN-slug/README.md
```markdown
# Lesson NN: <task>

## Goal
<What works after this lesson.>

## Key terms
| Term | Plain meaning | In this lesson's code |
|---|---|---|

## Steps
| Step | Work | Who |
|---|---|---|

## Answer key
- Workspace: <absolute path>
- Starting commit: <sha>
- Proof: <tests and gates run, results, anything not run>
```

## GUIDE.md
At most 8 steps of 5–10 minutes (Rust track) or 10–20 minutes (App track), one new idea per step. Show only code the owner types; tests stay in their files. Each check passes using only earlier steps.

````markdown
# Guide: <task>

## The big idea
Before: <what happens now, e.g. `GET /posts` is a 404>
After: <what works>

<App track: one request, layer by layer>
```text
GET /posts → route (src/routes/web.rs) → handler (src/http/handlers/posts.rs) → Post::query() → Inertia page
```

## Rust idea of the day
<3 lines max: the idea by its technical name, its plain meaning, an everyday picture, and the matching Rust lesson if any.>

## Step N: <one command, file or change> (~N min)
Goal: <one line>

<Opener: one plain line saying what this code is.> **New idea: <technical term>.** <Its plain meaning.>

Type this in `<path>`:  (or "Run this:", or "Agent writes `<path>`:")
```rust
<tested code>
```

1. **The imports** — <what each `use` brings in, one item>
2. **`<a line>`** — **<technical term>**: <what it does, in plain words>.
   - Why: <why it's there>
   - Remember: <what from step N this uses>
   - Trap: <the real compiler error or bug if it's wrong, quoted>

In short: <one or two sentences, start to finish>

Run: `<check>`
You should see: <expected output, e.g. `test l03_summary ... ok`>
````

Writing rules:
- Walk through every line after the code; group boring lines (imports, closing braces). Never skip a line silently.
- Name every programming concept the code shows by its technical term, then explain it simply (teach.md#technical-terms). Never drop a term to keep the text simple.
- What, then why. Add a Trap only when there's a real error to name; quote the compiler's first line, e.g. ``error[E0382]: borrow of moved value: `post` ``.
- At least one real value per step: a request, a status, a struct field, a test name.
- One everyday picture per new idea, reused whenever it comes back (ownership = one owner holds the book; borrowing = lending it, you get it back).
- Point back by name: "Remember `Post` from step 2?"
- A step that changes earlier code shows only the changed lines.
- Agent-written code (React pages, tests) gets the same walkthrough.
- Rust track step 1: the owner types the module line in `src/lib.rs` and every signature with a `todo!()` body. Run: `cargo test --test lNN_slug` → all red with `not yet implemented`. Each later step fills one body and turns one test green.
