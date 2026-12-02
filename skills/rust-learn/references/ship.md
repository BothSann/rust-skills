# "ship it"

Local commits only, no pull request. The owner runs every command; read their output.

1. **Prove each criterion**: one test or request per ticket criterion, as a `# | Criterion | Command | Result` table.
2. **Gates**: every command in `gates` from `learn/learn.config.json` (App adds `npm run types:check` if `.tsx` changed). All must pass; a failure goes to check.
3. **Commit**: give exact commands. Name the files; never `git add -A` or `git add .`.
   ```text
   git add src/models/post.rs tests/posts.rs
   git commit -m "Add posts index"
   ```
   One commit per lesson, or a few if the lesson had separate pieces. The owner confirms `git status --short` shows no `learn/`, `.env`, or `.env.testing`.
4. **Close**: set the ticket to done, the project README to "Done. Commit <sha>." Offer **what next** (and the matching lesson from the other track, if it's still open).

App track cleanup is optional: the `refPath` worktree is reused by the next lesson. To remove it: `git worktree remove <refPath>` (owner runs it). The ref test database stays for reuse.
