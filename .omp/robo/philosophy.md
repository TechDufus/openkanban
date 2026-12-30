OpenKanban coordinates multiple repositories from one terminal. See `AGENTS.md` and `internal/ui/AGENTS.md`.

- Keep `internal/ui` responsive: return `tea.Cmd` for I/O, handle results in `Update`, and render without mutating state in `View`.
- Route keys by mode. Keep agent terminals embedded with `creack/pty` and `vt10x`, not tmux.
- Keep ticket ownership in `internal/project`. A board filter changes visibility, not which project owns a ticket, worktree or running pane.
- Keep agent commands and defaults in `internal/config`. Missing config uses `DefaultConfig()`; preserve explicit overrides and custom CLI agents.
