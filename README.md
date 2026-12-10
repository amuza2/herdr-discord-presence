# Herdr Discord Presence

Shows the focused Herdr folder and whether an agent is running in Discord Rich Presence.

<img width="447" height="185" alt="image" src="https://github.com/user-attachments/assets/24324ce8-e10e-4b71-b0b2-e81593eda0c0" />


## Setup

1. Create a Discord application at <https://discord.com/developers/applications>.
2. Upload every PNG in `assets/discord/` under **Rich Presence → Art Assets**, using the
   filename without `.png` as its asset key (`pi.png` → `pi`).
3. Install the plugin (Herdr clones it, runs `cargo build --release`, and registers it; the
   default application ID is already configured):

   ```sh
   herdr plugin install AndrewGlez/herdr-discord-presence
   herdr plugin enable local.discord-presence
   ```

   Update later with `herdr plugin update local.discord-presence`. When developing from a
   local checkout instead, build it yourself and link it:

   ```sh
   cargo build --release
   herdr plugin link ~/herdr-discord-presence
   ```

The startup hook runs after Herdr restores its session and polls every five seconds.
Discord must be running locally. Set `HERDR_DISCORD_INTERVAL` to change the interval.
Set `HERDR_DISCORD_CLIENT_ID` to override the default application ID.

The large image uses the selected agent asset; the small badge uses its state asset. Upload
all 21 PNGs in `assets/discord/` to the same Discord application.

The icons are original Herdr artwork, using Cord.nvim's `default/dark` PNGs as references
for dark framing, glyph scale, and palette. The published pack contains PNGs, not an agent
SVG; no Cord artwork is included. Reference: [vyfor/icons](https://github.com/vyfor/icons).

To start it visibly in a Herdr pane while testing:

```sh
herdr plugin pane open --plugin local.discord-presence --entrypoint presence --placement split --focus
```

The plugin is single-instance: its startup hook owns Discord presence. A second pane or
startup attempt exits instead of overwriting the active Discord activity.

On Linux and macOS, the running presence process detects a newer
`target/release/herdr-discord-presence` binary on its next heartbeat, then re-execs it.
Run `cargo build --release`; no manual process restart is needed. The elapsed timestamp is retained.

When the focused pane runs `lazygit`, presence shows `Lazygit · Git UI` instead of an
agent state. It includes the current branch, commit count, changed-file count, and upstream
ahead/behind numbers when available. It also detects `opencode` directly from foreground process information,
even if Herdr's agent record has not appeared yet. For active OpenCode sessions, it also
queries the local OpenCode SQLite backend for child sessions with running parts or
in-progress assistant messages, showing their count and aggregate token use.


For a working Pi agent, presence also reads its local session JSONL and shows the latest
model and request context size (for example, `pi · working · gpt-5.6-terra · ctx 72.9k`).
This is local-only.

OMP (`omp`) sessions are detected the same way as OpenCode: from the foreground process
information even before the Herdr agent record appears. Active OMP sessions reuse the same
session JSONL parser as Pi, so working presence includes the latest model and context size
(for example, `omp · working · gpt-5.6-terra · ctx 72.9k`), and ready/idle state stays
distinguishable from a generic terminal. Its large image uses the `omp` asset; the small
badge shows the current Herdr state.

Presence uses the matching agent asset as the large image and the state asset as the small
badge. Agent keys are `pi`, `omp`, `opencode`, `claude`, `codex`; `copilot`, `gemini`,
`cursor`, `grok`, `qwen`; `kimi`, `devin`, `droid`, `lazygit`, `terminal`; unknown agents
use `agent`. State keys are `working`, `blocked`, `done`, `idle`, and `git` for Lazygit.
Agent names remain in the text labels, which keep their existing emojis (`🤖` pi/omp,
`🟩` opencode, `✳️` claude, `⚡` codex, `🐙` copilot, `🛸` grok, …); folder/branch labels
remain `📁` and `🌿`.

OMP/Pi subagents are read from the parent session's sibling directory
(`<session-stem>/*.jsonl`) and collapsed into a count, not listed individually —
finished subagents (trailing `session_exit`) are omitted. The line shows the total plus a
per-state breakdown only for states that are present (`⏳` working, `⚠️` blocked, `💤` idle).
For example:
`🤖 omp · ⚙️ working · deepseek-v4.1-flash · ctx 288.0k · 🧩 3 · ⏳3`.

Ready agent status includes the total number of open Herdr panes.

## Development

Run `HERDR_DISCORD_CLIENT_ID=... cargo run --release` to test outside Herdr. Unlink with:

```sh
herdr plugin unlink local.discord-presence
```
