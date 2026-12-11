# codex-dashboard

Read-only local dashboard for `codex exec` agents. It observes Codex from the outside; nothing
that launches Codex needs to know it exists.

    codex-dashboard                 # starts server + opens http://localhost:8765/
    codex-dashboard --no-browser --port 9000 --history-hours 48

Close it at any time; agents are unaffected, and on the next start it rediscovers them.

## How it works

* **Sessions**: every `codex exec` run writes a live JSONL rollout to
  `%CODEX_HOME%\sessions\YYYY\MM\DD\rollout-*.jsonl` (`session_meta` gives id, cwd, git branch;
  `turn_context` model/effort; `event_msg/item_completed` the transcript; `task_complete` the
  outcome). Only sessions with `originator == "codex_exec"` are shown (auto-review threads are skipped).
* **Liveness / PID**: the Windows Restart Manager (`RmGetList`) reports which process holds a
  rollout open, including the process start time, so PID reuse cannot mislead it. The dashboard keeps
  a handle to each `codex exec` process it sees, so it can read the real exit code afterwards.
* **Status**: RUNNING = a live codex exec process holds the file; DONE = last turn has
  `task_complete`; FAILED = `task_complete` carries an error; EXITED = process gone without a
  completed turn (killed/crashed).
* **Names**: `-o/--output-last-message` path (`build/workers/sprite/FINAL.md` → `sprite`), a
  `Your name: X` line in the prompt, else the first prompt line that differs from other sessions in
  the same directory. Nothing is summarised by a model.
* **Files it writes**: only `~/.codex-dashboard/state/sessions.json` (command line, PID, exit code of
  sessions it saw live; Codex does not persist these). It reads worker names from `~/.codex-dashboard/runs/`, written by `cx`.

Note: NTFS does not update a file's modified time while Codex holds it open, so the dashboard reads
file contents from the last offset rather than trusting timestamps.

## cx — Codex workers for a supervising agent

    python ~/.codex-dashboard/cx.py run [-n NAME] [-C DIR] [-m MODEL] [-e EFFORT] [-s SANDBOX] [--win-sandbox MODE] [--resume SESSION] < prompt
    python ~/.codex-dashboard/cx.py ps

`cx run` wraps one `codex exec --json` run: it finds the Codex binary (the most recently written one in the
Codex app's install locations, packaged or legacy; `CODEX_BIN` overrides), skips the git-repo check, disables approvals, blocks until the worker ends and prints
`[cx] NAME · started · session ID` as soon as the session exists, then
`[cx] NAME · DONE|FAILED · runtime · model/effort · session ID` plus the final answer or the real error
(exit 0/1). The header flags workers whose commands all failed (`0 of N commands succeeded`) and shows
`ran in DIR` when Codex worked elsewhere (e.g. `-- --worktree`).

On Windows, cx runs workers with `windows.sandbox="unelevated"` unless told otherwise (`--win-sandbox
unelevated|elevated|config`, or `CX_WIN_SANDBOX`; `config` leaves config.toml's choice). The elevated sandbox
re-runs its setup and a separate command runner for every shell command, which measured 15-60 s per command
against ~0.5 s unelevated (Codex 0.163 alpha, 2026-10). Unelevated still confines writes to `-C`; elevated gives
stronger read isolation (separate sandbox users) if that matters more than speed.

What the outcome means — three separate things, deliberately not merged:
* **DONE / FAILED** is Codex's own verdict on its turn: DONE only if it reported `turn.completed` (and no
  `turn.failed`). A process that exits 0 without that is FAILED; a Codex that hangs after completing its
  turn is stopped after 20 s and still DONE.
* **`0 of N commands succeeded`** says the worker's shell never worked, whatever the turn reported.
* **Whether the work is right** is for the supervisor to check; cx does not judge task results.

Run it as a Claude Code background task: the completion notification is the "worker finished" event,
and TaskStop cancels it (invoke via `python …`, not a shell wrapper, or cancel does not reach Codex).
Codex is bound to cx by a kill-on-close job object, so processes the worker starts end with it (if that
setup fails, cx says so in a `note:` line).
`--resume` continues a worker with its context (`codex exec resume`) in the session's own directory and
with its own model/effort (read from Codex's thread index, `~/.codex/state_*.sqlite`); `-C/-m/-e`
override them. cx writes `~/.codex-dashboard/runs/<session>.json` (`{name, cwd, started}` of the latest cx
invocation of that session; a resume replaces it) so the dashboard labels managed workers. `cx ps` prints one
health line per running worker.

Agent-facing instructions live in the `codex-workers` skill: `skills/codex-workers/SKILL.md`, installed to
`~/.claude/skills/codex-workers/` by `install.ps1`. Re-run `install.ps1` after editing either.

Tests: `python -m unittest discover tests` (Windows; a fake Codex replays scripted event streams, no model
calls, ~20 s). Two tests need a non-Store Python for the fake (`CX_TEST_PYTHON`) and are skipped without one.

### Design decisions (current; evidence in `docs/architecture-review.md`)

* **One blocking `codex exec --json` per worker, run as a Claude Code background task.** The harness
  notification is the completion event, TaskStop is cancel, `codex exec resume` is continuation. No daemon,
  job list, wait/poll command, MCP server or app-server client: they would duplicate what Claude Code and
  Codex already provide.
* **Containment is the job object only.** cx does not hunt processes by parent PID; an earlier version that
  did killed unrelated applications. Codex itself is assigned to the job, not cx (see `bind_to_our_lifetime`).
* **cx keeps no state of its own** beyond the per-session label; Codex's rollouts and thread index are the
  source of truth.
* **Project concerns stay in projects** (task decomposition, prompts, acceptance, promotion, artifacts).

## Limitations

* A worker run with `-s danger-full-access` that starts a packaged app (e.g. the Microsoft Store
  `python.exe` alias) through `Start-Process` can leave it running after the worker ends: such processes
  are created outside the job object. Sandboxed workers cannot do this.
* `codex exec --ephemeral` writes no rollout: shown as a process-only row, without a transcript.
* Reasoning is stored encrypted unless `model_reasoning_summary` is enabled, so "thinking" rows only
  show count and duration.
* Exit codes are known only for processes that ended while the dashboard was running; otherwise
  status is inferred from the rollout.
* Uses the default `%CODEX_HOME%` (or `--codex-home`). Liveness detection is Windows-only.
