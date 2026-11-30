<div align="center">

# Throt

**Run more coding agents without melting your machine.**

A resource-aware scheduler and terminal UI for local AI coding agents.

[![CI](https://github.com/cfcromn/Throt/actions/workflows/ci.yml/badge.svg)](https://github.com/cfcromn/Throt/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/cfcromn/Throt?include_prereleases&sort=semver)](https://github.com/cfcromn/Throt/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**English** | [한국어](README.ko.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tui-dark.png">
  <img alt="The throt terminal UI: stat panels, 5-minute charts, memory by owner, the agents and heavy-workload tables, and events" src="docs/images/tui-light.png" width="900">
</picture>

</div>

## Why

Coding agents spend most of their time waiting on the model. The processes they start don't wait: Gradle, Maven, Go and npm builds, Docker builds, test suites and language servers all compete for the same CPUs and memory. With a few agents at once, the machine swaps, builds slow down, and your editor stutters.

Throt watches each agent's process tree, finds the heavy work (builds, tests, container builds), and tells you which agent started it. If you turn the scheduler on, it limits how many heavy jobs run at once and runs them at background priority, so your own apps stay responsive while builds keep every core busy.

## Features

- **See who is using the machine.** Pressure, CPU, memory, swap and latency, with each agent's heavy work attributed to it, in a terminal UI or as plain text.
- **Limit heavy work.** Queue new builds past a limit and resume them when a slot frees up. The limit can adapt to how the machine copes.
- **Wait before starting.** `throt run -- CMD` and the Claude Code hook hold a build back before it allocates memory, instead of pausing it afterwards.
- **Works with your agents.** Claude Code, Codex, OpenCode, Gemini, Aider, Cursor Agent, Goose, Amp, GitHub Copilot CLI and Orca are built in, and any other agent takes a one-line rule. Agents can also ask Throt through a read-only MCP server.
- **Token and time reports.** `throt usage` sums tokens and active time per session, project or hour from Claude Code and Codex logs.
- **Safe by default.** The scheduler is off until you turn it on, and Throt never kills a process. [More below](#safety).

## Quickstart

macOS or Linux, amd64 or arm64. Replace `darwin_arm64` with your platform.

```bash
# 1. Install with the GitHub CLI and verify the checksum
V=$(gh release list -R cfcromn/Throt -L 1 --json tagName -q '.[0].tagName')
gh release download "$V" -R cfcromn/Throt -p 'throt_*_darwin_arm64.tar.gz' -p checksums.txt
shasum -a 256 --ignore-missing -c checksums.txt &&   # Linux: sha256sum
  tar -xzf throt_*_darwin_arm64.tar.gz throt throtd &&
  mkdir -p ~/.local/bin && mv throt throtd ~/.local/bin/   # must be on your PATH

# 2. Start the daemon in its own terminal. It only observes for now.
throtd

# 3. Look around from another terminal
throt           # terminal UI; q quits
throt status    # the same as plain text
throt doctor    # diagnostics
```

Then turn the scheduler on, one step at a time:

```bash
mkdir -p ~/.config/throt
# a new file; if you already have one, set scheduler.mode in it instead
[ -e ~/.config/throt/config.json ] || echo '{"scheduler": {"mode": "observe"}}' > ~/.config/throt/config.json
throt reload     # observe: log what it would do, act on nothing
throt events -f  # watch the decisions as agents' builds compete
```

When the decisions look right, set `"mode": "enforce"` and run `throt reload` again. Heavy work beyond the limit is now paused until a slot frees up. Stopping `throtd` resumes everything it paused.

To start `throtd` at login, see [Run at login](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#run-at-login). For other ways to install and for `throt update`, see [Install and update](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#install-and-update).

## Connect your agents

```bash
throt setup claude-code --write   # Claude Code: a hook that waits for a free slot, plus the MCP server
throt setup codex --write         # Codex: the MCP server and an AGENTS.md note
```

Both only add to your config and keep a `.throt-backup` of each file they change. Leave out `--write` to print the snippets instead. For any other agent, prefix heavy commands with `throt run --`:

```bash
throt run -- ./gradlew test   # waits for a slot, then runs the command as itself
```

Details: [the Claude Code hook and MCP](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#coding-agents-mcp-claude-code-hook-codex), [`throt run`](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#wait-before-starting-throt-run), and [Gradle, Maven and Docker](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#gradle-maven-and-docker).

## Commands

| Command | What it does |
|---|---|
| `throt` | Terminal UI. `throt -ko` shows it in Korean. |
| `throt status` | Pressure, resources, agents, heavy workloads and scheduler state. |
| `throt status PID` | Why a heavy workload is running, paused or queued. |
| `throt status --stats` | Per agent: CPU time, peak memory, heavy jobs and time spent waiting. |
| `throt status --idle` | Agent sessions by memory, and which ones look idle. |
| `throt usage` | Tokens and active time per agent session, project or hour. |
| `throt events [-f]` | Recent daemon events; `-f` follows new ones. |
| `throt pause PID` / `throt resume PID` | Pause or resume a heavy workload of one of your agents. |
| `throt run -- CMD` | Wait for a free heavy slot, then run `CMD`. |
| `throt config check` / `show` / `reload` | Validate, show or apply the config file. |
| `throt doctor` | Diagnostics that are safe to paste into a bug report. |
| `throt update` | Install a newer or older release. |

Every command, flag and exit code is in the [guide](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#commands).

## Configuration

The config file is optional: `~/.config/throt/config.json`.

```json
{
  "profile": "balanced",
  "scheduler": { "mode": "enforce", "heavy_limit": 3, "adaptive": false, "per_agent_limit": 1 }
}
```

| `scheduler.mode` | What happens |
|---|---|
| `off` (default) | Throt only observes. |
| `observe` | Logs what it would do, acts on nothing. |
| `enforce` | Pauses new heavy work past the limit and resumes it as slots free up. |

| Profile | Heavy limit |
|---|---|
| `performance` | Fixed at CPUs/2. |
| `balanced` (default) | Starts at CPUs/4 and grows while the machine copes. |
| `cool` | 1, and may pause one workload under critical pressure. |

`throt config check` validates the file and `throt reload` applies it without a restart. All keys: [Configuration](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#configuration).

## Safety

- **Observe before controlling.** The scheduler is off by default. Turn it on in `observe` mode first.
- **Never kills.** Throt only pauses and resumes processes, and only heavy workloads of your own agents, after checking each process's PID, start time and owner.
- **Fails open.** If `throtd` stops or crashes, your agents keep running. Stopping it resumes everything it paused; after a crash, paused work stays stopped until `throtd` starts again and resumes it from its record on disk.
- **Explains itself.** Every queue, pause and resume is an event with a reason. `throt status PID` says why.
- **Local only.** No telemetry. The only network access is `throt update`, when you run it. Throt reads executable names, never process arguments, and `throt usage` keeps only token counts and timestamps from agent logs.

Throt is not a coding agent, a container orchestrator or a cloud scheduler. See [Known limitations](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#known-limitations) for what it cannot see, such as containers inside Docker's VM.

## Documentation

- [Guide](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md): install and update, every command, the terminal UI, configuration, and [troubleshooting](https://github.com/cfcromn/Throt/blob/main/docs/GUIDE.md#troubleshooting)
- [Architecture](https://github.com/cfcromn/Throt/blob/main/docs/ARCHITECTURE.md): the scheduler, process control, benchmarks and the [compatibility policy](https://github.com/cfcromn/Throt/blob/main/docs/ARCHITECTURE.md#compatibility)
- [Security and privacy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

**Status: 1.0 release candidate** (v1.0.0-rc.2), for macOS and Linux. Nothing documented breaks within 1.x.

## License

[MIT](LICENSE)
