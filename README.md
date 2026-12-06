# 20baht plugins for Claude Code

Claude Code plugins for building apps on the [`@20baht`](https://www.npmjs.com/search?q=%4020baht) libraries.

## Install

```
/plugin marketplace add bank20baht/20baht-plugins
/plugin install 20baht@20baht        # the 20baht skills and MCP server
/plugin install 20baht-kit@20baht    # or all of it: 20baht + emil + modern-web-guidance + ego
```

## `20baht`

- **Skills**
  - `20baht`: the map of the family: which library does which job, the `20baht create` scaffold, sign-in, tables, dashboards, approvals kept on a server, MCP, updating.
  - `bahtui`: the authoring loop for form and workflow JSON: write, `parseSchema`, `evaluate` / `walkPath`, `exploreWorkflow`, `validateSubmission`.
- **MCP server** `20baht` (`https://bahtui-mcp.20baht-bank.workers.dev/mcp`, no sign-in): every library's README and entry points, the spec, the element catalog, and the engine run for you (`parse_schema`, `evaluate_rules`, `explore_workflow`, `validate_submission`).

## Plugins by others, listed here

This marketplace also lists three plugins from their authors' own repositories (nothing is copied here), so
they install from one place: `emil` ([emilkowalski/skills](https://github.com/emilkowalski/skills), MIT),
`modern-web-guidance` ([GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance),
Apache-2.0) and `ego` ([citrolabs/ego-lite](https://github.com/citrolabs/ego-lite), MIT; needs the ego browser
installed). `20baht-kit` depends on all three and on `20baht`.
