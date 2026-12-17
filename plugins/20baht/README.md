# 20baht

Claude Code and Codex plugin for building apps on the [`@20baht`](https://www.npmjs.com/search?q=%4020baht) libraries.

## Install in Claude Code

```
/plugin marketplace add bank20baht/20baht-plugins
/plugin install 20baht@20baht
```

## Install in Codex

```sh
codex plugin marketplace add bank20baht/20baht-plugins
codex plugin add 20baht@20baht
```

Start a new Codex session after installation. Both clients use the same skills and MCP server.

## `20baht`

- **Skills**
  - **`20baht`** covers app scaffolding, sign-in, tables, dashboards and shared actions across web, CLI, HTTP and MCP. Use it to resume approvals, generate a TypeScript SDK or review schema migrations.
  - **`bahtui`** shows how to author form and workflow JSON, convert conditional CLI questions into a web workflow, explore paths and validate submissions.
- **MCP server** `20baht` (`https://bahtui-mcp.20baht-bank.workers.dev/mcp`, no sign-in): every library's README and entry points, the spec, the element catalog, and the engine run for you (`parse_schema`, `evaluate_rules`, `explore_workflow`, `validate_submission`).
