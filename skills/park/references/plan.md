For agents — no need to read.

# /park — park every Claude session, resume them later (team plugin, beta)

## Context

Today `/pause` (personal skill, `~/.claude/skills/pause/`) parks **one workstream from inside one
session**: it stops that session's Monitors, background tasks and subagents, snapshots its worktrees
(`git diff` patch, never commit/stash), and writes `~/.claude/resume/<ws>.md` with re-arm commands.

The owner wants more than that. At the end of the day they run `/park`. Every Claude session on the Mac
(10 today: 4 interactive in Terminal tabs, 6 background) is snapshotted and shut down, and Terminal
quits. Next morning, or later the same day, he runs `/park --resume`, and yesterday's sessions come
back in new Terminal windows. Whatever was running inside them comes back too: watchers, background
shells, crons, and plugin watchers such as pr-pulse's inbox watcher. A different day, a session name,
or a hand-picked subset can be chosen instead. The plugin keeps its own SQLite store and cleans up
after 30 days by default.

### Decisions

**The owner's (2026-11-10):**
- **Team plugin** in your-org/claude-plugins: beta, Claude Code only, macOS only.
- **Retire personal `/pause`** after `/park` ships, with a backup, the way retro replaced the
  personal retro skill.
- **Quit all of Terminal** on park. Terminal still asks if a shell is busy, and that dialog stays.
- **pr-pulse workers are not reopened.** `/park` switches pr-pulse off, and `--resume` switches it
  back on. pr-pulse then requeues its unfinished jobs itself (stale-job requeue).

**agy big (consulted, Gemini 4 Argon), adopted:**
- Shutdown runs in a **detached coordinator**, so the `/park` session can be parked last.
- A busy session gets **SIGINT, then waits** until its transcript is quiet, then SIGTERM. A turn is
  never cut off mid-write.
- The resume prompt goes in as a **positional argument** (`claude --resume <sid> "<prompt>"`).
  A SessionStart hook only adds context and doesn't start a turn, so nothing would re-arm.
- **Pre-flight the Automation permission** (osascript to Terminal) before stopping anything.
- **One window per resumed session.** Restoring tabs needs Accessibility permission, which
  breaks on team Macs.
- Track `resumed_at` per session. Add `--unresumed`. List the parks when one `--day` has several.
- Skip pr-pulse's spawned workers: `spawned=1` in pr-pulse's sessions table, or a cwd under
  `.claude/worktrees/pr-pulse-*`.
- Missing cwd: fall back to that repo's main checkout, and warn.
- Add `--dry-run`, `--only/--exclude`, and a resume summary table.

**Where I differ from agy:**
- agy would drop each session writing its own note. I keep it as **opt-in** (`--notes`), with
  host-side inspection as the default. The host side reads processes and transcripts, costs zero
  tokens and works even mid-turn, but it can't know the "next action" as well as the session itself.

### What "as they were" means (limit to state in the README and in the /park summary)
- Every conversation comes back as it was: the same session id, the full history, the same folder.
- Work running inside a session is ordinary processes, and parking ends them. That covers watchers,
  background shells, subagents and crons. `/park` writes down exactly what was running and starts
  it **again from scratch** on resume. It can't freeze a process mid-step. A half-finished turn, a
  long build or a test run is lost, and a restarted watcher doesn't remember what it already saw.
- Work running outside sessions keeps going: pr-pulse's background service, and launchd agents.
- So `/park` warns about sessions that are **busy**, and about long-running child processes such
  as test runs and builds. It offers "Wait for them / Park anyway / Skip those sessions".

## Design

### Package: `plugins/park/`
- `.claude-plugin/plugin.json` (0.1.0), `README.md`, `plan.md` (this plan, in the repo, as memory
  asks), a marketplace entry, and a README row: "beta · macOS · Claude Code only".
- `skills/park/SKILL.md`: `/park` and `/park --resume`, with friendly, brief AskUserQuestion steps.
- `scripts/park`: a CLI in stdlib Python 3. Subcommands: `inventory`, `snapshot`, `plan`,
  `shutdown` (starts the detached coordinator), `resume`, `list`, `show`, `gc`, `doctor`, `config`.
- Modules:
  - `db.py`: SQLite in WAL mode, `~/.claude/park/park.db`; `PARK_HOME` overrides it for tests.
  - `inventory.py`: `claude agents --json` (fields pid, cwd, kind, sessionId, name, status), plus
    pid → tty, plus each session's child processes.
  - `snapshot.py`: git state and patches, re-arm items, the last assistant message.
  - `terminal.py`: osascript calls (pre-flight, quit, open window).
  - `coordinator.py`: the detached shutdown sequence.
- **Reuse, copying the pattern rather than importing across plugins:**
  - pr-pulse `scripts/sessionui.py`: matching a pid's tty to a Terminal tab, and `do script`.
  - pr-pulse `scripts/core.py`: `list_sessions`, `run`, `repo_of`.
  - pr-pulse `scripts/dispatch.py`: `notify` (detached `Popen`, `start_new_session=True`).
  - `/pause` steps 2–3: the worktree snapshot rules and the resume-prompt shape.
- `tests/`: unit tests on a temporary home with fake `claude` and `osascript` on PATH, plus
  `run.test.sh` for the repo's `scripts/check.sh`.

### Store (`~/.claude/park/park.db`)
- `parks(id, at, label, host_note)`
- `sessions(park_id, sid, name, kind, cwd, repo_root, branch, head, dirty, patch_path, status_at_park,
  was_busy, skipped_reason, resume_prompt, rearm JSON, crons JSON, last_message, note, resumed_at)`
- `events(ts, kind, detail)`
- `config`: `retention_days` 30, `quit_terminal` "all", `notes` false, `busy_wait_s` 20, `stop_jobs` true.
- Patches go to `~/.claude/park/patches/<park>/<sid>.patch`, and untracked files are listed by path.
- **gc** runs at every command: it deletes parks older than `retention_days`, with their rows and
  patch folders.

### `/park` flow
1. **`doctor` pre-flight.** `claude` is on PATH, Automation permission for Terminal works
   (`osascript -e 'tell application "Terminal" to count windows'`), and the store is writable.
   On failure, say what to allow in one line and stop before touching anything.
2. **`inventory`.** List every live session, and mark the skipped ones with a reason:
   - pr-pulse spawned workers;
   - `--only` / `--exclude`.
3. **`snapshot`.** Host side, no tokens. For each session:
   - **Worktree:** cwd, repo root, branch, HEAD, `git status`, unpushed commits, and
     `git diff > patch`. Never commit, stash or push.
   - **Re-arm list:**
     - the session's child processes (`ps -o pid,ppid,command`): Monitor commands such as
       `inbox-watch.sh <sid>` and `pr-watch.sh <n>`, and background shells, saved as exact commands;
     - crons: `CronCreate` calls with no matching `CronDelete` in
       `~/.claude/projects/*/<sid>.jsonl`;
     - pr-pulse "joined" state, from pr-pulse's DB when it's installed.
   - **Context:** the last assistant message, shortened, and the busy/idle state.
   - **With `--notes`:** idle sessions also get a SendMessage asking them to write a short "next
     action" note through `park note --sid <sid>`, with a 60-second timeout. Busy sessions are
     skipped, and the report says which ones.
4. **Build each session's resume prompt.** It covers drift checks, the re-arm commands, the crons
   to recreate and the next action. It's stored, and printed in the summary.
5. **Summary and confirmation** in one AskUserQuestion: "Park 9 sessions (skip 3 pr-pulse workers),
   stop pr-pulse, quit Terminal?" Options: Park / Dry run only / Cancel. `--dry-run` stops here.
6. **`shutdown`** starts the detached coordinator and returns. The `/park` session says one line and
   goes idle. The coordinator then:
   1. runs `pr-pulse stop`, if pr-pulse is installed (records `pr_pulse_was_on`);
   2. runs `claude stop <id>` for each background session;
   3. for each interactive session: SIGINT if busy, then waits until its transcript has been
      unchanged for 2 s (at most `busy_wait_s`), then SIGTERM, then waits for the pid to exit.
      The `/park` session itself goes last. Just before each session (background ones too) is
      stopped, the processes its Bash, Monitor and PowerShell tools run are read: each tool wrapper
      under the session and everything under it. Once it is stopped, those are ended, parents first,
      with whatever they started since (SIGTERM, then SIGKILL after 3 s; on Windows TerminateProcess).
      A pid that is now another process (another start time on Windows, another command line on the
      Mac) is left alone, as are the coordinator and its parents. On Windows Git Bash's own `ps -el`
      supplies the parent links Windows loses across a Git Bash fork and exec: without them a test
      run that outlived its session, and the editor it opened, would not be found. Then, on Windows,
      a sweep by session id: every Git Bash process carries the `CLAUDE_CODE_SESSION_ID` and
      `CLAUDE_PID` of the session whose tool started it (read from Git Bash's `/proc/<pid>/environ`).
      It ends, with all they started, the jobs of every parked session that stopped, even one run in
      the background with `&` that left the session's tree at once, and, on a full park only, the
      jobs whose own claude process is gone (left behind by a session that ended without park).
      Never those of a session still running. `stop_jobs false` turns all of this off;
   4. quits Terminal: `tell application "Terminal" to quit`. Terminal's own "running processes"
      dialog stays;
   5. records the outcome per session in `events`, and sends one macOS notification:
      "Parked 9 sessions. /park --resume to bring them back."

### `/park --resume` flow
- **Pick a park.** Default: the newest park with unresumed sessions.
  - `--day yesterday|YYYY-MM-DD`: if one day has several parks, list them and ask.
  - `--name <part>`: sessions whose name contains it, in any park within retention.
  - `--pick`: a multiSelect of that park's sessions.
  - `--unresumed`: everything not yet resumed.
  - `park list` shows the parks.
- **Summary table** before anything opens: session | branch | HEAD/patch drift | re-arm items |
  cwd status. A missing cwd falls back to the repo root, with a warning. Then confirm once.
- **Interactive sessions:** one new Terminal window each:
  `cd <cwd> && claude --resume <sid> "<resume prompt>"`, with no other flags, so it doesn't fork.
- **Background sessions** (user-started only): `claude --bg --resume <sid> "<resume prompt>"`,
  run in `<cwd>`, with no other flags.
- **The resume prompt** tells the session to:
  1. check drift against the snapshot, and never reset or overwrite to make it match;
  2. re-arm each Monitor with its exact command;
  3. recreate each cron;
  4. continue with the next action, or wait for the owner if there was none.
- **Afterwards:** `pr-pulse start` if `pr_pulse_was_on`. Mark `resumed_at`. One summary line per
  session, plus one macOS notification.

### Retire `/pause` (after the plugin is installed)
- Back up `~/.claude/skills/pause/` to `~/.claude/backups/pause-<date>/`, then remove it.
- Fix every reference: the `/pause` lines in the memories (`resume: ~/.claude/resume/<ws>.md`) and
  the retro pending-notes reference to the pause skill.
- Existing `~/.claude/resume/*.md` files stay readable. `/park --resume` doesn't need them.
- The per-workstream tracker sync (tracker-hub) isn't part of v1. Note it in the README as a follow-up.

## Build steps
1. **Spike first.** These are facts the whole design rests on, and they get checked before any
   other code:
   1. `claude --resume <sid> "prompt"` (interactive) and `claude --bg --resume <sid> "prompt"` keep
      the same session id (no fork).
   2. SIGINT then SIGTERM on an interactive `claude` leaves a complete transcript.
   3. `tell application "Terminal" to quit` behaves as expected when shells are idle and when
      they're busy.
   4. Monitor and background-shell commands are visible as child processes of the session pid.

   Write the results into `plan.md`. If (1) fails, the fallback is `--fork-session` plus re-keying
   pr-pulse joins. Ask the owner before taking it.
2. Store, gc and config, with tests.
3. inventory and snapshot, with tests against fake `claude agents` output and fake transcripts.
4. Resume-prompt builder and the resume picker, with tests, including several parks on one day.
5. terminal.py and the coordinator, with fake `osascript` and `claude` on PATH in tests.
6. SKILL.md, README, marketplace entry; check.sh passes.
7. A live run on the owner's Mac, in this order:
   - `--dry-run`;
   - park two throwaway sessions (one interactive, one background, each with a Monitor);
   - resume them, and check that the session ids match and the Monitors are re-armed;
   - then the full day's set.
8. PR. Its body waits for the owner's top lines; agy runs as an adversarial reviewer. After the merge:
   install, then retire `/pause`.

## Verification
- **Unit tests, both directions:**
  - pr-pulse workers are skipped, and user sessions are kept;
  - `--only` / `--exclude`;
  - gc deletes parks older than 30 days and keeps newer ones;
  - several parks on one day ask which one;
  - a missing cwd falls back to the repo root;
  - the re-arm extractor finds `inbox-watch.sh`, `pr-watch.sh` and a background shell, and ignores
    unrelated processes;
  - crons: CronCreate without a matching CronDelete is kept, and deleted ones are dropped;
  - the coordinator order: pr-pulse first, the `/park` session last;
  - resume opens one window per interactive session and uses `--bg --resume` with no extra flags.
- **Live:**
  - the same session ids after resume (`claude agents --json`);
  - a pr-pulse joined session gets its inbox watcher back (`inbox/<sid>.live` is fresh);
  - Terminal quits and reopens;
  - the notification arrives;
  - a second park on the same day is listed for picking.

## Spike results (2026-11-10, Claude Code 2.1.322, macOS, Apple Terminal)
1. **No fork on resume: confirmed.** A background session stopped with `claude stop`, then resumed
   with `claude --bg --resume <sid> "prompt"`, kept its id and name. Resumed interactively in a new
   Terminal window (`do script "cd … && claude --resume <sid> \"prompt\""`), it kept the same id.
2. **Clean exit: confirmed for an idle interactive session.** One SIGINT exits it, and the whole
   transcript still parses. A busy session gets a SIGINT, waits until its transcript is quiet, then
   gets a SIGTERM; covered by tests. The live run checks it again.
3. **Closing Terminal: partly checked.** Closing a window by its tty when its shell is idle gives no
   prompt. Quitting all of Terminal was left for the live run, so the sessions in use weren't closed.
4. **Watchers are visible: confirmed.** Monitor and background-Bash commands run as
   `zsh -c source <snapshot> … && eval '<command>'` under the session's pid, so the exact command can
   be recovered. Seen live: pr-pulse `inbox-watch.sh <sid>` and `pr-watch.sh <n>`.
5. **Crons:** a CronCreate result reads "Scheduled recurring job <id> …". Crons are session-only and
   expire after 7 days.

## Built since the plan
- **Partial parks.** `--only` / `--exclude` leave pr-pulse on and quit no Terminal; only the parked
  sessions' own windows close. This makes a safe live test possible.
- **park never records itself.** The command running park, and its parents, is never captured as a
  watcher to restart.
- **The `/park` session finishes its reply first.** It waits until Claude reports it idle (at most
  60 s) before it is stopped.

## Live run (2026-11-11)
- **Dry run:** `park plan` + `cancel` on the real sessions. Every session stopped by the night's
  reboot was listed with a pid of null, and is now skipped as "not running".
- **Partial park and resume of two throwaway sessions,** one interactive and one background, each
  running a Monitor:
  - both stopped, and only their own window closed;
  - pr-pulse's setting stayed as it was;
  - both came back with the same session ids;
  - each restarted its Monitor.
- **Bug found and fixed:** a resume prompt starting with "/park …" is read by Claude Code as a slash
  command ("Unknown command: /park"). The prompt now never starts with "/", and a test guards it.
- **Changed:** a full park now stops pr-pulse's running workers too. They still aren't reopened.
- **Still open:** a full park (it quits Terminal) needs the owner's go.

## Windows (2026-11-27, Claude Code 2.1.332, Windows 11, Windows Terminal 1.25, Git Bash)
What stands in for each Mac piece (`scripts/winterm.py`; `terminal.py` switches to it on Windows):
- **SIGINT** is a Ctrl+C event on the session's console, sent by a detached helper that attaches to it
  (`AttachConsole` + `GenerateConsoleCtrlEvent`); Node reads it as SIGINT. **SIGTERM** is `TerminateProcess`.
  `alive()` never calls `os.kill(pid, 0)`: on Windows signal 0 *is* a Ctrl+C.
- **The process table** comes from `Win32_Process` (pid, parent, name, command line, start time). A parent pid
  whose process started after its child is someone else's (Windows reuses pids) and is dropped.
- **Bash tool commands** are a Windows command line, `"…\bash.exe" -c "… && { eval '<cmd>' < /dev/null; } && pwd -P …"`:
  its `-c` argument is split the C-runtime way first, then read as on the Mac. **PowerShell tool commands**
  pass their script in an environment variable, so they are listed as not restarted.
- **A window's tty** is the tab's host: the process Windows Terminal started for the tab (`wt:<pid>:<start>`),
  found only when every process between it and claude is a shell or launcher.
- **Closing windows:** a tab closes when nothing but idle shells (and park's launcher) is left in it; its
  processes end with exit code 0, so Windows Terminal closes it as after a normal exit. **Windows Terminal is
  never quit**: `quit_terminal all` closes the parked sessions' tabs only.
- **Opening a window** is a tab in the Windows Terminal window `park` (`wt -w park new-tab -d <cwd> python
  winterm.py launch <job>`). The job file holds the exact argv, so the prompt reaches `claude --resume` whole
  (newlines, quotes, backticks, `;`, `%VAR%`): no shell quotes it. A shell is left when claude exits.
- **The environment:** a tab opened from a session inherits that session's `CLAUDE_CODE_*` markers, and a
  session started with `CLAUDE_CODE_CHILD_SESSION` saves no transcript. Every `CLAUDE*` variable not in the
  user's own environment (the registry) is taken out, for tabs and for `claude --bg`.
- **The coordinator** starts detached, in its own process group and out of the caller's job (falling back to
  staying in it if the job forbids that).
- **Also fixed for both:** the patch is written as bytes (text mode turned CRLF files' line ends into LF, and
  Windows text mode turns every LF into CRLF); pr-pulse's setting is read with Python's sqlite3 (Windows has no
  `sqlite3` program); `claude agents` output is read as UTF-8; the `park` launcher finds `python3`, `python`
  or `py` (Windows may have the Store's `python3` stub).

Live run on Windows (2026-11-27), one throwaway session in a scratch folder, `--only` and a scratch `PARK_HOME`:
- one Ctrl+C stopped an idle session in under a second, under PowerShell and under Git Bash, and its
  transcript stayed whole (every line valid JSON); its tab then closed;
- `park doctor` ok; `park plan --only` found its Monitor (`while true; do sleep 20; done`) to restart, its
  tab and the calling session (`self`), and skipped the 7 other sessions;
- `park shutdown`: stopped, tab closed, `park show` says stopped;
- `park resume`: a tab in the `park` window, the same session id (one transcript), the prompt arrived whole,
  and the session restarted its Monitor.

Full park on Windows (2026-11-27, the owner's go), park 1: every session on the PC, 7 interactive ones in one
repo, each in its own Windows Terminal tab, 4 of them busy when planned, the calling session among them:
- `park shutdown` stopped all 7 (`stopped` = 1 for each), the calling session last, and closed their tabs;
  Windows Terminal stayed open; the coordinator log stayed empty (no errors);
- `park resume --park 1` brought all 7 back about 7 minutes later, each as a tab in the `park` window, each
  with the same session id, its whole history and its transcript still being written;
- one cron (the PM session's 6-hour check) was in the snapshot to restart;
- the resumed calling session found its folder as parked (branch, head, 1 changed file, 7 unpushed commits).
