# Rust engineering decisions

Use the ticket, project rules, supported Rust version and caller's needs to choose among valid solutions. Apply these questions to both tracks. Teach just the decision the learner faces now.

## Idiomatic Rust

- Model mutually exclusive states with an enum when separate flags would allow impossible combinations. Match exhaustively when adding a variant should force a decision.
- Use `if let` for one interesting case, `let else` for an early exit, and `match` when each outcome matters. Keep a clear loop when a chain would hide branching or side effects.
- Choose iteration by intent. Use `for post in &posts` to inspect, `&mut posts` to edit, and `posts` to consume an owned vector. Use `enumerate()` when the position matters.
- Prefer standard methods with the right semantics. Check the project's minimum Rust version before suggesting a newer API.

## Clean code

- Name operations after their effects. For example, `validate_title` checks input and `save_post` writes it. Make units explicit, especially bytes versus characters.
- Use early returns to keep the success path readable. Extract a helper when you can name a coherent rule, test it separately or remove repeated decisions. Avoid arbitrary line limits.
- Keep fields private when unrestricted writes can break an invariant. Document non-obvious constraints and public failure or panic conditions. Remove comments that only repeat the code.

## Error handling

- Use `Option<T>` for expected absence and `Result<T, E>` for recoverable failure. A fallible lookup with a possible miss can return `Result<Option<Post>, E>`. Test found, missing and failed separately when the contract includes all three.
- Use `?` to propagate compatible failures. Match where the caller can recover or translate an error. Preserve causes when adding context. Avoid turning a failed query into an empty list or a missing record. Keep internal details out of public responses.
- Reuse a suitable existing error type. Define an enum when callers need distinct recovery paths. Follow the project's existing error libraries and framework mappings.
- For `unwrap`, `expect`, indexing or panic, identify what guarantees success. Handle invalid external input explicitly. An `expect` explaining a proven invariant or a broken test fixture can be appropriate.

## Ownership and borrowing

Trace who owns the value, who uses it next and how long the result must live. Borrow for inspection, borrow exclusively for in-place changes, and take ownership to consume or retain a value. Prefer `&str` and `&[T]` when their operations suffice.

```rust
fn first_title(titles: &[String]) -> Option<&str> {
    titles.first().map(String::as_str)
}

let mut titles = vec![String::from("Draft")];
assert_eq!(first_title(&titles), Some("Draft"));
let saved = first_title(&titles).map(str::to_owned);
titles.clear();
assert_eq!(saved.as_deref(), Some("Draft"));
assert_eq!(first_title(&titles), None);
```

The first read borrows the existing text. The saved title must survive clearing the vector, so this caller chooses an owned copy. If the caller can consume the vector, moving the first string out with `into_iter().next()` can avoid the copy.

For borrow errors, point out the move or overlapping uses. Try shortening the borrow, changing operation order when behavior permits, or moving an already owned value. Explain what a clone copies or shares before recommending it.

## Performance

- Identify the expensive operation and how often it runs. Check repeated scans, temporary collections, allocations inside loops and database queries per row. For a first match, `find` can stop early if skipping later items preserves behavior.
- For example, listing N posts and querying each author separately can issue 1 + N queries. Verify actual counts and consult installed framework docs before suggesting a batch load. Check ordering, missing authors and authorization.
- Separate cost reasoning from measured speed. For a speed claim, compare equivalent release builds with the same representative inputs, repeated runs and a stated metric. Verify equal results first. Respect command and database boundaries. Without measurements, state the expected cost change and uncertainty.

## Architecture

- Start with the smallest module that owns a rule. Expose only what callers need. Use a private helper, then module or crate visibility as needed. Keep public lesson APIs accessible to integration tests.
- Separate decisions from I/O when it helps testing. For example, a publishing rule can take a post and the current time. The caller reads the clock and saves the result. Test the boundary time without a database.
- In App lessons, follow installed conventions for validation, policies, models and handlers. Keep authorization in the policy and domain transitions on the model where required. Verify the request flow through HTTP tests.
- Introduce a trait, service or additional crate only for a concrete responsibility or variation. Name the caller and the coupling removed. Prefer a function or concrete type when that solves the problem.

## Public API design

Use the [Rust API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html) as design guidance. Start with a realistic call from outside the crate. Preserve required signatures in lessons.

- **Names and conversions (C-GETTER, C-CONV).** Prefer `title()` for a getter. Use `as_` for a cheap borrowed view, `to_` for a conversion that may allocate, and `into_` when consuming the receiver. Prefer standard conversion traits when the meaning is clear. Use `From` for infallible conversions and `TryFrom` when validation can fail.
- **Contracts.** Keep representation private. Choose receivers by what the caller can still use afterwards. Prefer a named enum over an ambiguous boolean argument. Implement common traits when their semantics fit. Avoid exposing internal dependency types accidentally.
- **Documentation.** Give public entry points a runnable example with the real crate path. Explain return values, side effects and relevant `# Errors`, `# Panics` and `# Safety` conditions. Test examples with `cargo test --doc` when permitted by boundaries.md.
- **Evolution.** Check existing callers before changing signatures, trait bounds, or variants matched exhaustively. Consider `#[non_exhaustive]` at initial design if future variants are expected. Flag breaking changes before proposing them.

Ask which call leaves the title usable and which transfers the allocation.

```rust
pub struct PostTitle(String);

impl PostTitle {
    pub fn new(text: String) -> Self { Self(text) }
    pub fn as_str(&self) -> &str { &self.0 }
    pub fn into_string(self) -> String { self.0 }
}

let title = PostTitle::new(String::from("Draft"));
assert_eq!(title.as_str(), "Draft");
assert_eq!(title.into_string(), "Draft");
```

## Async Rust

First identify the runtime and enabled features in the project. Verify APIs against installed sources. The examples below assume Tokio. Teach one decision at a time.

- **Concurrency.** Await dependent operations in order. Use `tokio::join!` for independent futures in the same task when both results are needed. They can overlap without running in parallel. Spawn for independent scheduling. Explain why `tokio::spawn` needs a `Send + 'static` future and output. Inspect values held across suspension points. Bound in-flight work and queued input. Observe both join errors and operation errors.
- **Cancellation.** Trace what is owned at each await. [Tokio select](https://tokio.rs/tokio/tutorial/select) drops losing branch futures it owns. A borrowed future can survive. Dropping a Tokio join handle detaches its task. Decide who signals shutdown and awaits completion. Check whether restarting an interrupted operation loses progress or repeats a side effect. A timeout cannot undo a committed write.
- **Blocking.** Look for synchronous I/O, thread sleeps and long CPU loops on runtime workers. Prefer async I/O and timers. Isolate unavoidable bounded synchronous work with [spawn_blocking](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html). Once started it cannot be aborted. Plan cooperative stopping for long jobs and limit CPU parallelism.
- **Shared state.** Prefer one owner and a bounded channel for a resource with serialized async operations. For short, low-contention synchronous updates, scope a standard mutex guard inside a block and release it before awaiting. Use an async mutex when a guard really must span an await. Check for lock cycles. Explain that Arc shares ownership and supplies no mutual exclusion. See [Tokio shared state](https://tokio.rs/tokio/tutorial/shared-state).

Test with channels, barriers or controlled time. Avoid assertions based on elapsed wall time. For a cancellation lesson, this example ensures the request has started before shutdown wins. The sender lives inside the losing future, so the closed channel proves it was dropped.

```rust
use tokio::sync::oneshot;

tokio::runtime::Builder::new_current_thread().build().unwrap().block_on(async {
    let (started, shutdown) = oneshot::channel();
    let (resource, released) = oneshot::channel::<()>();
    let request = async move {
        let _held = resource;
        started.send(()).unwrap();
        std::future::pending::<()>().await;
    };
    tokio::select! {
        _ = request => panic!("request unexpectedly completed"),
        signal = shutdown => signal.unwrap(),
    }
    assert!(released.await.is_err());
});
```
