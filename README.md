# Claude Code Usage Dashboard

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square)](https://www.python.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-stdlib%20only-black?style=flat-square)](#requirements)

Claude Code writes detailed transcript logs locally, but the built-in product UI only exposes a small slice of that usage. This project turns those local logs into a fast, local dashboard so you can inspect sessions, token volume, cache behavior, project activity, and estimated API-equivalent cost over time.

It is intentionally simple:

- no Python packages to install
- no cloud backend
- no telemetry
- no browser build step
- no Docker requirement

It works well for people using Claude Code through the CLI, editor integrations, and dispatched local sessions who want a durable view of how they are actually using the tool.

![Claude Code Usage Dashboard](docs/screenshot.png)

The screenshot above shows the current dashboard layout: model filters, time-range controls, headline counters, daily token activity, model and project breakdowns, cost tables, and recent session history.

## Table of Contents

- [Why This Exists](#why-this-exists)
- [What You Get](#what-you-get)
- [What It Tracks](#what-it-tracks)
- [What It Does Not Track](#what-it-does-not-track)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Dashboard Walkthrough](#dashboard-walkthrough)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [Cost Estimates](#cost-estimates)
- [Running It as a Background Service](#running-it-as-a-background-service)
- [Privacy and Security](#privacy-and-security)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Project Structure](#project-structure)
- [Limitations](#limitations)
- [License](#license)
- [Credits](#credits)

## Why This Exists

Claude Code logs a lot of useful information locally:

- session IDs
- timestamps
- models used
- input and output token counts
- prompt-cache reads and writes
- working directories
- tool-use metadata

That information is enough to answer questions like:

- Which projects consume the most tokens?
- Which model families are doing the most work?
- How much of my activity is coming from cache reads?
- What did my last 7, 30, or 90 days look like?
- Which sessions were the most expensive?
- What is my rough API-equivalent spend, even if I am actually on a Pro or Max plan?

This dashboard is meant to answer those questions locally and immediately, without shipping your transcripts anywhere else.

## What You Get

- Incremental scanner for Claude Code JSONL transcript files
- SQLite-backed local database for fast repeated queries
- Local web dashboard with no build step
- Daily token charts across full history
- Breakdown by model and by project
- Estimated cost table by model and by project
- Recent sessions table with duration, model, token counts, and estimated cost
- CSV export for filtered sessions and projects
- Manual rescan button in the dashboard
- Support for both standard Claude project logs and the Xcode Claude integration directory when present
- Long-running dashboard hardening for local reliability:
  - threaded HTTP server
  - timeout handling for slow or stalled clients
  - SQLite busy timeout and WAL mode to reduce read/write contention

## What It Tracks

This tool reads local Claude Code transcript files and aggregates assistant usage records that contain token counts.

Supported local sources include:

- Claude Code CLI sessions
- VS Code and editor-driven Claude Code sessions that write local transcripts
- Dispatched local Claude Code sessions
- Xcode Claude integration transcripts, when that directory exists

Tracked metrics include:

- input tokens
- output tokens
- cache creation tokens
- cache read tokens
- model name
- session count
- turn count
- project name inferred from working directory
- session duration inferred from first and last timestamps

## What It Does Not Track

This project can only report on data that exists locally.

Notably, it does not capture:

- server-only cowork sessions that do not write local JSONL transcripts
- exact subscription billing for Claude Pro or Max
- conversations or usage from tools that do not log Claude Code transcript files locally
- non-Anthropic model costs as real billing estimates

If a model name does not map to an Anthropic family such as `opus`, `sonnet`, or `haiku`, it is shown in the dashboard but excluded from estimated cost calculations.

## Requirements

- Python 3.8 or newer
- A local Claude Code installation that writes transcript logs
- A modern browser to view the dashboard

Python dependencies:

- none beyond the standard library

Frontend dependencies:

- the dashboard loads Chart.js from a CDN at runtime

If you are already using Claude Code, you almost certainly have everything you need.

## Quick Start

### macOS / Linux

```bash
git clone https://github.com/sudoshi/claude-usage.git
cd claude-usage
python3 cli.py dashboard
```

### Windows

```powershell
git clone https://github.com/sudoshi/claude-usage.git
cd claude-usage
python cli.py dashboard
```

That command will:

1. scan your local Claude Code transcript files
2. update the SQLite database at `~/.claude/usage.db`
3. launch the dashboard server
4. open the dashboard in your browser

By default the dashboard binds to `localhost:8080`.

## Usage

> On macOS and Linux, use `python3` in place of `python` unless your system already maps `python` to Python 3.

### Scan transcripts into the database

```bash
python3 cli.py scan
```

This scans known transcript directories, parses new or changed JSONL files, and updates `~/.claude/usage.db`.

### Show today's usage in the terminal

```bash
python3 cli.py today
```

Useful when you want a quick text summary without opening the browser.

### Show all-time statistics in the terminal

```bash
python3 cli.py stats
```

This prints:

- total sessions
- total turns
- input and output tokens
- cache read and cache creation totals
- estimated all-time cost
- by-model breakdown
- top projects

### Start the web dashboard

```bash
python3 cli.py dashboard
```

### Use a custom host and port

```bash
HOST=127.0.0.1 PORT=10123 python3 cli.py dashboard
```

### Scan a custom transcript directory

```bash
python3 cli.py scan --projects-dir /path/to/transcripts
python3 cli.py dashboard --projects-dir /path/to/transcripts
```

### Re-scan from inside the dashboard

Use the `Rescan` button in the upper-right corner of the dashboard when you want to rebuild from the source transcript files without dropping back to the terminal.

## Dashboard Walkthrough

The dashboard is designed to answer both high-level and forensic questions.

### Model filters and range controls

At the top of the page you can:

- include or exclude models individually
- select all or clear all model filters
- switch between `7d`, `30d`, `90d`, and `All`

This lets you isolate specific model families or compare a recent period with your full history.

### Summary cards

The top summary row gives an immediate overview of the selected range:

- sessions
- turns
- input tokens
- output tokens
- cache read tokens
- cache creation tokens
- estimated cost

This is the fastest way to answer "what happened this week?" or "how big is my overall footprint?"

### Daily Token Usage chart

The large stacked chart shows day-by-day usage over time. It separates:

- input
- output
- cache read
- cache creation

This is often the best chart for spotting spikes, unusually heavy coding sessions, or large cache-driven workloads.

### By Model chart

The donut chart shows how your filtered workload is distributed across model families or exact model variants.

It is useful for answering:

- which model I rely on most
- whether I am shifting from Sonnet to Opus
- how much of my work is still going through older model variants

### Top Projects by Tokens

The project chart highlights the working directories consuming the most tokens.

This is especially helpful when you use Claude Code across many repositories and want to identify:

- your most active repo
- where the heaviest output volume is occurring
- which projects justify optimization or caching attention

### Cost by Model

The model cost table provides sortable detail by model:

- turns
- input tokens
- output tokens
- cache reads
- cache creation
- estimated cost

### Recent Sessions

The recent sessions table shows session-by-session activity with:

- session ID prefix
- inferred project name
- last active timestamp
- session duration
- model
- turns
- input and output totals
- estimated cost

This is useful when you need to pinpoint a specific costly or long-running session.

### CSV Export

The dashboard exports filtered data directly to CSV for:

- sessions
- projects

This makes it easy to do spreadsheet analysis or archive point-in-time snapshots.

## Configuration

### Default data locations

The scanner checks these locations by default:

- `~/.claude/projects`
- `~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig/projects`

If a directory does not exist on the current machine, it is skipped automatically.

### Default database location

The local SQLite database lives at:

```text
~/.claude/usage.db
```

### Default dashboard address

The dashboard defaults to:

```text
http://localhost:8080
```

You can override that with:

- `HOST`
- `PORT`

Example:

```bash
HOST=127.0.0.1 PORT=10123 python3 cli.py dashboard
```

### Incremental scanning behavior

The scanner records:

- file path
- modification time
- processed line count

This makes repeated scans fast because unchanged files are skipped.

### Full rebuild behavior

The dashboard rescan action removes the existing SQLite database and rebuilds it from transcript files. That is useful when:

- the underlying logs changed significantly
- you want to recover from stale or suspicious aggregate totals
- you changed parsing logic and want a clean rebuild

## How It Works

At a high level, the project has three parts.

### 1. `scanner.py`

The scanner:

- finds transcript files
- parses JSONL records
- extracts assistant usage metadata
- deduplicates streamed events by `message.id`
- aggregates session-level totals
- writes normalized data into SQLite

The deduplication step matters because Claude Code may emit multiple transcript records for a single response while it is streaming. This project keeps the final usage record so totals do not inflate.

### 2. `cli.py`

The CLI exposes four user-facing commands:

- `scan`
- `today`
- `stats`
- `dashboard`

This keeps the project easy to use in both terminal-only and browser-driven workflows.

### 3. `dashboard.py`

The dashboard:

- serves a single HTML page
- exposes JSON endpoints for dashboard data and rescans
- loads Chart.js in the browser
- renders the charts, filters, sortable tables, and CSV exports client-side

The current server implementation is hardened for longer-running local use:

- threaded request handling
- per-connection timeouts
- graceful handling of dropped or stalled clients
- reuse-friendly socket behavior

### SQLite schema

The database includes tables for:

- `sessions`
- `turns`
- `processed_files`

That gives the project a durable split between:

- per-turn data for accurate model attribution
- per-session aggregates for faster browsing
- file-processing state for incremental rescans

## Cost Estimates

This tool calculates estimated cost using Anthropic API-equivalent pricing as of April 2026.

Important caveat:

- these are estimates
- they are most useful for relative comparison and trend analysis
- they do not represent your actual subscription invoice if you are on Claude Pro or Max

### Pricing model

| Model family | Input | Output | Cache Write | Cache Read |
| --- | ---: | ---: | ---: | ---: |
| Opus | $5.00 / MTok | $25.00 / MTok | $6.25 / MTok | $0.50 / MTok |
| Sonnet | $3.00 / MTok | $15.00 / MTok | $3.75 / MTok | $0.30 / MTok |
| Haiku | $1.00 / MTok | $5.00 / MTok | $1.25 / MTok | $0.10 / MTok |

### Matching behavior

The code supports:

- exact matches for known model strings
- prefix matches for versioned variants
- fallback family matching for names containing `opus`, `sonnet`, or `haiku`

Any other model name is treated as visible-but-not-billable in the cost tables and shown as `n/a`.

## Running It as a Background Service

If you want the dashboard to stay up across terminal exits or logouts, a `systemd --user` service is a good fit on Linux.

Example unit:

```ini
[Unit]
Description=Claude Usage Dashboard
After=network.target

[Service]
Type=simple
WorkingDirectory=/home/your-user/claude-usage
ExecStart=/usr/bin/python3 /home/your-user/claude-usage/cli.py dashboard
Restart=always
RestartSec=5
Environment=HOST=127.0.0.1
Environment=PORT=10123
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=default.target
```

Install and start it:

```bash
mkdir -p ~/.config/systemd/user
$EDITOR ~/.config/systemd/user/claude-usage-dashboard.service
systemctl --user daemon-reload
systemctl --user enable --now claude-usage-dashboard.service
```

Useful commands:

```bash
systemctl --user status claude-usage-dashboard.service
systemctl --user restart claude-usage-dashboard.service
systemctl --user stop claude-usage-dashboard.service
journalctl --user -u claude-usage-dashboard.service -f
```

If you want it to remain active across logout and reboot, make sure user lingering is enabled:

```bash
loginctl enable-linger "$USER"
```

## Privacy and Security

This project is intentionally local-first.

### What stays local

- transcript parsing
- database generation
- dashboard serving
- session and token analysis

### Network behavior

The dashboard itself is local, but the page currently loads Chart.js from a CDN. If you need a stricter offline or air-gapped setup, vendoring that asset locally would be the next improvement.

### Sensitive data

Claude transcripts can contain sensitive project names, prompts, tool invocations, and working-directory information. Treat:

- `~/.claude/projects`
- `~/.claude/usage.db`

as local artifacts that may include sensitive metadata.

If you expose the dashboard beyond `localhost`, do so intentionally and with care.

## Troubleshooting

### "Database not found"

Run:

```bash
python3 cli.py scan
```

and then start the dashboard again.

### The dashboard starts but looks stale

Try one of these:

- click `Rescan` in the UI
- run `python3 cli.py scan`
- stop and restart the dashboard process

### Port already in use

Start on another port:

```bash
HOST=127.0.0.1 PORT=10123 python3 cli.py dashboard
```

or inspect the existing listener:

```bash
ss -ltnp | rg ':8080|:10123'
```

### I want to verify the server is really up

Check process and listener state:

```bash
pgrep -af 'cli.py dashboard'
ss -ltnp | rg ':8080|:10123'
curl http://127.0.0.1:10123/api/data
```

### The dashboard becomes unresponsive after running for a long time

This fork includes server hardening specifically for that class of issue:

- threaded HTTP serving
- timeout handling for hung clients
- SQLite contention mitigation

If you still hit a real failure, the most helpful evidence is:

- `systemctl --user status ...` or process output
- `journalctl --user -u ...`
- a `curl` result from `/api/data`
- whether the port is still listening

### The numbers look too high

Common causes:

- old pre-dedup data in the database
- comparing API-equivalent costs to a subscription plan
- counting prompt-cache writes and reads without realizing how large they can get

Use a full rescan when in doubt.

## Development

Run the test suite:

```bash
python3 -m unittest tests.test_dashboard tests.test_scanner tests.test_cli
```

The test suite covers:

- pricing logic
- parsing behavior
- incremental scan behavior
- dashboard JSON responses
- template assumptions
- slow-client regression coverage for the threaded local server

## Project Structure

| Path | Purpose |
| --- | --- |
| `cli.py` | Command-line entrypoint for `scan`, `today`, `stats`, and `dashboard` |
| `scanner.py` | Transcript discovery, parsing, deduplication, and SQLite persistence |
| `dashboard.py` | Local HTTP server plus embedded HTML/JS dashboard |
| `tests/test_cli.py` | CLI and pricing tests |
| `tests/test_scanner.py` | Scanner and aggregation tests |
| `tests/test_dashboard.py` | Dashboard data and HTTP behavior tests |
| `docs/screenshot.png` | Dashboard screenshot used in this README |
| `CHANGELOG.md` | Notable project changes |

## Limitations

- Cost estimates are approximate and API-oriented, not subscription-billing aware.
- The dashboard currently loads Chart.js from a CDN rather than bundling it locally.
- Only local transcript-producing workflows can be analyzed.
- Project naming is inferred from working directory paths, so it is helpful rather than canonical.
- The UI is intentionally simple and single-file; it prioritizes portability over framework-driven complexity.

## License

MIT. See [LICENSE](LICENSE).

## Credits

Originally created by [The Product Compass Newsletter](https://www.productcompass.pm).

This repository now also includes runtime hardening and expanded documentation for longer-lived local dashboard use.
