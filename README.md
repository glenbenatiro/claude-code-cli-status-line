# claude-code-cli-status-line

A boxed, two-column status line for [Claude Code CLI](https://claude.ai/code). It shows the model, context usage, rate-limit pacing, cost, prompt cache health, and where the session is running, all in one glance. Text is white; bright green, yellow and red are reserved for status and bright blue for git markers and a cold cache, so a color always means something. It refreshes every second and is built to stay cheap at that rate (see Performance).

## Example output

```
╭────────────────────────────────┬────────────────────────────────╮
│ claude-opus-5-5 · high         │ 2026-09-24 · 17:31:56 +08:00   │
│ ctx 61% 612k/1000k · 39% left  │ 01h 10m 35s · $3.47 (+$0.00)   │
│ 5h 72% (≤60%) · 02h 14m 00s    │ cache warm · 93% hit · 58m 00s │
│ 7d 41% (≤28%) · 5d 08h 00m 00s │ cache w/r 8k/603k · out 2k     │
├────────────────────────────────┴────────────────────────────────┤
│ v2.1.281 · 3f9c2a71 · 1.4MB · Fix checkout flow                 │
│ dir /home/user/projects/my-project · wt my-feature              │
│ cwd /home/user/projects/my-project/web · git-wt feature-xyz     │
╰─────────────────────────────────────────────────────────────────╯
```

The example is plain text. In a terminal the ctx, limit and cache numbers are colored green, yellow or red (see Colors below).

## What each cell shows

**Left column**

| Row | Example | Source field | Notes |
|-----|---------|--------------|-------|
| Model line | `claude-opus-5-5 · high` | `model.id`, `effort.level` | The raw model ID (a 1M-context model shows as `claude-opus-5-5[1m]`), then the effort level. |
| `ctx` | `ctx 61% 612k/1000k · 39% left` | `context_window.used_percentage`, `total_input_tokens`, `context_window_size`, `remaining_percentage` | Used % and token amount share one color: green under 50%, yellow 50 to 79%, red 80% and above. |
| `5h` | `5h 72% (≤60%) · 02h 14m 00s` | `rate_limits.five_hour.*` | Used %, the pacing ceiling (see below), then the time until reset. |
| `7d` | `7d 41% (≤28%) · 5d 08h 00m 00s` | `rate_limits.seven_day.*` | Same, over the weekly window. |

**Right column**

| Row | Example | Source field | Notes |
|-----|---------|--------------|-------|
| Clock | `2026-09-24 · 17:31:56 +08:00` | the machine's own clock | ISO date, time, and UTC offset. Ticks with `refreshInterval`. |
| Runtime and cost | `01h 10m 35s · $3.47 (+$0.00)` | `cost.total_duration_ms`, `cost.total_cost_usd` | The green `(+$…)` is what the latest turn added (see "Cost delta"). |
| `cache` | `cache warm · 93% hit · 58m 00s` | `prompt_cache.*` | Warm: `warm`, hit rate, and time until the cache expires. Cold: `cache cold · recache 132k · 2d 06h 34m 30s`, where `recache` is the tokens a cold cache would have to rewrite (it takes the hit rate's place) and the last part is how long ago it went cold, from `expires_at` (`-` if Claude Code no longer reports it). Before any caching is seen it reads `cache not observed`. |
| Tokens | `cache w/r 8k/603k · out 2k` | `context_window.current_usage.*` | Last API call: cache written, cache read, then output tokens. |

The hit rate is red under 50%, yellow from 50 to 94%, green from 95%.

**Bottom rows (full width)**

| Row | Example | Source field |
|-----|---------|--------------|
| Session | `v2.1.281 · 3f9c2a71 · 1.4MB · Fix checkout flow` | `version`, first 8 characters of `session_id`, size of the transcript file at `transcript_path` (the same size the `/resume` list shows; left out until the transcript exists), `session_name` (`unnamed` if unset) |
| `dir` | `dir /home/user/projects/my-project · wt my-feature` | `workspace.project_dir` (where Claude Code was launched, fixed for the session), current git branch as `br branch` (read from `.git/HEAD`, or a short commit hash when detached), and `wt name` when the session is in a Claude Code worktree session (`worktree.name`) |
| `cwd` | `cwd /home/user/projects/my-project/web · git-wt feature-xyz` | `workspace.current_dir` (where Claude is working now), and `git-wt name` when that directory is inside any linked git worktree (`workspace.git_worktree`, however it was created). Shown only when it differs from `dir` or a worktree is present. |

The `br`, `wt` and `git-wt` labels and a `cold` cache label are bright blue. Paths are always shown in full.

### Placeholders

Some values are null or absent at session start and right after `/compact`: context percentages, `current_usage`, cache data, and rate limits before the first response (unless another session has shared them, see Shared rate limits). Those render as `-` so every row keeps its place. A real zero still shows as `0`.

## Colors

The line uses five colors and nothing else:

| Color | Used for |
|-------|----------|
| White | All text, separators, borders |
| Bright green | Healthy: cost, low context, on pace, warm cache, hit rate 95%+ |
| Bright yellow | Watch it: ctx 50 to 79%, nearing the pacing ceiling, hit rate 50 to 94%, recache size on a cold cache |
| Bright red | Over: ctx 80%+, at or over the pacing ceiling, hit rate under 50% |
| Bright blue | Branch and worktree markers, and a `cold` cache |

Every color reset returns to white rather than the terminal default, so no text falls back to a dim theme color.

## What the pacing ceiling means

The `(≤Y%)` next to each limit is the **pacing ceiling**: the most cumulative usage you should have reached by now to stay on track for even consumption across the whole reset window. It is calculated as:

```
ceiling = (elapsed_units + 1) / total_units × 100

  5h window: total_units = 5,  unit = 1 hour
  7d window: total_units = 7,  unit = 1 day
```

The `+1` gives credit for the current unit still being in progress, so in the final hour (or day) the ceiling reaches 100%. It moves in steps: hourly for the 5h window, daily for the 7d window.

The used % and the ceiling share one color, based on how much of the ceiling has been consumed:

| Used as % of ceiling | Color  | Meaning               |
|----------------------|--------|-----------------------|
| 0 to 70%             | Green  | Well within pace      |
| 71 to 99%            | Yellow | Approaching the limit |
| 100%+                | Red    | At or over limit      |

## Cost delta and per-copy state

Claude Code only reports the session's total cost, and a status line command has no memory between runs. To show what the latest turn added, the script keeps one small file for each running Claude Code at:

```
${XDG_STATE_HOME:-~/.local/state}/claude-statusline/<session_id>.<process id>
```

The process id comes from `CLAUDE_PID`, which Claude Code sets to its own process id in the processes it starts. One session resumed in two terminals runs as two Claude Code processes, or copies, with the same session id, and each copy gets its own file. Without `CLAUDE_PID` (Claude Code before v2.1.214) the file is named `<session_id>` and is shared by every copy of the session; see Shared rate limits for how that case is guarded.

It holds one line:
- the current `prompt_id`
- the cost when that turn began, and the last cost seen, both in whole micro-dollars so the math stays in bash
- this copy's last 5h and 7d readings, as used % and `resets_at` for each, or `-` when absent. These tell when the copy has just heard from the API (see Shared rate limits).
- when a second copy of the session was last noticed (`0` for never)
- the transcript size, in bytes

A new `prompt_id` means a new turn, so the last cost becomes the baseline. A cost lower than the baseline (after `/clear`) resets it. The file is only rewritten when something changed, and it is saved at the end of a run, so a run that Claude Code cancels part way through leaves it as it was. The transcript is measured only when it was written after this file, so most refreshes don't measure it.

The files are tiny and safe to delete at any time; the delta just restarts from zero. When a new copy starts, files untouched for 30 days are deleted. Files from older versions are handled: decimal dollars start a fresh baseline, and the older three-field files simply have no readings yet.

## Shared rate limits

The 5h and 7d limits belong to your account, but a session only learns them from its own API responses, so a session that has been idle for days keeps showing the numbers from its last response. Sessions on the same machine share their readings through one small JSON file:

```
${CLAUDE_CONFIG_DIR:-~/.claude}/statusline-rate-limits.json
```

```json
{
  "version": 1,
  "five_hour": { "used_percentage": 1, "resets_at": 1792657200, "observed_at": 1792648290, "session_id": "3f9c2a71-8d4e-4b1a-9c6f-2e7d5a8b1c04" },
  "seven_day": { "used_percentage": 3, "resets_at": 1792832400, "observed_at": 1792648290, "session_id": "3f9c2a71-8d4e-4b1a-9c6f-2e7d5a8b1c04" }
}
```

- `used_percentage` and `resets_at` are Claude Code's own values. `observed_at` (Unix seconds) is when a session that had just heard from the API last confirmed the value; it is refreshed at most once a minute while the value stays the same. `session_id` is that session, the same id the status line shows and the session's transcript file is named after. A window is left out when no session has a reading for it.
- Only a session that has just heard from the API writes the file. Claude Code gives no timestamp for the limits, so the script uses the cost: it only goes up when a response arrives. A copy counts as fresh when its cost went up since its last run, or when one of its own readings changed (a rate-limited response can change the readings without costing anything). Each copy compares only with its own state file (see Cost delta and per-copy state). If two copies shared one, each would take the other's values for news, and an idle copy would rewrite old numbers every second.
- Without `CLAUDE_PID`, two copies of one session do share a state file. In one copy the cost never goes down (`/clear` starts a new session id), so a lower cost means another copy wrote the file. Neither copy then counts as fresh until a minute passes with no drop, which is about a minute after one copy closes. Other sessions keep the shared file current meanwhile.
- Every other session shows the file's reading, and its own only when the file has none for that window, for example right after an upgrade, before any session has written the file. Idle sessions never write, so an old reading can't spread.
- The newest reading wins, not the highest, because usage can drop inside a window, for example after a usage reset. A fresh lower reading replaces a higher one, and an idle session holding the old, higher reading can't put it back. Readings are never compared by time, so a clock that jumps can't mislead it; the timestamps are there for people and tools reading the file. The only clock-based rule is the one-minute wait above, which a clock jump can only lengthen or shorten.
- The file is written to a temporary file and moved into place, so readers always see a whole file. It has mode 600 and holds only numbers and session ids. A missing, empty, corrupt or unexpectedly large file is ignored and replaced by the next write. A file with a newer `version`, from a newer copy of this script, is left alone.

Claude Code's status line data has only the account-wide `five_hour` and `seven_day` limits (and `spend_limit` behind a gateway), so limits for a single model, such as a weekly limit for one model, can't be shown.

The pacing ceiling and reset countdown are computed from the shown values as usual. Sharing only helps while another session is active on the same machine and account: with no session running, nothing refreshes the numbers. The file is safe to delete at any time, and `CLAUDE_CONFIG_DIR` keeps separate accounts apart. Earlier versions used a two-line text file, `statusline-rate-limits`; the script deletes it the first time it runs.

## Performance

Claude Code runs the whole script from scratch on every refresh, so with `refreshInterval: 1` it runs once a second for every open session. On Linux the expensive part of a small script like this is starting new processes, so the script is written to start as few as possible:

- One `jq` call parses every field at once.
- Each table cell's display width is measured once and reused, both to size the columns and to pad the cell.
- Everything else stays inside bash: text widths for the table are counted in bash, helpers return values in variables instead of `$(...)` (each of which forks a subshell), the clock uses bash's built-in time formatting, the cost math is integer math, and the git branch is read directly from `.git/HEAD`.
- The shared rate-limit file is read with a bash builtin and parsed in the same `jq` call.
- A few rare cases start a process: `wc -L` measures cells containing characters the script doesn't know the width of (emoji, CJK), `git` handles unusual repository layouts, `mkdir` and `find` run once when a new copy starts, `wc -c` measures the transcript after it was written to, and `mv` replaces the shared file when a session has a newer reading.
- The cost state is only written when it changes, and the shared file only when a session has a newer reading (or once a minute while one keeps confirming it). `umask` makes new files private, so no `chmod` is needed.
- The whole script runs inside one function, which bash reads in full before running it. That costs a few milliseconds per run and means replacing the file while sessions are running it can never execute a mix of old and new code.

Measured per run:

| Machine | Time per run | CPU at a 1-second refresh, per open session |
|---------|--------------|---------------------------------------------|
| Desktop (Ubuntu on WSL2) | about 11 ms | about 1% of a core |
| 4 to 6 core VPS | about 45 to 75 ms | about 5 to 7% of a core |
| Desktop (Windows 11, Git Bash) | about 90 to 130 ms | about 9 to 13% of a core |

Most of what is left is the fixed cost of starting bash and `jq`, which is highest on Windows, where starting a process is slow. If that is still too much on a slow machine, raise `refreshInterval`: at 5 the cost drops to a fifth, and the clock and countdowns update every 5 seconds instead.

## Prerequisites

- [Claude Code CLI](https://claude.ai/code)
- `bash` 4.2 or newer (any current Linux; on macOS install a newer bash with Homebrew; on Windows use the bash that comes with [Git for Windows](https://gitforwindows.org/))
- [`jq`](https://jqlang.github.io/jq/) 1.6 or newer (`brew install jq` / `apt install jq` / `winget install jqlang.jq`)

The script switches to a UTF-8 locale by itself if none is set, so the table borders line up.

## Installation

### 1. Download the script

```bash
curl -fsSL https://raw.githubusercontent.com/glenbenatiro/claude-code-cli-status-line/main/statusline.sh \
  -o ~/.claude/statusline.sh.new && mv ~/.claude/statusline.sh.new ~/.claude/statusline.sh
chmod +x ~/.claude/statusline.sh
```

It downloads to a temporary file and moves it into place, so sessions already running the old script are never handed a half-written file.

### 2. Configure Claude Code

Open `~/.claude/settings.json` and **merge** the following block into it (do not replace the entire file):

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/statusline.sh",
    "refreshInterval": 1
  }
}
```

> **Note:** `refreshInterval` is in **seconds** and the minimum is `1`. One second keeps the clock and the countdowns ticking. Leave it out to update only on events (assistant messages, `/compact`, permission changes, and so on).

### 3. Restart Claude Code

The status line appears at the bottom of the terminal after restarting.

### Windows

This works with Claude Code running natively on Windows (in PowerShell, Command Prompt or Windows Terminal), using the bash from Git for Windows. If you run Claude Code inside WSL, follow the Linux steps instead.

1. Install [Git for Windows](https://gitforwindows.org/) and `jq` (`winget install jqlang.jq`).
2. Download the script with the `curl` command from step 1, run in Git Bash. From PowerShell, use `curl.exe` (plain `curl` is an alias for `Invoke-WebRequest` in Windows PowerShell):

   ```powershell
   curl.exe -fsSL https://raw.githubusercontent.com/glenbenatiro/claude-code-cli-status-line/main/statusline.sh -o "$HOME\.claude\statusline.sh.new"
   if ($?) { Move-Item -Force "$HOME\.claude\statusline.sh.new" "$HOME\.claude\statusline.sh" }
   ```

3. In `settings.json`, call Git Bash by its full path:

   ```json
   {
     "statusLine": {
       "type": "command",
       "command": "\"C:/Program Files/Git/bin/bash.exe\" ~/.claude/statusline.sh",
       "refreshInterval": 1
     }
   }
   ```

   Don't use a plain `bash` here. On Windows it can resolve to `C:\Windows\System32\bash.exe`, which starts WSL instead of Git Bash.

Paths show as Windows paths (`dir C:\Users\you\project`), which is expected. Each run takes longer on Windows (see Performance), so a `refreshInterval` of 2 to 5 is a reasonable choice if you have many sessions open.

### What ends up in `~/.claude`

A working install leaves just two files next to your settings:

- `statusline.sh`: the script itself
- `statusline-rate-limits.json`: the shared rate-limit file, created when a session first has a reading to share (see Shared rate limits)

The per-copy state lives outside `~/.claude`, under `${XDG_STATE_HOME:-~/.local/state}/claude-statusline/`.

### Updating

Run the same command from step 1 again (on Windows, both PowerShell lines). Use it as written rather than `curl -o` or `cp` straight onto `statusline.sh`, which rewrite the file in place. Running sessions pick up the new script on their next refresh; no restart needed. When updating from a version that used the old `statusline-rate-limits` text file, the new script deletes it by itself. The settings don't change. Older settings that pass an argument, like `bash ~/.claude/statusline.sh table`, keep working because the argument is ignored.

### Replacing an older status line

If you used a different status line script before, point `statusLine.command` at `bash ~/.claude/statusline.sh` as in step 2, then delete the old script (for example an old `statusline-command.sh`) once nothing references it. Check with `grep -r statusline ~/.claude/settings*.json`.

### Uninstalling

Remove the `statusLine` block from `~/.claude/settings.json`, then delete `~/.claude/statusline.sh`, `~/.claude/statusline-rate-limits.json` (and `~/.claude/statusline-rate-limits` if an older version left it), and `~/.local/state/claude-statusline/`.

## Previewing changes

`preview.sh` renders the status line against the sample payloads in `fixtures/`, with reset and cache timestamps shifted to realistic offsets. It gives each fixture its own empty temporary state and config directories, so it never touches your real cost state or shared rate-limit file, and one fixture's rate limits never show up in the next.

```bash
./preview.sh              # all fixtures
./preview.sh full         # one fixture: real-session, full, early, or windows
PLAIN=1 ./preview.sh      # strip colors
```

- `real-session`: a payload captured from a live session
- `full`: every field populated, including worktrees
- `early`: a brand-new session, where most values are null
- `windows`: the `full` payload with Windows paths (`C:\...`), as Claude Code sends them on Windows

To check that the borders line up, every row of a fixture should have the same width: `PLAIN=1 ./preview.sh full | LC_ALL=C.UTF-8 grep '^[│╭├╰]' | LC_ALL=C.UTF-8 awk '{print length}' | sort -u` should print a single number.

`test.sh` checks how sessions share the rate limits, and that bad input can't break the status line. It runs the script as several sessions in turn (idle, active, after a usage reset, after an upgrade, with a corrupt, oversized or newer-version shared file, with a read-only config dir, and 20 at once) and checks what each one shows and what the shared file holds. It uses temporary directories, prints `all passed` or the steps that failed, and exits with an error if any did.

The field reference is the [Claude Code status line docs](https://code.claude.com/docs/en/statusline).

## Using this with an LLM assistant

If you are asking an LLM to install or modify this for you, pass it this context:

- The script file goes to `~/.claude/statusline.sh`
- The settings key is `statusLine` (inside `~/.claude/settings.json`)
- `refreshInterval` is **seconds**, not milliseconds, and must be **nested inside `statusLine`**, not at the top level of `settings.json`
- The `command` path must be absolute or use `~` (e.g. `bash ~/.claude/statusline.sh`)
- On native Windows, the `command` must call Git Bash by full path (`"\"C:/Program Files/Git/bin/bash.exe\" ~/.claude/statusline.sh"`), because a plain `bash` may start WSL. See the Windows section
- Paths in the JSON may be Windows paths with `\` separators. Code must never assume `/`, and any loop that walks up a path must be sure to end
- After editing, `settings.json` must remain valid JSON. Merge the `statusLine` block into the existing file; do not replace it
- The script reads JSON from stdin (piped from Claude Code) and writes colored text to stdout. It needs no credentials. Its only side effects are small files: the per-copy state files (under `XDG_STATE_HOME`; ones untouched for 30 days are pruned when a new copy starts) and the shared rate-limit file `statusline-rate-limits.json` (under `CLAUDE_CONFIG_DIR`, default `~/.claude`), both described above
- To install or update, download to a temporary file and `mv` it over `statusline.sh` (the command in step 1), never write it in place
- It runs every second, so changes should not add process launches per refresh; see Performance and Customization

## Customization

The script is plain bash and needs nothing beyond `jq`.

- **New fields:** add them to the single `jq` call at the top, which turns every field into a shell variable (missing values become empty strings).
- **Rows:** each cell of the table is built in `design_table` near the bottom. To add, remove, or reorder rows, edit the `V` (left column) and `V2` (right column) arrays there.
- **Colors:** ANSI codes defined once at the top.
- **Keep it fast:** helpers return their result in `REPLY` (or `PADDED`) rather than printing into `$(...)`. Call the helper, then read `REPLY`. Avoid calling external programs such as `date`, `sed` or `awk` on every refresh.

Run `./preview.sh` after any change.

## License

MIT
