---
name: bahtui
description: Use when authoring or debugging a 20baht form, workflow or question array. Covers baht-form, baht-workflow, conditional CLI prompts, rules, approval steps, scripts, references and server validation.
---

# bahtui: one schema, every layer

One JSON schema drives everything. `@20baht/ui` renders it in the browser (Lit Web Components plus a
DOM-free rules engine), `@20baht/validator` re-runs the same engine on the server for every submission,
and `@20baht/ui/store` binds the state two-way for host code. Author once, validate everywhere.

| Package | Role |
| --- | --- |
| `@20baht/engine` | the headless engine on its own: rules, validators, workflow runtime, form session; no DOM |
| `@20baht/ui` | the `<baht-*>` elements, the engine re-exported (`/engine`), tokens, SSR |
| `@20baht/validator` | `parseSchema` gate, `validateSubmission`, `verifyReferences`, `exploreWorkflow`; peer `@20baht/engine` |
| `@20baht/ui/store` | key-value store bound to a form/workflow; React hooks |
| `@20baht/angular` | Angular adapter: generated typed directives on every `<baht-*>`, `[(value)]`, store signals |
| `@20baht/prompt` | Convert question arrays to named steps and collect validated answers |
| `@20baht/app` | Register a form target, result schema and authorized handler |
| `@20baht/cli` | Local prompts, remote actions, SDK generation, schema comparison and migration |
| `@20baht/dashboard` | a dashboard from one JSON definition (spec 08): `<baht-dashboard>`, the charts, `parseDashboard`, `dashboardData` for the server |
| `@20baht/stickers` | `<baht-sticker>` animated illustrations that follow the `--baht-*` tokens |
| `@20baht/ui/devtools` | development only: every element event and workflow step on one timeline, with the rule that won each field |

Engine, ui, validator, angular, cli and strict share one version and are released together; the others
version on their own. The rest of the family (sign-in, OAuth, the typed Angular client, tables, formats, working
days) and how an app puts them together is the `20baht` skill.
Check `list_libraries` (the `20baht` MCP server) or `npm view <pkg> version` before quoting a version.

## Start with questions

For a short wizard, save this as `questions.json`. Declare dependencies before the
questions that use them. Keep IDs stable when changing labels.

```json
[
  { "id": "name", "type": "input", "message": "ชื่อโปรเจกต์", "required": true },
  { "id": "backend", "type": "confirm", "message": "ใช้ backend ไหม" },
  { "id": "db", "type": "select", "message": "ใช้ DB อะไร",
    "choices": ["postgres", "mysql"], "when": { "backend": true }, "required": true }
]
```

```sh
20baht prompt questions.json
20baht prompt questions.json --schema --output setup.workflow.json
20baht prompt questions.json --answers answers.json --non-interactive
```

- `readPrompt(questions)` from `@20baht/prompt/schema` returns a named target for
  this array. Give `target.schema` to `<baht-workflow>` and the full target to
  `appForm(target, output, handler)`. For a standalone form, bind the form definition
  directly to `<baht-form>`. Use `@20baht/prompt/session` for a custom browser driver.
- A named step accepts flat answers such as `{"name":"demo","backend":true,"db":"mysql"}`.
  The full workflow uses answers keyed by step name. Check the shape before switching
  from the questions file to the exported workflow.
- Test a required visible field, a rejected option and a hidden stale value.
  With `backend: false`, even a supplied `db` must disappear from the canonical data.
  Try the Schema playground for local web, terminal, API and MCP previews.
  For live integration verify the authenticated action separately.
- See `get_library('prompt')` for supported question types and `get_doc('guide/ecosystem')`
  for remote submission, SDK generation and migrations.

## The authoring loop

1. **Read the reference, don't guess shapes.** The spec is the behaviour source of truth: on the `20baht` MCP
   server, `get_doc('spec/00-overview')` … `spec/06-example` (schema, fields, validators, rules, workflow,
   approval), `spec/07-naming-map` (spec names to code names) and `engine/types` (the exact TypeScript of a
   `FormDefinition` / `WorkflowDefinition`). Those pages are large: `get_doc(id, { outline: true })` lists a
   page's headings and `get_doc(id, { section })` returns one. The same server runs steps 3–5 for you
   (`parse_schema`, `evaluate_rules`, `walk_path`, `explore_workflow`, `validate_submission`).
2. **Write the schema** (`FormDefinition` or `WorkflowDefinition`). Wire keys are **snake_case**
   (`form_id`, `form_name`, `min_rows`, `options_from`).
3. **Gate the structure:** `parseSchema(json)` from `@20baht/validator` throws readable messages
   (unknown refs, duplicate keys, unsafe patterns, broken transitions, wrong key casing).
4. **Exercise the rules without a browser:** `evaluate(schema, data)` (visible/enabled/readonly/required/
   computed per `Form.key`) and `walkPath(schema, data)` (the forms a submission walks) from
   `@20baht/ui/engine`. Run **both** branches of every rule.
   For a workflow, `await exploreWorkflow(schema, { answers: { Request: [{ … }, { … }] }, invariant })` from
   `@20baht/validator` tries every order of those answers and decisions: `problems` (dead ends, loops, blocked
   moves, unreached steps) should be empty. One answer per branch.
5. **Test submissions:** `validateSubmission(schema, data, registry)` with a valid payload, an invalid one,
   and one smuggling a value into a rule-hidden field (it must come back cleared from `result.data`).
6. **Write the runs down** in the workflow's `tests` (spec 10 §14), so the next edit cannot quietly change
   where a request goes (below).
7. **In the browser**, `<baht-devtools>` (`@20baht/ui/devtools`, development only) shows every event and step on
   one timeline, why each field flag changed (`A.reason.visible → false (sick-needs-reason · hide)`), and puts a
   workflow back on any step.

### A workflow's tests

```json
"tests": [{
  "name": "A large purchase asks the CIO first",
  "req": { "user": { "id": "ann" } },
  "moves": [
    { "submit": { "amount": 250000 }, "to": "Cio_Approval", "assign": ["role:cio"], "effects": ["notify"] },
    { "decide": "approved", "to": "Manager_Approval" },
    { "decide": "approved", "end": "completed" }
  ]
}]
```

A move does one thing on the step the run stands on (`submit` data, or `decide` `approved` / `rejected` with a
`comment`) and expects what follows; every expectation is optional (`to`, `end`, `assign`, `effects`, where `[]`
holds that none were asked). `runWorkflowTests(workflow, { flow })` (`@20baht/engine`) answers
`{ name, ok, path, failure? }` per test; `path` is what `<baht-flow-graph>` takes as `trail`. The walk is the
server's own `advanceRun`, for a workflow on rules as for one with a flow. `submit` data is **not validated**: a
test is about the way a run goes, `validateSubmission` about what a form accepts. `parseSchema` gates the shape;
`@20baht/definitions` runs the tests on every check, and the first failure refuses the publish (a flow's tests
with no `registry.flow` are refused, never skipped).

### A worked workflow (runs as written)

```ts
const leave = {
  workflow_id: 'leave',
  forms: [
    { form_id: 'f1', form_name: 'Request', order: 1, fields: [
      { type: 'dropdown', key: 'kind', label: 'Leave type', required: true,
        options: [{ key: 'sick', label: 'Sick' }, { key: 'annual', label: 'Annual' }] },
      { type: 'number', key: 'days', label: 'Days', required: true, min: 1, max: 30 },
      { type: 'file', key: 'note', label: 'Doctor’s note' },
    ] },
    { form_id: 'f2', form_name: 'Manager', order: 2, kind: 'approval', fields: [] },
  ],
  rules: [{
    id: 'sick-note',
    when: { field: 'Request.kind', op: 'eq', value: 'sick' },
    then: [{ action: 'show', target: { form: 'Request', field: 'note' } },
           { action: 'required', target: { form: 'Request', field: 'note' } }],
    else: [{ action: 'hide', target: { form: 'Request', field: 'note' } }],
  }],
};
const schema = parseSchema(leave);
evaluate(schema, { Request: { kind: 'sick' } }).fields['Request.note'];  // visible, required
walkPath(schema, { Request: { kind: 'annual', days: 2 } });               // ['Request', 'Manager']
validateSubmission(schema, {
  Request: { kind: 'annual', days: 2, note: [/* smuggled */] },
  Manager: { decision: 'approved' },                                     // 'approved' | 'rejected'
}).data.Request;                                                          // { kind, days }: note cleared
```

Rule vocabulary: conditions `{ field, op, value | value_field }` combined with `and` / `or` / `not`; ops
`eq ne gt gte lt lte in not_in contains not_contains starts_with ends_with empty not_empty` (any other
`op` is refused by `parseSchema`; legacy camelCase operators are normalized on read); actions
`show hide enable disable readonly required optional`, `setValue` (with a value expression), and
`showForm hideForm skipForm`. Rules carry `priority` (higher wins, ties go to the later rule) and an
optional `flag`. Row-scoped rules address one repeater row: `Account.accounts[].type` in a condition,
`accounts[].last4` in a target (spec 02 §2a; show/hide/enable/disable/readonly/required only). A rule whose
condition reads a row ref must target row fields only: `parseSchema` rejects it otherwise. Ordering ops
(`gt gte lt lte`) are false when either side is empty.

Built-in field types: `text textarea markdown number currency email password dropdown multiselect tags
checkbox radio toggle rating range date time cron schedule file reference related label section repeater`
(`engine/types` is the authority). An app adds its own through `registry.fieldTypes`.

## Logic as one script (a workflow's `flow`)

When rules stop being readable, a workflow carries one script instead (spec 10 §13;
`@20baht/script`): `flow: { source }`, with `rules: []`, no `transitions` and no `on_reject`
(`parseSchema` refuses the pair).

```ts
export default flow({
  forms: { Request: { onChange: { amount(g, e) { g.setVisible('reason', e.newValue > 100000) } } } },
  on: {
    submitted(req) { return goto('Manager_Approval', { assign: ['manager'] }) },
    approved(req, step) { sendMail({ template: 'approved', to: 'requester' }) },
    rejected(req, step) { return end('rejected') },
  },
})
```

Handlers return where the run goes (`goto`, `end`; nothing: the next step in order) and ask effects
(`notify`, `sendMail`, `workNote`, `setField`, `updateRecord`, `runPlaybook`, `sendWebhook`) that come
back as data
for the host. Give every side the runners: `registry: { script: await loadScriptRunner(), flow: await
loadFlowRunner() }` on `<baht-workflow>`, `createRuns` (with `effects` to keep what was asked) and the
async validators. `extractFlow(source, { forms })` (`@20baht/script/flow`) reads the diagram
`<baht-flow-graph>` draws; `@20baht/definitions` compiles and checks the script on publish (the MCP
server's `check_definition` runs that check and returns the diagram); `<baht-script-editor kind="flow">`
edits it. A script may call `console.log` / `info` / `warn` / `error` / `debug`: the calls go to the
loaders' `onLog` (`loadFlowRunner({ onLog })`, `loadScriptRunner({ onLog })`: level, args as JSON, line,
handler, form), also what a handler logged before it threw; without `onLog` they do nothing.

A handler sees `req = { number, subject, data, previous, user, now }`: `subject` is what the run is about
(a record's id given at `start`, or `null`). `overdue(req, task)` is asked once for a task past its step's due
time and **asks for effects only**: a `goto` or `end` returned there is an error of the source, so the publish
is refused. `updateRecord(table, id, patch)` on `@20baht/records` is the one effect a library carries out
(`recordEffects`, in the move's transaction); the rest are the host's.

## Approval steps on a server

`<baht-workflow>` walks one person through a run. A workflow whose approval steps wait for other people
is kept on the server by **`@20baht/runs`**: it stores the run and each step's tasks, takes decisions,
and moves the run with the same engine (`advanceRun`, `settleStep`), so browser and server agree on the
path. An approval step says who decides it with `assignment` (`assign_to` targets and a `rule`: `any`,
`all` or `{ "quorum": n }`; spec 03 §4.1). The host answers two questions the JSON cannot: `resolve`
(who is this target, here) and `authorize` (may this caller decide, now). Do not walk the path or count
votes yourself. A form step is a task too (spec 03 §4.3): with no `assignment` it is its requester's to send;
with one (`rule` is `"any"` there) it is asked of whoever the targets name, a ticket a group resolves, say. A step may also say how long its people have (spec 03 §4.2): `due_in_hours`,
`due_in_business_days`, or `due_in_hours_by` (`{ fields, hours }`: hours looked up by answers collected before
the step, their values joined with `-`); `due_in_business_days` counts first, then a `due_in_hours_by` match,
then `due_in_hours`. Each is a number above 0 or `parseSchema` refuses it. `business_hours: true` makes the hours
office hours on the app's one calendar. `hold_reasons` (`[{ key, label, stops_clock }]`) lists why its work may be put on
hold (§4.2.1); the clock stops unless the reason says `stops_clock: false`. Late is not a state: the task still
waits, and the server is told once when the host calls `runs.overdue()`. Details: the `20baht` skill and `get_library('runs')`.

## Hard rules (engine invariants; violating one is always a bug)

- Refs are `formName.fieldKey`. Keys and form names contain no dots and are never `__proto__` /
  `constructor` / `prototype`.
- `eq`/`ne` are strict (`"5"` ≠ `5`); ordering ops coerce, but are false when either side is empty
  (`null`, missing, `''`, `[]`).
- Rule-hidden or flag-off fields are cleared from the payload and excluded from validation, on the client
  and on the server. Persist `result.data`, never the raw body.
- Patterns nesting or overlapping quantifiers of varying length (`(a+)+`, `(\w|\d)+`, `(\d{1,3},?)+`) are
  rejected, and a pattern never runs on input past the field's `max_length` (1024 when unset; 10000 at most).
- Repeaters nest one level only; row errors read `key[i].subKey`.
- Functions never travel in JSON: formatters, validators, option fetchers, uploaders, scripts and reference
  lookups are named in JSON and resolved from a `Registry` passed as a property.
- Rich element props are set as **properties**: `el.workflow = json`, never `setAttribute`.

## Building an app on the libs

```bash
bun add @20baht/ui @20baht/validator   # + @20baht/stickers for art
```

- **Client:** `import '@20baht/ui'` (registers every `<baht-*>`) or per-tag
  `@20baht/ui/components/<name>`; `import '@20baht/ui/tokens.css'`. Fonts are not bundled: load
  Anuphan, Archivo (width axis) and IBM Plex Mono yourself. Optional peers, only when used: `date` fields
  need `@20baht/ui/css/datepicker.css` (the calendar is bahtui's own); `markdown` fields need `marked` + `dompurify`;
  SSR needs `@lit-labs/ssr`. **Angular:** `@20baht/angular` (`imports: [BAHT_UI]`, typed outputs,
  `[(value)]`). Other recipes: `get_doc('core/frameworks/react')` (or `angular`, `vanilla`).
- **Server:** `parseSchema` when a schema is stored or at boot; `validateSubmission` per POST, then
  `await verifyReferences(schema, result.data, registry)` when the schema has `reference` fields. Strict by
  default: an unregistered `custom` validator or `submit` script is an issue.
- **Host state:** `createBahtStore()` + `store.bind(el)`; React hooks from `@20baht/ui/store/react`.
- **Stickers:** `import '@20baht/stickers/all'` then `<baht-sticker name="piggy-bank">`, or one icon from
  `@20baht/stickers/icons/<name>` (`get_library('stickers')`).
- **Scaffolding:** `bunx @20baht/cli create <name>` (the `20baht` skill says what it wires); a page with a
  form from the field DSL: `20baht g module <name> --fields "title:text:required,qty:number:min=1"`.

## Deeper guides

On the `20baht` MCP server, when the work sits inside one library, `get_library('<name>')` gives its entry
points, peers and README:

- `get_library('ui')`: elements, engine, tokens; `core/theming` and `core/ssr` for those two
- `get_library('validator')`: server validation, `parseSchema`, `verifyReferences`, the Elysia route helpers
- `get_doc('core/store')`: two-way binding, React hooks
- `get_library('cli')`: scaffolding and the field DSL
- `find_component('<what it does>')`, then `get_component('<tag>')`: one element's props, events and slots
