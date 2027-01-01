# OptiFlow MCP

**Keep large tool results readable in Claude Code.** OptiFlow condenses repeated
fields in tabular data, tracks context usage and saves checkpoints across
compactions. It ships as one Claude Code plugin with an MCP server and a CLI.

[Install](#getting-started) · [Try the example](#try-it-on-eight-service-checks) · [Configure](docs/enabling-everything.md) · [Architecture](docs/architecture.md)

## Try it on eight service checks

Which service slowed down? In this [sample JSON](fixtures/services.json),
each row repeats four field names. The TOON representation writes them once.
The slow service is still visible on line seven.

From a checkout with Node.js 18 or newer, run the bundled CLI directly.
This example needs no package install, API key or Claude session.

```sh
node plugin/bin/optiflow toon fixtures/services.json
```

```text
[8]{service,region,status,latencyMs}:
  api-1,eu-west,healthy,20
  api-2,eu-west,healthy,21
  api-3,eu-west,healthy,22
  api-4,eu-west,healthy,23
  api-5,eu-west,healthy,24
  api-6,eu-west,degraded,812
  api-7,eu-west,healthy,26
  api-8,eu-west,healthy,27
```

**587 → 255 UTF-8 bytes** for this synthetic example, excluding the final
line ending. All eight records and their values are present. The CLI's default
four-characters-per-token estimate is 147 → 64 here. Actual model tokenization
and cost depend on the input and model. To try the guard, add
`--min-savings 95` to the command. It will return the original JSON.

## What runs when you install it

| Feature | Default behavior |
| --- | --- |
| MCP results | Checks outputs of at least 400 bytes. Eligible tables use TOON when there are at least five rows and estimated savings reach 30%. |
| Lossy compression | SmartCrusher can drop detail. Use `ccr_retrieve` with a returned marker to look up cached content. Keep your original data. |
| Session handoff | Saves local checkpoints under `.optiflow/checkpoints/`. Review them before sharing a project. |
| Shell interception and tool routing | Both are opt-in. You can keep using built-in search and read tools. |

See [configuration and trade-offs](docs/enabling-everything.md) for thresholds,
local storage and optional features.

## Getting started

In Claude Code, add the marketplace and install the plugin.

```
/plugin marketplace add kristijankopacevic/optiflow-mcp
/plugin install optiflow@optiflow-mcp
```

Then restart the session (MCP servers and hooks are wired at startup) and
check `/mcp` — `plugin:optiflow:optiflow-optimizer` should read **Connected**.

### Requirements

**Node.js 18 or newer.** The plugin ships pre-built: the
JavaScript bundles under `plugin/dist/` and the compiled `.wasm` are committed,
so an install never runs a build, and no `node_modules` is required at runtime.

Two optional native accelerators are used **if** they happen to be resolvable
and degrade silently if not:

| Accelerator | Gives you | Without it |
|---|---|---|
| `better-sqlite3` | cache that survives restarts | in-memory cache, per process |
| `tiktoken` | tokenizer-based counts | heuristic estimate (chars/4) |

Run `optiflow doctor` to see which are active. Both need Node ≥22 to build, so
on Ubuntu LTS (Node 18) expect them to be absent — the plugin is fully
functional either way; compression still runs and is still measured.

### Linux notes

Nothing special is required, but two things are worth knowing:

- Claude Code's automatic plugin dependency install runs `npm ci --ignore-scripts`,
  which cannot build native addons. That is why the accelerators above are
  optional rather than dependencies.
- CI runs the full isolated-install check on Ubuntu against Node 18, 20 and 22,
  so the shipped tree is verified to start on the Node your distro provides.

### Optional extras

```bash
optiflow doctor              # environment + which accelerators are active
optiflow install --statusline # opt in to the context-meter statusline
optiflow savings --watch     # live view of what compression actually saved
```

The terminal CLI is optional. From a checkout, use `node plugin/bin/optiflow doctor`
in place of `optiflow doctor`. For a global install, review and run the
[shell installer](scripts/install-cli.sh) or [PowerShell installer](scripts/install-cli.ps1).
Run `optiflow update` for later CLI updates.

Installing the plugin alone never touches your `settings.json`; the statusline
is explicit opt-in, backs up your settings first, and `optiflow uninstall`
reverses it. See [`docs/statusline-manual-setup.md`](docs/statusline-manual-setup.md)
and [`docs/modules.md`](docs/modules.md).

For what runs by default, what is off and why, and how to turn everything on,
see [`docs/enabling-everything.md`](docs/enabling-everything.md).

## Under the hood

The MCP server exposes 76 tools ported from
[token-optimizer-mcp](https://github.com/ooples/token-optimizer-mcp) and
OptiFlow's `ccr_retrieve`. The plugin includes the Rust SmartCrusher core
from [headroom](https://github.com/headroomlabs-ai/headroom), compiled to
WebAssembly. Rebuilding the WASM component requires Rust, the
`wasm32-unknown-unknown` target and `wasm-pack`.

- [Module guide](docs/modules.md)
- [Design decision and upstream provenance](docs/ADR/0002-real-merge-not-orchestration.md)
- [Routing changes in 0.2.0](docs/enabling-everything.md#routing-enforcement-hooks--off-by-default-since-020)

## License

MIT for optiflow-mcp's own code (see [`LICENSE`](LICENSE)). This repository
also copies in source from MIT-licensed (token-optimizer-mcp) and
Apache-2.0-licensed (headroom) upstream projects — see
[`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) and
[`NOTICE`](NOTICE).
