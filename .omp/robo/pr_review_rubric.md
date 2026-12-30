Rank by user impact. Trace the diff against `main`:

- Highest risk: wrong-project writes or lost work. Follow the ticket's `ProjectID` to `tickets/{project_id}.json` and the Git worktree. Check branch/path collisions and dirty-tree guards before `RemoveWorktree` (uses `--force`) or `DeleteBranch` (uses `-D`).
- Trace spawn, detach (`Ctrl+G`), reattach, resize and exit by ticket ID. Flag stale status or output reaching another pane, leaked processes and blocking `Update` paths.
- Check ticket edits refresh filtered columns via `refreshColumnTickets()` and survive reload. Look for isolated `testutil.TestEnv` integration coverage for project/ticket CRUD and status transitions, config unit tests for loading/validation, and smoke plus integration coverage for new CLI commands.
- Call out the automatic patch release on a merge touching Go files (including tests), `go.mod` or `go.sum`.
