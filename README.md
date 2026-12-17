# 20baht plugins for Claude Code, Codex and other agents

Plugins for building apps on the [`@20baht`](https://www.npmjs.com/search?q=%4020baht) libraries.

## Install in Claude Code

```
/plugin marketplace add bank20baht/20baht-plugins
/plugin install 20baht@20baht        # the 20baht skills and MCP server
/plugin install 20baht-kit@20baht    # or all of it: 20baht + emil + modern-web-guidance + ego
```

## Install in Codex

Add the marketplace and install the `20baht` plugin, and any of the others:

```sh
codex plugin marketplace add bank20baht/20baht-plugins
codex plugin add 20baht@20baht
codex plugin add emil@20baht                  # optional
codex plugin add modern-web-guidance@20baht   # optional
codex plugin add ego@20baht                   # optional, needs the ego browser
```

Start a new Codex session after installing. The plugin includes the same two skills and MCP server as the Claude Code plugin. In a checkout of this repository, the repo marketplace is also available at `.agents/plugins/marketplace.json`.

Codex has no bundle like `20baht-kit`: add each plugin you want.

## Other agents (Cursor, Gemini CLI, GitHub Copilot, OpenCode, …)

The skills are plain `SKILL.md` files, so any agent that reads skills can take them with the
[skills](https://github.com/vercel-labs/skills) installer:

```sh
npx skills add bank20baht/20baht-plugins
```

Then add the MCP server in that agent's MCP settings: an HTTP (streamable) server named `20baht` at
`https://bahtui-mcp.20baht-bank.workers.dev/mcp`, no sign-in.

## `20baht`

- **Skills**
  - **`20baht`** covers app scaffolding, sign-in, tables, dashboards and shared actions across web, CLI, HTTP and MCP. Use it to resume approvals, generate a TypeScript SDK or review schema migrations.
  - **`bahtui`** shows how to author form and workflow JSON, convert conditional CLI questions into a web workflow, explore paths and validate submissions.
- **MCP server** `20baht` (`https://bahtui-mcp.20baht-bank.workers.dev/mcp`, no sign-in): every library's README and entry points, the spec, the element catalog, and the engine run for you (`parse_schema`, `evaluate_rules`, `explore_workflow`, `validate_submission`).

## Plugins by others, listed here

This marketplace also lists three plugins from their authors' own repositories (nothing is copied here), so
they install from one place: `emil` ([emilkowalski/skills](https://github.com/emilkowalski/skills), MIT),
`modern-web-guidance` ([GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance),
Apache-2.0) and `ego` ([citrolabs/ego-lite](https://github.com/citrolabs/ego-lite), MIT; needs the ego browser
installed). `20baht-kit` depends on all three and on `20baht` (Claude Code). Codex installs the same three from
the same repositories.
