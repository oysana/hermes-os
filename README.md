# hermes-os — map and checks for a four-profile Hermes setup

A public snapshot of the repo that documents and checks one person's agent operating system: four Hermes profiles behind one Telegram gateway, with a T3 Code inner loop and shared memory. It is a map plus check suite, not the live runtime.

## Problem

When several agent profiles, a Telegram gateway, coding harnesses, cron jobs, and plugins share one machine, the setup drifts faster than anyone can document it. The failure is silent: a profile points at the wrong model, a scheduled job stops firing, or a config file stops matching what the docs say. This repo keeps the map generated from live configs and turns invariants into checks.

## What's inside

| Path | Role |
| --- | --- |
| [`SETUP-MAP.md`](SETUP-MAP.md) | Map generated from the live configs (`scripts/setup-map.py --write`): profiles, models, plugins, cron jobs, Telegram topics. Regenerated rather than hand-edited. |
| [`docs/`](docs/) | One page per layer: [profiles](docs/profiles.md), [task routing](docs/routing.md), [models and T3 seats](docs/models.md), [memory](docs/memory.md), [schedules](docs/schedules.md), [boundaries](docs/boundaries.md), [projects](docs/projects.md), [setup as code](docs/setup-as-code.md). |
| [`AGENTS.md`](AGENTS.md) | Working map for agents inside the setup: paths, commands, fixed rules, rule-to-enforcer table. |
| `scripts/` | `check.sh` lane entry, `setup-map.py`, `setup-apply.sh`, `check-select.py`, `setup-sync.py`, and related checks. |
| `setup/` | `manifest.tsv` and `home/` mirror — the source of truth for live file changes. |
| `tests/` | Check lanes invoked by `scripts/check.sh`: profiles, routing, harness config, memory, setup-as-code, merge guard, and others. |
| `runtime/` | Manifests and fixtures pinned by tests. |
| `verification/` | Proof artifacts for critical invariants. |
| `research/` | Fixture data and cited sources. |

Architecture snapshot:

```mermaid
flowchart TD
    Yusuf["Owner — Telegram, one chat"] <--> GW["hermes-gateway (systemd)"]
    GW --> H["H — default profile: work + T3 coordinator"]
    GW --> Y["Y — yqecea: personal"]
    GW --> S["S — sqecea: education"]
    GW --> J["J — jqecea: job search"]
    H -->|OMH plugin| MEM["Shared memory ~/.omh"]
    Y --> MEM
    S --> MEM
    H -->|t3 MCP tools| T3["T3 Code inner loop"]
    T3 --> D["Devin"]
    T3 --> C["Codex"]
    T3 --> A["Antigravity"]
    T3 --> O["OpenCode"]
```

## How to use it

This is a **public mirror**, not a standalone package. The live system runs from `~/.hermes`, `~/.agents`, `~/.codex`, `~/.claude`, and `~/coding-projects`. The checks are written against those live paths.

```bash
# on the live machine: regenerate the setup map
python3 scripts/setup-map.py --write

# on the live machine: run all check lanes
scripts/check.sh

# run only the lanes a file change needs
python3 scripts/check-select.py --files <paths>
```

The GitHub Actions workflow `canonical-check` targets a self-hosted runner on the author's machine. GitHub-hosted runs of this mirror are not a meaningful portability signal.

## Status

- Public squashed snapshot of the private working repo, exported without personal files or history.
- Checks cover the author's live setup and assume local paths, local services, and the self-hosted runner; they are not designed to pass on a fresh clone.
- No `v*` release; the map is regenerated from live configs rather than hand-maintained.
- Sensitive data is excluded by boundary rules in [`docs/boundaries.md`](docs/boundaries.md).

## Links

- Repository: <https://github.com/oysana/hermes-os>
- Setup map: [`SETUP-MAP.md`](SETUP-MAP.md)
- Docs index: [`docs/README.md`](docs/README.md)
- Agent contract: [`AGENTS.md`](AGENTS.md)
- License: [MIT](LICENSE)
