# PulseLabs Operations MCP

[Try in your browser](https://operations.pulselabs.software/) · [Install in ChatGPT or Claude](https://operations.pulselabs.software/install/) · [Sample CSVs](examples/) · [Data handling](https://operations.pulselabs.software/privacy.html)

A payout is $12.40 off. Which reference caused it? A new release broke onboarding. Which step lost the most users? These five specialist skills use ten read-only tools to turn supplied rows into review lists.

| Workspace | What to check | Proof |
|---|---|---|
| [SheetSense](https://operations.pulselabs.software/sheetsense/) | Match payouts to deposits and catch differences that return next month. | [Example](screenshots/sheetsense.png) · [Registry](https://registry.modelcontextprotocol.io/v0.1/servers/software.pulselabs.operations%2Fsheetsense/versions/1.0.0) |
| [TrailNudge](https://operations.pulselabs.software/trailnudge/) | Find broken tour steps and see exactly where new users drop out. | [Example](screenshots/trailnudge.png) · [Registry](https://registry.modelcontextprotocol.io/v0.1/servers/software.pulselabs.operations%2Ftrailnudge/versions/1.0.0) |
| [BlurVault](https://operations.pulselabs.software/blurvault/) | Catch unresolved redactions and changes in detection rates without sharing evidence files. | [Example](screenshots/blurvault.png) · [Registry](https://registry.modelcontextprotocol.io/v0.1/servers/software.pulselabs.operations%2Fblurvault/versions/1.0.0) |
| [SignSteady](https://operations.pulselabs.software/signsteady/) | Spot overdue screens, stale playlists and gaps in the daily schedule. | [Example](screenshots/signsteady.png) · [Registry](https://registry.modelcontextprotocol.io/v0.1/servers/software.pulselabs.operations%2Fsignsteady/versions/1.0.0) |
| [FormWhisper](https://operations.pulselabs.software/formwhisper/) | Price the work outside a quote and identify decisions holding up kickoff. | [Example](screenshots/formwhisper.png) · [Registry](https://registry.modelcontextprotocol.io/v0.1/servers/software.pulselabs.operations%2Fformwhisper/versions/1.0.0) |

![SheetSense finding a 12.40 difference in a sample payout](screenshots/sheetsense.png)

## Get started

- **ChatGPT** — [Download the plugin ZIP](https://operations.pulselabs.software/downloads/PulseLabs-ChatGPT.zip). In Plugins, choose Add → Upload plugin archive.
- **Claude** — In Plugins, choose Add → Add custom connector. Use the address below and select No sign-in. Upload the [optional skills ZIP](https://operations.pulselabs.software/downloads/PulseLabs-Claude-Skills.zip) as a plugin.
- **Other MCP clients** — Use Streamable HTTP at `https://operations.pulselabs.software/api/mcp`. For just one product, use its own address from the [install guide](https://operations.pulselabs.software/install/).
- **Browser** — Visit a workspace for a local CSV check with no sign-in or assistant required.

Your assistant plan must allow custom integrations. Each tool accepts up to 250 anonymous rows. Tool calls transmit supplied inputs to the server. Keep private records out of chat. The browser workspaces process CSVs on your device. No model runs on the MCP server and no live account is read or changed.

## Install from this catalog

Claude Code

```sh
claude plugin marketplace add johnsroy/pulselabs-operations-mcp
claude plugin install pulselabs-operations@pulselabs
```

Codex

```sh
codex plugin marketplace add johnsroy/pulselabs-operations-mcp
codex plugin add pulselabs-operations@pulselabs
```

## Try these examples

> With SheetSense, match export 1171.75 and bank 1159.35 for payout PAY-104 in CAD. What needs review?

> With TrailNudge, find the biggest loss in one cohort. 200 started, 145 connected a workspace, 72 launched.

> With BlurVault, check email coverage on anonymized ticket A. Seven detected, six covered, zero approved visible and the review is marked complete.

> With SignSteady, check the Lobby screen. Breakfast runs 06:00–11:30 and Lunch runs 11:00–06:00 next day.

> With FormWhisper, compare eight requested pages against five quoted at $300 each. Draft the additional scope for approval.

All examples use synthetic inputs. Verify recommendations with a person before acting. [Support](mailto:admin@viralops.ca) · [Privacy and terms](https://operations.pulselabs.software/privacy.html)
