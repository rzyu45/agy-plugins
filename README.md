# Antigravity CLI (`agy`) Plugins

Zero-dependency productivity plugins for Google Antigravity CLI (`agy`), modeled on local Claude Code mods:

- **[`done-notify`](./done-notify)** — macOS Notification Center banner + system sound when an `agy` turn finishes, fails, asks a question (`ask_question`), or pauses waiting for user permission approval (alerts even while focused by default, with optional terminal/tab focus suppression).
- **[`token-weather`](./token-weather)** — Live three-line weather-themed `statusLine` band organized into (1) execution mode (`[default]`, `[accept-edits]`, `[auto]`, `[plan]`, `[VIM:*]`), active model, conversation name, and session metadata, (2) 5-hour & weekly model quota usage alongside Google Colab remaining compute units, and (3) context window fill tier, 8-turn sparkline, token delta, and prompt cache TTL countdown.
- **[`safe-allow`](./safe-allow)** — Smart `PreToolUse` policy guard for `/swarm` subagents and the main `agy` session that validates compound commands segment by segment and returns `allow` with `permissionOverrides` for verified safe operations while keeping destructive commands, credential accesses, and unconfigured hosts gated on `ask`.
- **[`conv-restore`](./conv-restore)** — Zero-dependency diagnostic and recovery skill for disappeared `agy` conversations covering `default-cli-project.json` workspace pollution (`#1657`), 0-step SQLite `.db` stub shadowing (`#1602`), stale or zeroed summaries, and archived annotations, with dry-run previews, automatic timestamped backups, offline finalization, and integrity verification.
- **[Maximum Context Window](#5-maximum-context-window)**, how `AGY_CLI_AUTO_COMPACT_OVERRIDE=100%` maximizes the auto-compaction threshold across all eligible models in `agy v1.5.15` and later, why percentage syntax outperforms fixed `900K` or `1M` limits, and why `"contextWindow": "900K"` in `settings.json` alone remains inactive in `v1.5.20`.

---

## Installation

Clone this repository and install any plugin with `agy plugin install`:

```bash
git clone https://github.com/rzyu45/agy-plugins.git
agy plugin install ./agy-plugins/done-notify
agy plugin install ./agy-plugins/token-weather
agy plugin install ./agy-plugins/safe-allow
agy plugin install ./agy-plugins/conv-restore
```

Verify installed plugins:

```bash
agy plugin list
```

---

## 1. `done-notify` (macOS Completion, Question & Permission Alerts)

[`done-notify`](./done-notify) wires lightweight `SessionStart`, `PreInvocation`, `PreToolUse` (`^ask_question$`), and `Stop` hooks with zero latency on auto-approved tools:

- **Turn completion & background task wakeups**: Posts `<project> · done in <duration>` (or `task done in <duration>` for reactive background task wakeups) with the live conversation name (`[<conversation>]`) and a plain-text summary of the final answer, and plays `Glass`. Resolves the owning `agy` process's launch workspace in multi-workspace sessions and reads live conversation titles from `conversation_summaries.db` and `annotations/<id>.pbtxt`.
- **`/swarm` worker `[done]` completions & `swarm_wait` handling**: Distinguishes normal `swarm_wait` parking (`TERMINAL_CUSTOM_HOOK` with no error) from genuine hook failures so coordinator waits never emit false `stopped by hook` error banners. When the coordinator processes one or more worker `[done]` reports addressed to `@coordinator` (or `@all`) before parking, posts `<project> · @<worker> done` (or `<N> workers done`) with the worker's summary and plays `Glass` (`notify_on_swarm_done=true` by default); pure launch or peer-chatter parks stay silent.
- **Turn failure or budget/step limits**: Posts `<project> · turn failed after <duration>` (or `stopped by hook` for genuine custom-hook stops) with the error summary and plays `Sosumi`.
- **Interactive question prompts (`ask_question`)**: Immediately posts `<project> · waiting for input` with the question text and plays `Ping` (`prompt_sound`) when `agy` pauses for an answer.
- **Permission confirmation prompts**: Tails the owning `agy` CLI session log and posts `<project> · waiting for permission` with `Ping` (`prompt_sound`) at the exact moment `agy` surfaces a tool confirmation dialog (unsandboxed commands, sensitive command checks, out-of-workspace file access/edits, MCP/URL/browser confirmations, `--mode default` tool approvals, or subagent approval queues). Auto-approved tools and commands covered by an existing `"Always allow"` rule never chime, and the watcher exits automatically when `agy` closes.
- **Always-on by default, with optional focus filtering**: Both `focus_mode` and `prompt_focus_mode` default to `always` so you get an audible cue even when the terminal window is focused. If you prefer silence while actively viewing the CLI, set `--set focus_mode=tab` (or `app`) to check the frontmost macOS app via `/usr/bin/lsappinfo` plus active tab/pane state for `tmux`, `Terminal.app`, `iTerm2`, `WezTerm`, and `Kitty`. Automatically skips `USER_CANCELED` turns, child subagent turns, SSH sessions, and headless `agy -p` / `acp` invocations.

### Quick Test & Configuration

Preferences persist in `~/.config/agy-done-notify/config.json` and take effect immediately without restarting `agy`:

```bash
# Test completion, /swarm worker [done], question, permission, and failure alerts
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --test
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --test --swarm-done
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --test --question
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --test --permission
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --test --error

# Inspect detected host terminal, prompt watcher status, and active config
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --status

# Common settings
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --set lang=zh
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --set sound=Glass --set prompt_sound=Ping --set error_sound=Sosumi
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --set focus_mode=always        # always (default) | tab | app
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --set prompt_focus_mode=always # always (default) | tab | app
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --set notify_on_swarm_done=true # true (default) | false
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --set show_conversation=true   # true (default) | false
python3 ~/.gemini/config/plugins/done-notify/skills/done-notify/scripts/done-notify.py --set min_duration_sec=5
```

> **macOS Notification Settings**: Banners are dispatched via `/usr/bin/osascript` (**Script Editor** in macOS `System Settings -> Notifications -> Script Editor`). Ensure **Allow Notifications** and **Play sound for notifications** are enabled there.

See [`done-notify/skills/done-notify/references/README.md`](./done-notify/skills/done-notify/references/README.md) for Chinese documentation.

---

## 2. `token-weather` (Three-Line Mode, Quota/Colab & Context Status Band)

[`token-weather`](./token-weather) renders `agy`'s live `statusLine` JSON telemetry as a default 3-line adaptive ANSI status bar (with optional 2-line and 1-line compact modes):

1. **Line 1 — Mode, model, and conversation**: Execution mode badge (`[default]`, `[accept-edits]`, `[auto]`, `[plan]`, `[VIM:*]`), active model name with reasoning effort and live state (`thinking`), active conversation name (`conversation_title`, updated immediately on `/rename`), plus subagents, background tasks, session cost, and Git branch.
2. **Line 2 — Model usage and Colab usage**: 5-hour and weekly model quota bars, percentages, pace warning (`↑`), and reset countdowns alongside Google Colab remaining compute units (`Colab 1000 CU` when idle, or `Colab 942.5 CU · 1.9/h · 1 VM` when a runtime is active, refreshed asynchronously in the background via `google-colab-cli`).
3. **Line 3 — Context usage**: Weather forecast tier, context fill percentage, progress bar, `used/window` token count, 8-turn context magnitude sparkline with net token delta, and prompt cache hit/TTL countdown.

| Context Fill | Tier (EN / ZH) | Meaning |
| :--- | :--- | :--- |
| `< 25%` | `☀ Clear` / `晴朗` | Plenty of context headroom |
| `25% – 49%` | `☁ Cloudy` / `多云` | Context accumulating normally |
| `50% – 74%` | `☂ Showers` / `阵雨` | Past halfway; watch large file reads |
| `75% – 89%` | `☇ Storm` / `雷暴` | Nearing window cap; wrap up current task |
| `>= 90%` | `↯ Compact soon` / `建议压缩` | Run `/compact` or start a fresh session |

### Activation in `agy`

Inside an interactive `agy` session, bind the status line command:

```text
/statusline ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py
```

To stack `token-weather` underneath `agy`'s built-in status bar instead of replacing it, set `"stack_with_default": true` in `~/.gemini/antigravity-cli/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py",
    "enabled": true,
    "stack_with_default": true
  }
}
```

### Preview & Configuration

Preferences persist in `~/.config/agy-token-weather/config.json`:

```bash
# Preview all 5 weather tiers (default 3-line layout, plus 2-line and 1-line options)
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --preview
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --preview --lang zh
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --preview --lines 2

# Refresh cached Google Colab compute units immediately
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --refresh-colab

# Common settings
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set lang=zh
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set lines=3                  # 3 (default) | 2 | 1
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set quota_metric=remaining   # used | remaining
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set show_colab=true          # true | false
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set colab_auth=auto          # auto | oauth2 | adc
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set colab_ttl=180            # idle cache TTL in seconds (60s when active)
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set show_mode=always         # always | non-default | off
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set show_title=true        # true | false
python3 ~/.gemini/config/plugins/token-weather/skills/token-weather/scripts/token-weather.py --set ascii=true
```

See [`token-weather/skills/token-weather/references/README.md`](./token-weather/skills/token-weather/references/README.md) for Chinese documentation.

---

## 3. `safe-allow` (PreToolUse Permission Guard for `/swarm` & CLI)

[`safe-allow`](./safe-allow) pairs a wildcard `PreToolUse` hook with a `--sync-settings` generator so both the main coordinator and `/swarm` workers auto-approve verified non-destructive operations while keeping destructive commands gated on `ask`. In `agy` `v1.5.x`, `hooks.json` runs only on the main coordinator session, while `/swarm` workers evaluate `~/.gemini/antigravity-cli/settings.json` (`Deny > Ask > Allow`) directly. Running `--sync-settings` once in a regular terminal outside `agy` compiles your active categories and local SSH allowlist into Go-RE2 `permissions.allow` and overriding `permissions.ask` rules in `settings.json`:

- **Read-only inspection (`readonly_shell`)**: Splits `&&`, `;`, and `|` pipelines and verifies every segment (such as `ls`, `rg`, `find` without `-delete`/`-exec`, `wc`, `jq`, `pdfinfo`, `pdftotext`, and read-only `git` subcommands), blocking reads against `~/.ssh`, `.env`, `*.pem`, and `*.key`.
- **Local document builds & workspace edits (`doc_and_edit`)**: Allows `write_file`/`edit_file` inside the active workspace, brain directory, or `/tmp` (protecting `.git/`, `.agents/hooks.json`, `settings.json`, and credential paths), along with workspace `latexmk` (no `-e` or `-shell-escape`), `xelatex`/`pdflatex`, `biber`, `bibtex`, `make` document targets, `pdftoppm`, `officecli`, and local `git add`/`commit`.
- **Read-only MCP & web reads (`mcp_and_web`)**: Allows `search_web`, `read_url`, `paper-search-mcp/*`, `drawio/*`, and read/search `zotero` tools while keeping mutating `zotero` tools (`delete`, `create`, `update`, `batch_update`, `merge_duplicates`) gated on `ask`.
- **Workspace Python (`workspace_python`)**: Allows `pytest`, `python3 -m py_compile|pytest|unittest|json.tool`, scripts inside the workspace or `~/.gemini/config/{skills,plugins}`, and safe non-destructive sandboxed `python3 -c` snippets.
- **Configured remote SSH (`remote_gpu_ssh`)**: Disabled for unconfigured hosts by default (`targets: []`). Once you register trusted `user@host[:port]` endpoints and POSIX write prefixes locally, safe `ssh`/`scp`/`rsync` (without `--delete` or port forwarding) against those targets are auto-allowed.
- **Red-flag hard gate**: Even inside the sandbox and inside generated `settings.json` rules (`Ask > Allow`), `rm`, `sudo`, `sed -i`, `rsync --delete`, `git push`, `git reset --hard`, `git clean`, package installs (`pip`/`conda`/`brew`), and `curl | sh` pipelines always return `ask`.

### Configuration, `--sync-settings` & Dry-Run Inspection

Preferences persist in `~/.config/agy-safe-allow/config.json` (mode `0600`), and recent hook decisions are logged to `/tmp/agy-safe-allow-<uid>/audit.jsonl`:

```bash
# Inspect status, active config, and decision counts
python3 ~/.gemini/config/plugins/safe-allow/skills/safe-allow/scripts/safe-allow.py --status

# View recent prompts that remained gated on ask
python3 ~/.gemini/config/plugins/safe-allow/skills/safe-allow/scripts/safe-allow.py --recent --ask-only

# Dry-run a command check
python3 ~/.gemini/config/plugins/safe-allow/skills/safe-allow/scripts/safe-allow.py --check-cmd "cd docs && make pdf" --bypass-sandbox

# Register an authorized remote SSH host and remote write prefix locally
python3 ~/.gemini/config/plugins/safe-allow/skills/safe-allow/scripts/safe-allow.py --add-ssh-target alice@gpu-server.example:2222 --add-ssh-prefix /data/alice

# Compile rules into ~/.gemini/antigravity-cli/settings.json for /swarm workers (run outside agy)
python3 ~/.gemini/config/plugins/safe-allow/skills/safe-allow/scripts/safe-allow.py --sync-settings

# Preview merged settings.json without writing
python3 ~/.gemini/config/plugins/safe-allow/skills/safe-allow/scripts/safe-allow.py --print-settings

# Optional scope or category toggles (re-run --sync-settings after changing categories)
python3 ~/.gemini/config/plugins/safe-allow/skills/safe-allow/scripts/safe-allow.py --set scope=subagents_only
python3 ~/.gemini/config/plugins/safe-allow/skills/safe-allow/scripts/safe-allow.py --set remote_gpu_ssh=false
```

See [`safe-allow/skills/safe-allow/references/README.md`](./safe-allow/skills/safe-allow/references/README.md) for Chinese documentation.

---

## 4. `conv-restore` (Diagnose & Restore Disappeared Conversations)

[`conv-restore`](./conv-restore) provides a zero-dependency Python 3 recovery CLI and skill for diagnosing and restoring disappeared Antigravity CLI (`agy`) conversations across all four known failure modes:

- **Mode A (`default-cli-project.json` workspace pollution, upstream `#1657`)**: Detects stale `projectResources.resources[].folderUri` entries that sort ahead of real project URIs and hide them in `/resume`, strips the polluter URI from `trajectory_metadata_blob` (Protobuf wire-validated before any write) and `conversation_summaries.db` / `conversations_fts`, preserves genuine single-workspace conversations untouched, skips legacy `.pb`-only conversations safely, and removes stale `jetbox_summaries_proto.pb` + `cache/conversation_metadata.json` offline so `reconcile_summaries.go` rebuilds clean summaries natively.
- **Mode B (0-step `.db` stub shadowing `.pb`, upstream `#1602`)**: Detects verified empty `<cid>.db` stubs (`steps == 0`, `trajectory_meta == (0, 0)`, empty `trajectory_metadata_blob`) beside non-empty `<cid>.pb` files in both CLI and Hub stores, isolates them into `<backup>/stub_dbs/` (never deleting transcripts or `.pb` blobs), and clears stale summary caches for native recovery.
- **Mode C (stale, missing, or zeroed summaries)**: Flags healthy `.db` or `.pb` conversations missing from `conversation_summaries.db` or stuck at `step_count = 0` / `0001-01-01` and clears stale caches so the next launch rebuilds accurate summaries.
- **Mode D (archived annotations)**: Lists conversations marked `archived: true` in `annotations/<cid>.pbtxt` and optionally unarchives explicitly selected IDs via `ConversationService/UpdateConversation`.

### Usage, Safety Guards & Disabling

All read-only scans copy SQLite `.db`/`-wal`/`-shm` files into a temporary directory first. Writes create an automatic timestamped backup under `/tmp/agy-conv-restore-backup-<YYYYMMDD_HHMMSS>/`, enforce `PRAGMA integrity_check`, and refuse full offline edits while any `agy` process is running:

```bash
SCRIPT=~/.gemini/config/plugins/conv-restore/skills/conv-restore/scripts/conv-restore.py

# 1. Read-only diagnosis across all 4 modes
python3 "$SCRIPT" --diagnose

# 2. Dry-run preview (optionally targeting an explicit polluter path or URI)
python3 "$SCRIPT" --dry-run --strip-uri /path/to/polluter-project

# 3. Full offline restore (run in a regular terminal after exiting all agy sessions)
python3 "$SCRIPT" --restore

# 4. Partial live restore of inactive .db files while inside agy, then offline finalize after exit
python3 "$SCRIPT" --restore --live-inactive-only
python3 "$SCRIPT" --finalize

# 5. Verify SQLite/FTS5 integrity and zero remaining anomalies (optional /tmp agy --hub staging check)
python3 "$SCRIPT" --verify
python3 "$SCRIPT" --verify --verify-staging

# 6. Disable or uninstall once agy fixes the bug upstream
agy plugin disable conv-restore
agy plugin enable conv-restore
agy plugin uninstall conv-restore
```

See [`conv-restore/skills/conv-restore/references/README.md`](./conv-restore/skills/conv-restore/references/README.md) for Chinese documentation.

---

## 5. Maximum Context Window

Although large-window models advertise up to 1,000,000 or 1,048,576 tokens of context capacity, `agy` triggers automatic conversation compaction from `CheckpointConfig.MaxTokenLimit`, which defaults to roughly 500,000 to 512,000 tokens in the server model catalog. Starting in `agy v1.5.15`, verified on `v1.5.20`, the `AGY_CLI_AUTO_COMPACT_OVERRIDE` environment variable applies to all eligible models, including `Gemini 4 Neon`, `Gemini 4 Carbon`, `Gemini 4 Hydrogen`, `Gemini 4 Argon`, two-model `Orchestrator` sessions, and third-party Claude models. Accepted formats are raw integer token counts such as `700000`, decimal `K` or `M` shorthands such as `800K` or `0.5M`, and percentages such as `80%` or `100%` up to the active model's context window.

### Recommended Setup with `AGY_CLI_AUTO_COMPACT_OVERRIDE=100%`

Set `AGY_CLI_AUTO_COMPACT_OVERRIDE="100%"` in shell startup files so every fresh `agy` session inherits the maximum allowed compaction ceiling automatically.

```bash
# Persist in ~/.zshenv so interactive, non-interactive, login, SSH, and IDE zsh sessions all inherit it
cat <<'EOF' >> ~/.zshenv

# Antigravity CLI (agy v1.5.15+): maximize auto-compaction threshold across all eligible models
export AGY_CLI_AUTO_COMPACT_OVERRIDE="100%"
EOF

# Mirror in ~/.bash_profile (or ~/.bashrc on Linux) for bash sessions
cat <<'EOF' >> ~/.bash_profile

# Antigravity CLI (agy v1.5.15+): maximize auto-compaction threshold across all eligible models
export AGY_CLI_AUTO_COMPACT_OVERRIDE="100%"
EOF

# One-shot invocation examples with percentage, decimal shorthand, or raw token count
AGY_CLI_AUTO_COMPACT_OVERRIDE=100% agy
AGY_CLI_AUTO_COMPACT_OVERRIDE=800K agy
AGY_CLI_AUTO_COMPACT_OVERRIDE=700000 agy
```

Using `100%` is strictly better than a fixed `900K` or `1M` value for three reasons verified directly against the `v1.5.20` ARM64 binary.

- **Fixed values above a model's window silently fail.** In `store.AutoCompactOverride` and `parseOverrideTokens`, `K` means `1,000` decimal and `M` means `1,000,000` decimal. Whenever a fixed count exceeds `effectiveMaxTokens`, `AutoCompactOverride` returns an empty string `""` instead of clamping, causing `agy` to fall back silently to the server default around `512K`. A fixed `900K` or `1M` setting therefore ceases to take effect on `200K` or `512K` models, and a fixed `1M` value leaves `48,576` tokens unused on `1,048,576`-token models.
- **Percentage syntax scales to every model and `Orchestrator` pair.** `store.AutoCompactOverride` explicitly accepts `0 < pct <= 100` via `math/big.Rat` and computes `floor(pct * effectiveMaxTokens / 100)`. For two-model `Orchestrator` sessions, `store.(*Store).effectiveMaxTokens` takes `min(planner.MaxTokens, executor.MaxTokens)`, so `100%` tracks the exact maximum valid window without exceeding it.
- **Downstream clamping prevents validation errors.** In `config.clampAndValidateConfig`, `agy` unconditionally invokes `utils.ClampCheckpointConfigForModelInfo` before `config.validateConfig`, clamping `CheckpointConfig.MaxTokenLimit` to `ModelInfo.MaxTokens - ModelInfo.MaxOutputTokens`, and taking the minimum with `summaryModelInfo.MaxTokens - summaryModelInfo.MaxOutputTokens` when a separate summary model applies. Setting `100%` reaches the highest permissible pre-turn ceiling for each model with zero validation errors.

### Using `agy` Inside `tmux`

A long-lived `tmux` server caches the environment from when the server first started, and its default `update-environment` list omits `AGY_CLI_AUTO_COMPACT_OVERRIDE`. Any pane that launches `agy` directly without a login shell never sources `~/.zshenv` and therefore misses the override.

```bash
# Update the running tmux server immediately without disturbing existing sessions
tmux set-environment -g AGY_CLI_AUTO_COMPACT_OVERRIDE "100%"

# Persist across future tmux server restarts in ~/.tmux.conf
cat <<'EOF' >> ~/.tmux.conf
set-option -ga update-environment "AGY_CLI_AUTO_COMPACT_OVERRIDE"
EOF
tmux source-file ~/.tmux.conf
```

Restart any already-running `agy` panes so newly spawned processes inherit the updated environment.

### Verifying Active Shell and Real `>512K` Session Behavior

After adding the export to `~/.zshenv` and `~/.bash_profile`, verify that fresh shells propagate the variable and that a newly launched `agy` session displays the active override.

```bash
zsh -lc 'echo "$AGY_CLI_AUTO_COMPACT_OVERRIDE"'
bash -lc 'echo "$AGY_CLI_AUTO_COMPACT_OVERRIDE"'
```

Both commands should print `100%`. Inside a newly started interactive `agy` session, run `/context` and `/model` to confirm the resolved token threshold.

- **Capacity header in `/context`.** Displays an auto-compaction threshold row matching `Auto-compact at <N> tokens (overridden by AGY_CLI_AUTO_COMPACT_OVERRIDE=100%)`.
- **Override indicator in `/model`.** Displays `overridden by AGY_CLI_AUTO_COMPACT_OVERRIDE=100% (<resolved>)`.
- **Status bar compatibility.** [`token-weather`](#2-token-weather-three-line-mode-quotacolab--context-status-band) reads `context_window.context_window_size` and `used_percentage` dynamically from `agy`'s `statusLine` JSON payload, so no plugin code changes are required.

To confirm real context retention beyond `512K` rather than display-only UI text, check the on-disk session transcript. `/context` prints the unclamped client target such as `1.0M` rather than the clamped `MaxTokens - MaxOutputTokens` ceiling, and `token-weather`'s denominator reads `context_window.context_window_size`, which always shows the model's advertised maximum window even when compaction falls back to `512K`. Authoritative server-returned prompt usage lives in `~/.gemini/antigravity-cli/brain/<conversation_id>/.system_generated/logs/transcript.jsonl`, where each `PLANNER_RESPONSE` entry records `input_tokens + cache_read_tokens` and each auto-compaction writes a `CHECKPOINT` entry, reflected live in `token-weather`'s `used_percentage` numerator.

```bash
T=$(ls -t ~/.gemini/antigravity-cli/brain/*/.system_generated/logs/transcript.jsonl | head -n 1)
jq -r 'select(.type=="PLANNER_RESPONSE" or .type=="CHECKPOINT") | "step=\(.step_index)\ttype=\(.type)\tmodel=\(.model // "-")\tprompt_total=\((.input_tokens // 0) + (.cache_read_tokens // 0))\t(in=\(.input_tokens // 0), cache=\(.cache_read_tokens // 0), out=\(.output_tokens // 0))"' "$T" | tail -n 20
rg -n '"type":"CHECKPOINT"' "$T" || echo "NO_COMPACTION"
```

Observing `prompt_total` climb past `550,000` with no `CHECKPOINT` entry confirms that compaction moved past the `512K` server default.

An empirical check on `agy v1.5.20` with `Gemini 4 Neon (XHigh)` and `AGY_CLI_AUTO_COMPACT_OVERRIDE=100%` confirms real context retention beyond the `512K` server default.

| Check | Measured Input Tokens | Outcome |
| :--- | :--- | :--- |
| Interactive recall test | `774,487` | No compaction, all 3 scattered random markers recalled |
| Batch normal reply | `797,673` | No compaction, normal reply completed |
| Batch incremental load | `824,315` | Auto-compaction triggered on summary request |
| Interactive incremental load | `844,326` | Auto-compaction triggered on summary request, next normal reply dropped to `39,642` |

In the two triggered rows, `824,315` and `844,326` are the server-reported input token counts of the compaction summary request itself rather than a fixed universal threshold. A single normal turn can complete at `797,673` real input tokens while the next turn compacts because `DefaultSerializer.serialize` checks `prefixTokens + deltaTokens` before each turn using `ByteApproximationTokenCounter` with `ceil(len(bytes) / 3)`, so dense-token inputs can push one turn's real server usage slightly past the pre-turn clamp before the following turn trips compaction.

### Why `"contextWindow": "900K"` in `settings.json` Alone Is Not Enough

ARM64 binary inspection of `agy v1.5.20` explains both why `AGY_CLI_AUTO_COMPACT_OVERRIDE` works across all eligible models starting in `v1.5.15` and why `settings.json` alone compacts around `512K`.

- **Override evaluated before legacy model gates.** In `v1.5.10`, `store.(*Store).ContextWindow` enforced a single-element `["Gemini 4 Argon"]` whitelist before reading `AGY_CLI_AUTO_COMPACT_OVERRIDE`, so non-Argon models ignored the environment variable. Starting in `v1.5.15`, verified in `v1.5.20`, `store.(*Store).AutoCompactWindow` calls `store.(*Store).effectiveMaxTokens` and `store.AutoCompactOverride` first, ahead of both the legacy `["Gemini 4 Argon"]` whitelist and the `v1.5.19` `512K` default branch for `gemini_api_key` sessions.
- **Unwired `"context-window-options"` feature flag on `settings.json` presets.** In `v1.5.20`, `store.(*Store).ContextWindowChoice` has zero callers across the entire binary because the `"context-window-options"` feature flag remains unwired in production backends. Setting `"contextWindow": "900K"` in `settings.json` without `AGY_CLI_AUTO_COMPACT_OVERRIDE` therefore falls back to the server default.

### Forward-Compatible `settings.json` Preset Tiers

Keeping `"contextWindow": "900K"` in `~/.gemini/antigravity-cli/settings.json` on macOS or Linux, or `%USERPROFILE%\.gemini\antigravity-cli\settings.json` on Windows, passes schema validation cleanly and stays ready for when `"context-window-options"` is enabled in a future release.

```json
{
  "$schema": "https://antigravity.google/schemas/v1/settings.json",
  "contextWindow": "900K"
}
```

Verified against `backend.ParsePresetContextWindow`, `backend.ContextWindow.MaxTokenLimit`, `backend.ContextWindow.QuotaMultiplier`, and `model.renderQuotaNote` in `v1.5.20`, the preset table defines three valid strings.

| `"contextWindow"` | `MaxTokenLimit` | `/model` UI Quota Note |
| :--- | :--- | :--- |
| `"256K"` | `256,000` | Baseline with no extra note |
| `"512K"` | `512,000` | `about 1.3x quota per turn` |
| `"900K"` | `900,000` | `about 1.8x quota per turn` |

- **Valid preset enum.** Write `"900K"` rather than `"1M"`, because `"1M"` is rejected by `ParsePresetContextWindow` and falls back to `"256K"`.
- **System write-protection boundary.** Edit `~/.gemini/antigravity-cli/settings.json` from a regular terminal outside `agy`, because `agy` blocks agent `write_file` and `edit_file` calls on `settings.json`.
- **CLI `--settings` flag.** Omit `"$schema"` when passing inline JSON to `agy --settings '{...}'` because the CLI flag rejects unknown keys, whereas `"$schema"` loads cleanly from `settings.json` on disk.
- **Quota multiplier note.** In `v1.5.20`, both `backend.ContextWindow.QuotaMultiplier` and `backend.(*ContextWindow).QuotaMultiplier` have zero callers across the binary. Setting `AGY_CLI_AUTO_COMPACT_OVERRIDE` therefore does not trigger the `1.3x` or `1.8x` quota multiplier strings shown in the preset table, and actual quota deduction is settled server-side from token usage.

Run this snippet in a regular terminal to create or update `~/.gemini/antigravity-cli/settings.json` atomically while preserving all existing fields and validating the resulting JSON.

```bash
python3 -c '
import json, os, tempfile
p = os.path.expanduser("~/.gemini/antigravity-cli/settings.json")
os.makedirs(os.path.dirname(p), exist_ok=True)
d = json.load(open(p, "r", encoding="utf-8")) if os.path.exists(p) else {}
merged = {
    "$schema": "https://antigravity.google/schemas/v1/settings.json",
    **d,
    "contextWindow": "900K",
}
fd, tmp = tempfile.mkstemp(dir=os.path.dirname(p), suffix=".tmp")
with os.fdopen(fd, "w", encoding="utf-8") as f:
    json.dump(merged, f, ensure_ascii=False, indent=2)
    f.write("\n")
os.replace(tmp, p)
' && python3 -m json.tool ~/.gemini/antigravity-cli/settings.json
```

### Known Caveats

- **Unsupported launch paths.** `agy acp`, tracked in upstream issue `#1812`, and Remote Control browser-originated turns, tracked in upstream issue `#1991`, bypass terminal override attachment. Interactive terminal sessions and headless `stream-json` invocations honor `AGY_CLI_AUTO_COMPACT_OVERRIDE`.
- **Clamped ceiling, summary budget, and empirical triggers.** Both `utils.ClampCheckpointConfigForModelInfo` and `hooks.NewContextSummaryHook` clamp the compaction ceiling to `ModelInfo.MaxTokens - ModelInfo.MaxOutputTokens`, and take the minimum with `summaryModelInfo` when applicable. `DefaultSerializer.serialize` never subtracts `MaxCheckpointTokens`, equal to `0.15 * MaxTokenLimit`, from the conversation budget. That field only caps the serialized checkpoint summary size, such as `147,456` tokens under a `983,040` static ceiling. While the binary's static fallback `defaultmodels.GeminiModelInfo` defines `1,048,576 - 65,536 = 983,040` tokens, live `loadCodeAssist` metadata for `Gemini 4 Neon (XHigh)` places the observed pre-turn compaction ceiling in `(775K, 797K]` across both local empirical runs, tracked in [google-antigravity/antigravity-cli#2028](https://github.com/google-antigravity/antigravity-cli/issues/2028), and upstream issue `#1953` Run B, consistent with a live `MaxOutputTokens` of `262,144` yielding `1,048,576 - 262,144 = 786,432` tokens. Upstream issue `#1953` Run A on `v1.5.18` also documented fallback to around `512K` after a mid-session resume or model-catalog refresh.
- **Gemini API key sessions in `v1.5.19` and later.** When `AGY_CLI_AUTO_COMPACT_OVERRIDE` is unset, `gemini_api_key` sessions default to a `512K` auto-compaction threshold on models whose `MaxTokens` exceeds `512,000`. Setting `AGY_CLI_AUTO_COMPACT_OVERRIDE` overrides this default because `AutoCompactWindow` evaluates the environment variable first.

### Local Binary Verification on macOS ARM64

The read-only script below resolves Go symbols dynamically from the `gopcln` section of your installed `agy` binary with zero hardcoded virtual addresses. It checks four properties on macOS ARM64 `agy v1.5.15` and later, namely that `AutoCompactWindow` calls `effectiveMaxTokens` and `AutoCompactOverride` before `ModelEffortDisplay`, that `clampAndValidateConfig` calls `ClampCheckpointConfigForModelInfo` before `validateConfig`, that `ContextWindowChoice` has zero callers, and that `QuotaMultiplier` has zero callers.

```bash
/usr/bin/python3 -c '
import os, shutil, struct

agy_path = os.path.realpath(
    shutil.which("agy")
    or next(
        (p for p in (os.path.expanduser("~/.local/bin/agy"), "/Users/Shared/agy") if os.path.exists(p)),
        os.path.expanduser("~/.local/bin/agy"),
    )
)
with open(agy_path, "rb") as f:
    b = f.read()

ncmds = struct.unpack_from("<I", b, 16)[0]
off, secs = 32, {}
for _ in range(ncmds):
    cmd, cmdsize = struct.unpack_from("<II", b, off)
    if cmd == 0x19:
        seg = b[off+8:off+24].split(b"\x00")[0].decode()
        nsects = struct.unpack_from("<I", b, off+64)[0]
        for i in range(nsects):
            so = off + 72 + i * 80
            sec = b[so:so+16].split(b"\x00")[0].decode()
            va, sz = struct.unpack_from("<QQ", b, so+32)
            fo = struct.unpack_from("<I", b, so+48)[0]
            secs[(seg, sec)] = (va, sz, fo)
    off += cmdsize

t_va, t_sz, t_fo = secs[("__TEXT", "__text")]
_, _, p_fo = next(v for (_, sec), v in secs.items() if "gopcln" in sec)
nfunc, _, text_start, funcname_off, _, _, _, pcln_off = struct.unpack_from("<8Q", b, p_fo + 8)
base = text_start or t_va
ftab = p_fo + pcln_off

syms, by_addr = {}, {}
for i in range(nfunc):
    entry_off, func_off = struct.unpack_from("<II", b, ftab + i * 8)
    name_off = struct.unpack_from("<i", b, ftab + func_off + 4)[0]
    ns = p_fo + funcname_off + name_off
    name = b[ns:b.index(b"\x00", ns)].decode("utf-8", "replace")
    next_off = struct.unpack_from("<I", b, ftab + (i + 1) * 8)[0]
    start, end = base + entry_off, base + next_off
    syms[name] = (start, end)
    by_addr[start] = name

def bl_calls(start, end):
    calls = []
    for va in range(start, end, 4):
        insn = struct.unpack_from("<I", b, t_fo + (va - t_va))[0]
        if (insn >> 26) == 0b100101:
            imm = insn & 0x3ffffff
            if imm & 0x2000000:
                imm -= 1 << 26
            tgt = by_addr.get(va + imm * 4, "")
            if "jetski" in tgt:
                calls.append((hex(va), tgt.split("/")[-1]))
    return calls

acw = next((k for k in syms if k.endswith(".(*Store).AutoCompactWindow")), None) or next((k for k in syms if k.endswith(".(*Store).ContextWindow")), None)
cvc = next((k for k in syms if k.endswith(".clampAndValidateConfig")), None)
watch_syms = [
    k for k in syms
    if k.endswith(".(*Store).ContextWindowChoice")
    or k.endswith(".ContextWindow.QuotaMultiplier")
    or k.endswith(".(*ContextWindow).QuotaMultiplier")
]
callers_by_addr = {syms[k][0]: [] for k in watch_syms}
for p in range(t_fo, t_fo + t_sz, 4):
    insn = struct.unpack_from("<I", b, p)[0]
    if (insn >> 26) == 0b100101:
        imm = insn & 0x3ffffff
        if imm & 0x2000000:
            imm -= 1 << 26
        tgt = (t_va + p - t_fo) + imm * 4
        if tgt in callers_by_addr:
            callers_by_addr[tgt].append(hex(t_va + p - t_fo))

print("binary:", agy_path)
if acw:
    print(acw.split("/")[-1], hex(syms[acw][0]), "calls:", bl_calls(*syms[acw]))
if cvc:
    print(cvc.split("/")[-1], hex(syms[cvc][0]), "calls:", bl_calls(*syms[cvc]))
for k in sorted(watch_syms):
    addr = syms[k][0]
    print(k.split("/")[-1], hex(addr), "callers:", callers_by_addr[addr])
'
```

See [`docs/max-context-window_zh.md`](./docs/max-context-window_zh.md) for Chinese documentation.

---

## License

[MIT](./LICENSE)
