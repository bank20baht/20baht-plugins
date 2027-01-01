---
name: 20baht
description: Use when building or upgrading a 20baht app, choosing @20baht packages, or sharing an action across web forms, an HTTP API, MCP, the CLI and a generated TypeScript SDK. Covers Angular, Elysia, sign-in, tenant policies, workflow approvals and schema migrations.
---

# 20baht: one family, one app shape

The libraries under `@20baht/*`, made to be used together. An app on them has one shape: an **Angular** web
app (or a Native Federation host and remotes) and an **Elysia** server, sharing the server's types, one form
schema, and one identity server. This skill is the map: which library does which job, and how they meet. Each
library's README is the reference: the `20baht` MCP server (`https://bahtui-mcp.20baht-bank.workers.dev/mcp`,
installed with the `20baht` plugin) serves them (`list_libraries`, `get_library`, `get_doc`, `search_docs`)
and runs the engine on your JSON (`parse_schema`, `evaluate_rules`, `explore_workflow`, `validate_submission`,
and `check_definition` for a dashboard, a sheet, a layout or a workflow with a flow script).

Check `npm view @20baht/<name> version` before quoting a version: the libraries do not all share one number.

## Choose the input path

- For a local form, workflow or question array, use `20baht prompt schema.json`.
  Add `--answers answers.json --non-interactive` for CI. This only validates and returns
  JSON. Passwords can appear in the result. Keep answers out of logs and source control.
- To author questions or export a web definition, see the `bahtui` skill or
  `get_doc('guide/authoring')`. Use `@20baht/prompt/schema` in the browser.
- For an existing service, use its discovery endpoint and `20baht run`.
  Check which actions the caller can see before choosing an ID. The documentation MCP
  server describes libraries. The application's MCP endpoint executes its own actions.

## Share an action across clients

Use `defineApp({ actions, caller, policy })` from `@20baht/app`. Keep the target in a shared
module. The following local echo example uses `open: true` only for a loopback demo.

```ts
import { appForm, defineApp, result } from '@20baht/app'
import { definePrompt } from '@20baht/prompt/schema'

const setup = definePrompt([
  { id: 'name', type: 'input', message: 'Project name', required: true },
])
const app = defineApp({
  open: true,
  actions: {
    setup: appForm(setup, result.Object({ name: result.String() }),
      ({ data }) => ({ name: data.name })),
  },
})
```

- Render `setup.schema` with `<baht-workflow>`. Pass the named target `setup` to
  `prompt(setup)` and `appForm` for flat answers. For a single form, pass its
  `FormDefinition` to `<baht-form>` and `appForm`. Always declare the result schema.
  Persist only the handler's validated `data`. Use `appTable(table, handler)` for search.
- Serve `app.fetch` or mount `bahtApp(app)` from `@20baht/app/elysia`. For a real service
  replace `open` with a server-resolved caller and a policy granting specific actions
  and resources. Use `appMcp` from the adapter with `createMcpHandler(appMcp(app))`
  from `@20baht/elysia-openapi-mcp` on an authenticated endpoint. Keep the unfiltered
  OpenAPI source private. Recheck authorization at execution.
- Under the API base, check `GET /.well-known/20baht` and the contract protocol before
  collecting answers. `GET /actions` and `GET /actions/<id>` expose allowed contracts.
  Check `shape`, `target` and `capabilities.prompt` on forms. When presentation is withheld,
  use the host for uploads, dynamic options and server-only logic. Keep private defaults
  out of published schemas.
- Send `POST /actions/<id>` with JSON and the quoted contract revision as `If-Match`.
  Map 422 issues by `ref`. On 409, reload and review changes before resubmitting.
  Record `x-20baht-code` and `x-request-id` for diagnostics. MCP returns error details
  in `structuredContent`. Avoid automatic retries after an uncertain write.

### Remote CLI and SDK

Use the trusted API base including any prefix. Substitute a permitted ID from `list`.
Use `login` for an app advertising browser sign-in. For automation scope
`TWENTYBAHT_TOKEN` to the intended profile and process.

```sh
20baht connect https://app.example/api --profile team
20baht login --profile team
20baht list --profile team
20baht run setup --profile team --answers answers.json --non-interactive --json
20baht generate sdk --profile team --out src/api
20baht generate sdk --profile team --out src/api --check
```

Read successful JSON from stdout. With `--json`, remote submission errors go to stderr.
Install `@20baht/app` in the SDK consumer. Import `createClient` from the generated
module, supply `{ url, headers }` and check `sent.ok` before reading `sent.answer`.
Dots in IDs group methods, so `leave.request` becomes `client.leave.request(data)`.
Treat saved catalogues as private. Use `--from catalogue.json` for offline generation
and a live profile for drift checks against the server.

### Resume a workflow

Import `startWorkflow` and `workflowActions` from `@20baht/app/runs`. Register
`'leave.request': startWorkflow(leave, access)` and spread `...workflowActions(access)`
into the same `actions` map. Resolve
`{ tenant, caller, runs, inspect? }` from the authenticated request or return null.
Grant `forms.submit` and `commands.execute` per resource. Scope the runs service to
the tenant. For retryable starts use a stable `--key` per logical request.

Use `20baht inbox`, `20baht resume <run-id>` and `20baht history <run-id>` with
the same profile. Select `--task <id>` when multiple tasks match. Resume from the
pinned definition and send the current run revision on decisions. Keep it separate
from the HTTP contract revision. Include an explicit decision and any required comment.

## Review changes to a published definition

```sh
20baht schema diff old.json new.json --json --fail-on-breaking
20baht schema impact stored:leave@1 stored:leave@2 --profile team --runs runs.json
20baht schema migrate old.json new.json --rows rows.json --map mapping.json
```

Use authorized exports. Missing counts mean unknown. Review blocked rows and the
dry-run digest. For an approved write repeat the migration with
`--apply --digest "$REVIEWED_DIGEST" --out migrated.json`. Keep the source for rollback.
Activation affects new starts. Preserve active runs and their decision history.

## Take only what you need

Nothing here needs the rest. The family is taken in four levels, each adding packages to the one before and
keeping its JSON; an app that exists starts at the lowest that does the job:

| Level | What it is | Install |
| --- | --- | --- |
| 1 | One piece in the browser, the server untouched | one of `ui` (form, workflow, table), `sheet` (an Excel-like grid with fixed, checked columns; list `engine` beside it), `spreadsheet` (formulas), `dashboard` (charts), `stickers` |
| 2 | The same JSON checked on the server, no database | `validator` + `engine` for a form or workflow, `table-query` for a table or dashboard, `import` + `engine` for an uploaded CSV or .xlsx; a sheet needs nothing more (`validateSheet`; for a form filled many rows at a time, `sheetOfForm(form)` in the browser and `validateFormRows(form, body)` on the server) |
| 3 | Kept in Postgres, through drizzle | `definitions`, `runs`, `records`, `files`, `audit`, `live`: only the ones needed |
| 4 | A whole app | `20baht create <name> --data-first` |

In the folder of an app that exists, `bunx @20baht/cli add <piece> [--level 1|2|3] [--side web|server]` (from the
CLI after 0.9.19) installs a piece at a level with the repo's own package manager, the Angular or Astro adapter
included, and prints the first imports. Pieces: `form`, `workflow`, `table`, `sheet`, `spreadsheet`, `dashboard`,
`stickers`, `import`. Do not scaffold an app to replace one form.

By need, most apps stop at the first or second line:

| The app needs | Install | Nothing else required |
| --- | --- | --- |
| **A form**: render it, validate it on the server | `@20baht/ui` (+ `@20baht/angular` in Angular), `@20baht/validator` on the server | no workflow, no approvals, no sign-in, no database of ours |
| A form whose fields react to each other | the same: rules are part of the schema (a one-form workflow) | |
| A wizard one person walks through | the same: `<baht-workflow>` | |
| Approvals that wait for other people | add `@20baht/runs` (Postgres, drizzle) | only then tasks, an inbox, `resolve` and `authorize` |
| One job with no forms at all | that library alone: `std` (`/formats`, `/workdays`, `/cron`, `/export`), `table-query`, `identity-client`, the four `elysia-*` | they import no other `@20baht` library |

A form with no approver is the base case, not a cut-down one. Do not add `@20baht/runs`, an `assignment` or
approval steps to an app that only collects and validates data.

## Start: `20baht create`

```sh
bunx @20baht/cli create shop                # apps/web (Angular), apps/server (Elysia), packages/kit
bunx @20baht/cli create shop --federation   # apps/shell (dynamic host) + apps/hello-web (remote) instead of apps/web
bunx @20baht/cli create shop --data-first   # forms, classes and pages kept as data in Postgres (see below)
cd shop && bun run dev                      # web :4200, server :3001
bun run check                               # lint, format, typecheck, boundaries, knip, dup, build, test
```

The scaffold has `@20baht/cli` as a devDependency and its `dev` / `build` scripts say `20baht dev` /
`20baht build`: the command lines update with `20baht update`, with nothing installed globally.

What the scaffold already wires, so do not redo it by hand:

- `apps/server` exports `type App`; `packages/kit` turns it into a typed client (`inject(Api).client.api.hello.get()`).
- One form, end to end and nothing more: the server holds the schema (`src/forms/contact.form.ts`), serves it
  at `GET /api/contact/form` and validates a submission at `POST /api/contact` (the form as the route's body,
  `formBody(contactForm)`); the web page renders it with `<baht-form>`. The schema is declared with
  `defineForm`, so the handler's `body`, the Eden client and the page's `$event.data` are typed from it.
  Copy that shape for the next form. There is no approval in it.
- One table beside it, declared from the same form (`contactTable = defineTable(contactForm, …)`): the server answers
  `POST /api/contact/search` with `tableRoute(contactTable)` (in memory, `queryRows`: swap for `tableQueryOf` and SQL
  when there is a database) and the Contact page shows it with `<baht-table [table]>`.
- The web app sees the server **only as types** (`apps/server/dist/types`). Keep the server's imports
  extensionless, and never import server runtime code into a web app.
- `@20baht/ui` elements are registered once (`void import('@20baht/ui')`) and used through `BAHT_UI` from
  `@20baht/angular`.
- The toolchain is `@20baht/strict`: every lint rule is an error, and `bun run check` is the gate.
- `.claude/settings.json` enables the `20baht` Claude Code plugin (these skills and the MCP server) from the
  `bank20baht/20baht-plugins` marketplace, with `emil` and `modern-web-guidance` for the web app.

Layers inside a web app, enforced by dependency-cruiser: pages in `modules/<page>/`, what a page asks the
server in `services/`, `core/` and `shared/` below them. Lower layers never import a page.
`20baht g module <name> --fields "title:text:required,…"` adds such a page with a `<baht-form>`: the
form declared on the server (`apps/server/src/modules/<name>/`), its two routes, a test, the service,
and the page in the routes and the navigator.

With `--federation`: the host reads its remotes from `federation.manifest.json` at runtime;
`20baht g remote <name>` adds one; apps never import each other; every app shares `@20baht/ui` as one copy.

With `--data-first`: the same app, but its forms, classes and pages are rows, not files. The server has the
`@20baht/definitions`, `@20baht/records`, `@20baht/records/access` and `@20baht/audit` routes and its own sign-in
(`@20baht/elysia-oauth-provider`, PKCE); the web app draws every page with `@20baht/shell`; `apps/builder` edits
the definitions with `<baht-builder>`. It needs a Postgres (`--database-url`), and `20baht g module <name>` writes
a class as JSON the server seeds, not a page. The builder also makes dashboards, sheets and spreadsheets, and the web
app draws each published one at `/dashboards`, `/sheets` and `/books`, reading only the records its reader may read.
Where a form's submissions go (the inbox, or a record of a module, field by field) and the menu's order are
settings kept in the database and changed on the builder's Settings page; `application.ts` holds only the defaults.
Sign-in, the people and who a step is asked of, who sees a workflow's requests, the lists of work, the browser's request and the record packs come from `@20baht/platform`.

## Which library for which job

| Job | Library | Entry |
| --- | --- | --- |
| Render a form or workflow from JSON, any UI element | `@20baht/ui` | `<baht-form>`, `<baht-workflow>`, `<baht-table>` and the other `<baht-*>` elements (`list_components`) |
| A dashboard or a chart from JSON: filters, datasets, widgets | `@20baht/dashboard` | `<baht-dashboard>` (`/element`), `parseDashboard`, `dashboardData` + `/elysia` `dashboardRoute`; the charts (`<baht-bar-chart>`, `<baht-stat>`, …) |
| Use those elements in Angular with typed inputs and outputs | `@20baht/angular` | `imports: [BAHT_UI]`, `[(value)]`, `*bahtCell` |
| Check a submission on the server with the same rules | `@20baht/validator` | `parseSchema`, `validateSubmission`, `verifyReferences` |
| Run rules or a workflow with no DOM (server, tests, scripts) | `@20baht/engine` | `evaluate`, `walkPath`, `updateWorkflow`, `advanceRun`; `runWorkflowTests(workflow, { flow })` for a workflow's own `tests` |
| Keep a workflow run on the server: tasks, inbox, decisions | `@20baht/runs` | `/pg` `runTables()`, `createRuns({ db, tables, resolve, authorize })`; `start({ …, subject })` + `of(subject)`, `overdue()` for steps with a due time |
| A workflow's logic as one script (routing, effects, form logic), run sandboxed and drawn as a diagram | `@20baht/script` (+ `<baht-flow-graph>` in `@20baht/ui`, `@20baht/script-editor`) | `loadFlowRunner({ onLog })` → `registry.flow`, `loadScriptRunner({ onLog })` → `registry.script` (`onLog` hears the script's `console`); `/flow` `extractFlow`, `compileFlow` |
| Let an administrator write one of the app's own decisions (how long a task has) as a function, sandboxed, with the app's logic as its fallback | `@20baht/script/functions`, `/functions/process` | `functionProcess()`, `functionKind({ run })` in `createDefinitions({ kinds })`, `createFunctions({ active, run, onRun }).taskDue(name, …)` in `createRuns({ stepDue })`; Bun and Node only |
| Keep form, workflow, dashboard, sheet and layout definitions in the database: draft, publish, activate | `@20baht/definitions` | `createDefinitions({ storage, kinds: [dashboardKind, sheetKind, layoutKind], flowReader: () => import('@20baht/script/flow') })` (each kind from its own package; a form and a workflow need none), `/pg` `pgStorage`, `/elysia` `definitionRoutes` |
| Edit those definitions in a browser: forms, rules, steps, a flow script, sheets, with a live preview | `@20baht/builder` | `import '@20baht/builder/element'` (`<baht-builder>`, `value` / `baht-change`), `/builder.css`; Angular `@20baht/angular/builder` |
| Records of classes kept as data (a CMDB, assets, tickets): a class tree whose fields are a form, numbering, relations, lists | `@20baht/records` | `createRecords({ storage, registry, hooks })`, `/pg` `recordTables` + `pgStorage`, `/elysia` `recordRoutes`; a `reference` field picks `records:<class>`; `create` / `update` with `{ tx }` in your own transaction; `recordEffects` carries out a flow script's `updateRecord` |
| Who may read, change and administer those records, and which fields they see: policy as data | `@20baht/records/access` | `createAccess({ storage, superRoles })`, `hooks: [withAccess(access)]`, `/pg` `policyTables`, `/elysia` `accessRoutes`; a rule's `where` reads the record as it is, its `after` the record as written: a limit on create (`amount <= 1000`) needs an `after` on the update rule too, and `savePolicy` answers `warnings` where one is missing |
| Who changed what, in the same transaction as the change | `@20baht/audit` | `createAudit({ storage, admins })`, `hooks: [withAccess(access), withAudit(audit)]`, `/pg` `auditTables`, `/elysia` `auditRoutes` |
| Pages for records with no page written: list, new, one record, from a layout | `@20baht/shell` | `recordsClient`, `import '@20baht/shell/element'` (the `<baht-record-*>` slots), Angular `provideShell({ client, slots })` + `entityRoutes()` from `@20baht/angular/shell`, layouts kept as `@20baht/definitions`' `layout` kind |
| A fixed grid people fill like a spreadsheet: typed columns, sections of rows, no formulas | `@20baht/sheet` | `<baht-sheet>` (`/element`), `parseSheet`, `validateSheet` on the server, `sheetWorkbook` → .xlsx; `sheetFieldType()` makes it a form field |
| A free spreadsheet: cells, formulas, styles, data sheets the server fills | `@20baht/spreadsheet` | `<baht-spreadsheet>` (`/element`), `parseBook`, `computeBook`, `bookWorkbook` → .xlsx |
| A route whose answer every open page follows when the data changes (SSE, no polling) | `@20baht/live` | `createLive({ source, caller })`, `/elysia` `livePlugin` + `liveRoute`, `/pg` `liveTriggers`, `/browser` `liveClient`; Angular `liveSignal` |
| A server's form, table and definitions routes declared once, under one policy | `@20baht/app` (+ `@20baht/app/elysia` on Elysia) | `defineApp({ actions, definitions, caller, policy })`, `app.use(bahtApp(def))` |
| Read or write a form's values from host code | `@20baht/ui/store` | `createBahtStore()`, `store.bind(el)` |
| Thai ID, tax ID, phone, card number, IBAN as a field format | `@20baht/std/formats` | `formatRegistry({ locale })` |
| Due dates in working days | `@20baht/std/workdays` | `workCalendar({ weekend, holidays, timeZone })` |
| When a cron expression runs next, or all its times in a month, in a time zone | `@20baht/std/cron` | `nextCron(expression, from, { timeZone })`, `cronTimes(expression, from, to, { timeZone, perDay })`; no timer in it |
| Export rows as CSV or an Excel workbook (Thai that opens in Excel) | `@20baht/std/export` | `csv` / `csvStream` / `xlsx(sheets)`, `tableColumns(table)`, `download(body, filename)` |
| Read rows in from a CSV file, each checked against a form | `@20baht/import` | `parseCsv` / `csvRows`, `guessColumns(header, form)`, `importRows(form, rows, { map })` → `valid` / `invalid`, `reportSheet(result)` |
| Answer `<baht-table>` / `<baht-reference-dialog>` / a dashboard's datasets from Postgres | `@20baht/table-query` | `parseTableQuery`, `tableQuery(sql, shape)`, `aggregateQuery(sql, { from, columns })` |
| Call the Elysia server from Angular with its types | `@20baht/angular/eden` | `createEden<App>()`, `edenResource()` |
| Sign people in through identity-server; verify its tokens | `@20baht/identity-client` | `/browser` `createIdentityClient`, `/server` `createIdentityVerifier` |
| Guard Elysia routes with OAuth 2.1 tokens and scopes | `@20baht/elysia-resource-server` | `/elysia`'s `resourceServer({ resource, authorizationServers })` |
| A retried POST must not write twice (`Idempotency-Key`) | `@20baht/elysia-idempotency` | `idempotency({ store, scope })`, route option `idempotent`; `/pg` `pgStore`, `/sqlite` `sqliteStore` |
| Test a workflow or a form's server validation | `@20baht/runs/testing` (dev dependency) | `testWorkflow(definition)` (`advance({ hours })` + `overdue()` for a due time), `testForm(form)` |
| Expose an independent OpenAPI service to agents | `@20baht/elysia-openapi-mcp` | `mcpify({ auth })` after `openapi()` |
| Be an OAuth 2.1 authorization server yourself | `@20baht/elysia-oauth-provider` | `oauthProvider({ issuer, storage, … })` |
| Animated illustrations for empty states and sign-in pages | `@20baht/stickers` | `<baht-sticker name="…">` |
| Line icons that play when their button or link is hovered, for any renderer or a server | `@20baht/std/icon` | `iconSvg(name)`, `installIconMotion()`; `@20baht/ui` already draws them for every `icon` prop |
| The elements in an Astro site, drawn on the server and live in an island | `@20baht/astro` | `integrations: [bahtui()]`, components from `@20baht/astro/elements` |
| While developing: every element event and workflow step on one timeline, and why a field is shown, hidden, required or locked | `@20baht/ui/devtools` (development only) | `import '@20baht/ui/devtools/element'`, `<baht-devtools>`, `/devtools.css`; `createCollector()` without the panel |
| A data-first app's sign-in, people and approvers, who sees a request, inbox and request lists, browser request and record packs (the `--data-first` scaffold wires it) | `@20baht/platform` | `/auth` `signIn({ issuer, storage, users, app })`, `/people` `createPeople`, `approvers`, `/visibility` `createVisibility`, `/work` `workRoutes`, `/notices` `createNotices`, `keepTime`, `/effects` `createFlowEffects`, `carriedBy` (what a flow script asks for, carried out), `/check` `createAppCheck` (a publish that names what the app has not is refused), `/browser` `createRequest`, `installPack` |
| Scaffold, generate, update | `@20baht/cli` | `20baht create / g / update`, `dev` / `build` |
| Lint, tsconfig, prettier, boundaries for an app | `@20baht/strict` | `@20baht/strict/eslint`, `/tsconfig`, `/knip`, `/depcruise` |

Two choices people get wrong:

- **`identity-client` or `elysia-resource-server`?** The API of an app that signs in at identity-server, and
  wants identity's own claims (`email`, `roles`, the org): `identity-client/server`. An API that accepts
  tokens from any OAuth 2.1 authorization server, with per-route `scope`: `elysia-resource-server`.
- **`oauth-provider`?** Only when this server issues the tokens. An app that signs in at identity-server
  does not need it.

## How they meet

**A form, end to end.** One `FormDefinition` JSON in a package both sides import. The web app renders it; the
server re-runs the same engine and persists what comes back, never the raw body:

```ts
// web: a component with imports: [BAHT_UI]
// <baht-form [form]="schema" [registry]="registry" (bahtSubmit)="save($event.data)"></baht-form>

// server
import { validateSubmission } from '@20baht/validator'
const result = validateSubmission(schema, body, registry)
if (!result.valid) return status(422, result.issues)
await db.insert(orders).values(result.data) // defaults filled, hidden fields cleared
```

**Typed from the schema.** Declare a schema in TypeScript with `defineForm` / `defineWorkflow` (`@20baht/engine`)
and its data is typed everywhere it goes, with no codegen: `result.data` above once `valid`; an Elysia route's
`body` with `{ body: formBody(schema) }` (`@20baht/validator/elysia`), and so the Eden client; `$event.data` of
`(bahtSubmit)` / `(bahtChange)` in Angular; `createBahtStore<FormValues<typeof schema>>()`; `runsOf(runs, workflow)`.
`FormValues` is the data as held, `ValidValues` after validation (required fields never null), `WorkflowValues` a
workflow's. The same declaration also checks what it names: `defineWorkflow` refuses a rule or transition that points
at no field (`Request.dayz`), `defineRegistry(schemas, registry)` a registry that lacks a function a schema names
(`fn: 'thaiTaxId'`). And it documents itself: `formRoute(schema)` (the body plus its `422 { issues }`, `ref` typed by
the form's fields) puts the form in the OpenAPI document as JSON Schema (`jsonSchemaOf`), so `@20baht/elysia-openapi-mcp`
gives an agent a tool whose arguments are the form's fields.

**A dashboard from JSON.** One `DashboardDefinition` (spec 08): `filters` is a form, `datasets` are aggregate
queries over a `source` the server answers, `widgets` draw them (`stat`, `bar`, `line`, `donut`, `heatmap`,
`meter`, `table`, `text`, `funnel`, `waterfall`, `pareto`, `lollipop`, `waffle`, `segmented`,
`treemap`, `radial_bar`, `gauge`, `bullet`, `dumbbell`, `slope`, `radar`, `scatter`, `sankey`). The web app sets `el.dashboard = json` on `<baht-dashboard>` and either hands it the
rows (`el.rows = { expenses }`, aggregated in the browser) or `el.load`, which posts `{ dataset, filters }`. The
server answers with `dashboardData({ dashboard, answer })` (`@20baht/dashboard`): it folds the filters into the
query of the definition **it** holds, never one a browser sent, and `answer` runs it, with
`aggregateQuery(sql, shape).sql(query)` on Postgres or `aggregateRows` in memory. `@20baht/definitions` keeps
dashboards when it is given `dashboardKind`; `parseDashboard` is the gate. The charts (`<baht-bar-chart>` and the rest) live in
this package alone: register `@20baht/dashboard/element`, link `@20baht/dashboard/dashboard.css` after
`@20baht/ui/tokens.css`, and in Angular import the directives from `@20baht/angular/dashboard`.

**A table from the same form.** `defineTable(form, { pick, extra, walk })` (`@20baht/engine`) declares the list of the
records a form fills in: a field's label is the header, its type how the column filters, its options the choices.
`extra` adds what the form lacks (a number, a created date); `walk` lets a reference column be walked into
(`owner.name`). The web app hands `table.columns` to `<baht-table>`; the server writes the query with
`tableQueryOf(sql, table, { key, columns })` (`@20baht/table-query`), which must give SQL for every column;
`TableRow<typeof table>` is a row on both sides. Filtering, sorting and paging are the server's: the element only asks.
The route is `tableRoute(table)` (`@20baht/table-query/elysia`): a refused query answers `400 { message }`, and the
query and the page are in the OpenAPI document, so an agent can search the table over MCP. In Angular,
`<baht-table [table]="table" [items]="rows" (queryChange)="load($event)">` (`BahtTableOfDirective`) binds it in one
go and emits the one query to send: sort, filter, page, the terms of the search row (`column-search`) and `[term]`,
text typed into a `<baht-search>` outside the table. A long list pages by cursor: the server answers
`orders.keyset(body)` pages (`{ rows, next?, prev? }`, route options `tableKeysetRoute(table)`), and `[cursors]="page()"`
turns the footer into Prev / Next with `after` / `before` in the query. With no database yet, `queryRows(rows, query)` answers the same query in
memory. `defineTable(workflow, { pick: ['Request.days', …] })` is a table of a workflow's runs. A schema kept as a JSON **file** gets the same types from `20baht g types <file.json>`: it writes a `.ts` module
beside it that declares it with `defineForm` (`--check` in the project's check keeps the two in step). Only a
schema loaded at run time (a stored definition, the builder's output) has no types and reads as
`Record<string, unknown>`.

A named format is one registry on both sides: `formatRegistry({ locale: 'th' })` from `@20baht/std/formats`, then
`{ "formatter": "thaiId", "validators": [{ "type": "custom", "fn": "thaiId" }] }` in the schema. Functions never
travel in JSON: the schema names them, a `Registry` supplies them. The `bahtui` skill has the authoring loop
(`parseSchema` → `evaluate` → `walkPath` → `validateSubmission`); follow it for any schema work.

**A workflow with approvals, kept on the server.** Add `runTables()` to the drizzle schema, then
`createRuns({ db, tables, resolve, authorize })`. `start({ definition, requester, data })` validates the first
form and opens the next step's tasks; `inbox(caller)` is what waits for someone, decisions to make and forms to
send alike (a form step is a task too: its requester's, or whoever its `assignment` names); `decide(task_id, …)`
records one decision and moves the run only when the step's `rule` is settled; `submit(run_id, …)` sends a form step; `cancel`, `amend` and
`reassign` are the other changes. An app with request and task tables of its own keeps them as a read model
written in the `recorded` hook, inside the same transaction. `resolve` says who an
`assignment` target is (people, or a position anyone entitled may claim) and `authorize` whether this caller
may decide now: only `{ verdict: 'allowed' }` is a yes; `true`, nothing or a misspelt word is refused as `unavailable`. Never work the path out yourself: the package asks the engine. Use Postgres for durable runs and the memory adapter for isolated tests.

A run started for something the app keeps says so once: `start({ …, subject: record.id })`. The package keeps
`subject` and never reads it; it is on every run and port, on a flow script's `req.subject`, and
`runs.of(subject)` answers that record's runs. A step whose `assignment` carries a due time (`due_in_hours`,
`due_in_business_days`, `due_in_hours_by`; spec 03 §4.2) opens tasks with a `due_at`. The package has no clock:
call `runs.overdue()` from your own schedule (a cron, a queue, a Worker's alarm). It answers each late task
once, and on a workflow with a flow script asks its `overdue` handler for effects. A late task still waits and
is decided as any other; `runs.dueSoon()` tells of each at three quarters of its time. With your own office hours and
holidays, hand in `calendar` (`workCalendar({ hours, holidays, timeZone })` of `@20baht/std/workdays`, or how to read it
in the transaction): a step that says `business_hours: true` counts its hours on it; without one a working day is 24
hours on the clock. Say who is told in `onDue`, called in the transaction that marks the task. Work that waits for
someone else is put on hold (`runs.hold(task, { by, reason })`, `runs.resume`) for one of the step's `hold_reasons`, its
time standing still meanwhile (spec 03 §4.2.1); a data-first app has all of it (`@20baht/platform/notices`). A flow script's `updateRecord` on
`@20baht/records` is carried out in the move's transaction by handing `recordEffects(records, { principal, tx,
tables })` to `createRuns`' `effects`; every other effect stays yours, after the commit. A data-first app has
`updateRecord`, `notify` and `sendWebhook` from `createFlowEffects` of `@20baht/platform/effects`
(`get_library('runs')`, `get_library('records')`).

**A table from Postgres.** `<baht-table>` posts a query; the server reads it with `parseTableQuery(body)`
(refuse when `!parsed.ok`), refuses a column that is not in the shape (`unknownColumn`), and writes
`where` / `orderBy` / `page` through drizzle's `sql`. Nothing the client sends becomes SQL text. Put your own
conditions (the tenant, the caller) beside its `where` with `and(...)`.

**Sign-in.** The browser: `createIdentityClient({ issuer, clientId, redirectUri, scopes, resource })`, then
`signIn(returnUrl)`, `handleCallback(location.href)` on the redirect page, and `getAccessToken()` in an
`HttpInterceptorFn` (the kit's `Api` goes through Angular's `HttpClient`, so interceptors apply). The server:
`createIdentityVerifier({ issuer, audience }).verify(bearer)` returns a token or `null`; a JWKS failure throws
`IdentityJwksError`, which is a 503, not a 401. Key users by `token.subject`. In a federation app the sign-in
pages, the guard and the interceptor live in one remote, with the session.

**Scopes on routes.** `resourceServer({ resource, authorizationServers, scopesSupported })` (from
`@20baht/elysia-resource-server/elysia`; the main entry is the framework-free check), then
`{ auth: true }` or `{ scope: 'tasks:read' }` on a route, and `caller` in the handler. Your own web client
unrestricted and everything else held to its scopes: `scopeLimited: (caller) => caller.clientId !== WEB_CLIENT_ID`
with `denyUnscoped: true`.

**An independent Elysia API as MCP tools.** `.use(openapi())` then `.use(mcpify({ auth: { resource, authorizationServers } }))`.
Tools come from the OpenAPI document, so a route needs `detail.summary` and a `response` schema to be a good
tool. `/mcp` is guarded by the same resource-server code.

## Rules of the family

- **Libraries ship no data that changes on someone else's schedule.** Holidays, org charts, option lists come
  from the host (a table, a registry), never from a package release.
- **Rich element props are properties, never attributes**: `[form]="schema"` in Angular, `el.form = schema` in
  plain DOM.
- **Wire JSON is snake_case** (`form_id`, `min_rows`); TypeScript props and events are camelCase.
- **Persist `validateSubmission(...).data`**, not the request body: rule-hidden and flag-off fields are cleared
  there.
- **Every error answer says a code and an id.** The `records`, `access`, `audit`, `definitions` and `app` routes
  send `x-20baht-code` and `x-request-id` (exposed for CORS) on Elysia, with or without AOT, and on the fetch
  handler. A body that is not JSON is `400 { reason: 'bad-body' }`; a failure is `500 { reason: 'failed' }`, never
  the error's text. Log through `onError(error, request, { requestId })` (on each plugin and on `defineApp`;
  `console.error` by default) and quote the id, not the message, to the person who reports it.
- **`@20baht/ui` is one install.** What markdown fields load (`marked`, `dompurify`) comes with it; a federation
  app still lists both, as it lists all it shares. An app whose pages are printed imports `@20baht/ui/css/print.css` (opt-in; the elements unfold themselves for paper). One with date fields imports `@20baht/ui/css/datepicker.css`.
- **A federation app lists `@20baht/engine` beside `@20baht/ui`**, and every host and remote is on the same
  `@20baht/*` and `@angular/*` versions: shared packages are strict singletons, and a mismatch fails at
  runtime, not at build.
- **Colours come from the `--baht-*` tokens**, not literals (the `bahtui` eslint preset's `no-raw-color` and
  `known-token` check it).
- **An optional enum in a route schema is `t.Optional(t.Union([t.Literal('a'), …]))`**, never
  `t.Optional(t.UnionEnum([...]))`: Elysia 1.4.32 hands the handler the enum's first value when the key was
  not sent (`@20baht/strict`'s `base` reports it as `bahtui/no-optional-union-enum`).

## Moving to newer versions

When replacing legacy form and table maps, migrate server and clients together to
`actions`, replace local prompt submission with `run`, and regenerate the SDK.
Before upgrading an older runs table, pause writes and test a backup restore.
See `get_library('runs')` for the `events` and `start_digest` migration with the
host's table prefix. Verify a pending task and a fresh start before reopening writes.

```sh
20baht update --dry-run   # every @20baht/* dependency to its latest, listed
20baht update             # write it, then bun install
```

It edits `package.json` files only. Read the libraries' changelogs for what changed, then `bun run check`. A
remote built in another repo needs the same update there. `Definitions.check()` answers a promise: await it
(the flow compiler now loads the first time a flow is checked).

## Where to read next

Everything below is on the `20baht` MCP server (`get_doc(id)` unless said otherwise):

| For | Read |
| --- | --- |
| Form and workflow JSON, rules, approval steps | skill `bahtui` (`guide/authoring`); `spec/00-overview` … `spec/07-naming-map` |
| Dashboards, live queries, scripts, sheets, spreadsheets | `spec/08-dashboard`, `spec/09-live`, `spec/10-scripts`, `spec/11-sheet`, `spec/12-spreadsheet` |
| Records, who may touch them, their trail, their pages | `spec/13-records`, `spec/14-access`, `spec/15-audit`, `spec/16-shell` |
| Elements, tokens, theming, SSR | `get_library('ui')`, `core/theming`, `core/ssr`, `core/frameworks/angular` (or `react`, `vanilla`); one element: `find_component`, `get_component` |
| Server validation | `get_library('validator')` |
| Host state | `get_doc('core/store')` |
| The CLI and what a scaffold contains | `get_library('cli')` |
| The exact TypeScript of a schema | `engine/types` (large: `get_doc('engine/types', { outline: true })`, then one `section`) |
| Any library | `get_library('<name>')`: its entry points, peers and README |

`get_doc('guide/ecosystem')` is this page, `list_libraries` the table above with current versions, and
`search_docs` finds a word across all of them.
