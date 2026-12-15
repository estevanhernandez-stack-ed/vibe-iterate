# Vibe Iterate

**Post-ship product iteration: where vibe-cartographer takes you idea to v1, vibe-iterate takes you v1 to v1+n, indefinitely.**

Vibe Iterate turns "what should we build next" into one focused pull request per session. It keeps an Atlas, a running ledger of what you shipped, rejected or queued, and why. Every mode is regression-aware, user-trust-aware and small-diff-preferred.

Pick a banner mode for the moment, or use a sidecar when you already know the move. On first run in a repo, a bootstrap step identifies the app type, infers framework pins, asks for competitor URLs, and writes a config file. It works alone. For a heavy iteration, it hands the planning to vibe-cartographer when that plugin is installed, and builds from the resulting spec.

## Commands

| Command | What it does |
| --- | --- |
| `/vibe-iterate` | Bare router. Reads project state, recommends a mode, asks before launching |
| `/vibe-iterate:bootstrap` | First-run setup. Writes `.vibe-iterate/config.json`, safe to re-run |
| `/vibe-iterate:feature-add` | Scans competitors, Product Hunt, framework releases and `feedback.md`, then ships one PR |
| `/vibe-iterate:competitive` | Diffs competitor features against yours, ranks gaps by strategic relevance, ships one PR |
| `/vibe-iterate:ux-polish` | Walks shipped routes and flows, scores rough spots by user-trust impact, ships one polish PR |
| `/vibe-iterate:bug-bash` | Triages bugs from `feedback.md`, reproduces the top one, ships the fix |
| `/vibe-iterate:horizon` | Long-range bets on a three-horizon map. Never opens a PR |
| `/vibe-iterate:radar` | Digest of what is new across your stack and competitors, from a local cache. A refresh reads the web and rewrites that cache |
| `/vibe-iterate:spy <url>` | One-shot competitive read on a single URL |
| `/vibe-iterate:scan-releases [package]` | Release notes since your last bump: breaking changes, security fixes, codemods |
| `/vibe-iterate:rate <idea>` | Scores an idea against your product. Verdict: ship-now, queue or decline |
| `/vibe-iterate:forecast <bet>` | Scores a long-range bet. Verdict: hedge-now, watch or park |
| `/vibe-iterate:ship <brief>` | Skips ingestion and ships from a hand-written brief |
| `/vibe-iterate:upgrade <package>` | Bumps one library with your package manager, runs the vendor's codemod if one exists, opens one PR |
| `/vibe-iterate:evolve-iterate` | Reads your local logs and proposes changes to the plugin. Never auto-applies |

## What is in this folder

- `.claude-plugin/`: the plugin manifest.
- `skills/`: one skill per command above, plus internal skills (`guide`, `session-logger`, `friction-logger`). `guide` holds the shared persona, posture, reference docs and JSON schemas.
- `CHANGELOG.md`: release history.

The plugin has no scripts.

## What it stores, and where

The plugin has no telemetry. The Atlas is a file in your project, so it goes where your repository goes if you commit it.

- `.vibe-iterate/` in your project: `config.json`, `atlas.jsonl` (append-only), `radar.cache.json`, and `horizon.md`.
- `~/.claude/plugins/data/vibe-iterate/`: append-only session logs (`sessions/<date>.jsonl`) and `friction.jsonl`. `/vibe-iterate:evolve-iterate` reads them.
- `docs/proposed-changes.md`: where `/vibe-iterate:evolve-iterate` writes its proposals, in a checkout of the vibe-iterate repository.

Some commands read the web to do their job: competitor URLs, Product Hunt, and library release notes through the context7 MCP, web search and registry APIs. The modes that ship open the pull request on GitHub with `gh`.

## Install

```text
/plugin marketplace add estevanhernandez-stack-ed/vibe-plugins
/plugin install vibe-iterate@vibe-plugins
```

Then open a project and run `/vibe-iterate`.

## More

- [Repository README](https://github.com/estevanhernandez-stack-ed/vibe-iterate#readme)
- [CHANGELOG](https://github.com/estevanhernandez-stack-ed/vibe-iterate/blob/main/plugins/vibe-iterate/CHANGELOG.md)
- [Vibe Plugins marketplace](https://github.com/estevanhernandez-stack-ed/vibe-plugins): the rest of the family

Built by [626Labs LLC](https://626labs.dev), Fort Worth, TX. MIT license.
