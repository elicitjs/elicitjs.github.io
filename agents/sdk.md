# Agent SDK (`elicitjs/agent`)

> Source: https://elicitjs.github.io/agents/sdk/ · Elicit.js 0.9.0-alpha.0

Use `elicitjs/agent` to choose which charts a model can generate. The SDK checks the result and turns the person’s edits into a reply for the model.

## Install the SDK

Install the alpha release of `elicitjs` in your app. The package includes the `elicitjs/agent` entry point from version `0.7.0-alpha.2`.

```bash
npm install elicitjs@alpha d3@7
node -e "import('elicitjs/agent').then(m => console.log(typeof m.createCatalog))"
```

The check prints `function`. You can build a catalog and validate specs in a browser, an Edge runtime or Node. Use the SDK in a chat app, a Vercel AI SDK loop or a LangGraph workflow. The SDK runs independently of the MCP server.

## Scope what an agent can generate

The full Elicit.js grammar spans survey widgets, diagram boards, custom marks, edits, constraints, guides and layouts. `createCatalog(options)` restricts an agent to a smaller vocabulary, compiles a prompt that describes only those keywords and produces a pruned JSON Schema for structured model outputs.

```js
import { createCatalog } from "elicitjs/agent";

const catalog = createCatalog({
  preset: "questions",
  maxWidth: 560,
});

// Send systemPrompt and outputSchema to your model.
const systemPrompt = catalog.prompt();
const outputSchema = catalog.schema({
  target: "structured",
});
```

`CATALOG_PRESETS` defines seven starting slices:

- `questions` enables the survey widgets (`likert`, `multipleChoice`, `slider`, `matrix`, `ranking`, `allocation`, `probabilityTokens`, `interval`, `histogram`, `region`, `thermometer`, `labeledValue`, `lineCone`).
- `boards` enables the 14 diagram and board widgets (`kanban`, `dataModel`, `flowchart`, `conceptMap`, `causalMap`, `decisionTree`, `stateMachine`, `architecture`, `swimlanes`, `classDiagram`, `sequence`, `phases`, `cardSort`, `whiteboard`).
- `quantitative` enables quantitative widgets plus core chart marks (`barY`, `point`, `line`, `area`, `arc`, `waffle`, `trend` and related edits and constraints).
- `spatial` enables map marks (`geoTile`, `geoBasemap`, `geoPoint`, `geoLine`, `geoPolygon`, `geoRect`, `geoText`) and geo edits.
- `diagrams` enables board widgets alongside `node`, `link`, `sticker` and network, hierarchy and set edits and layouts.
- `glyphs` enables `composite`, `face`, `needle`, `shape`, `arc` and direct manipulation edits for custom glyphs.
- `full` enables every keyword in the library.

Pass `widgets`, `marks`, `edits`, `constraints`, `guides`, `elements`, `layouts` or `looks` to override any bucket of the preset. Each option takes `true`, `false` or an explicit list of keyword names. `createCatalog` throws with closest keyword suggestions if a list names an unknown keyword.

`catalog.schema({ target })` prunes `spec.schema.json` to the enabled keywords and deletes unreachable definitions. `target` defaults to `"json-schema"` for standard Draft 2020-12 validators such as Ajv. Pass `target: "structured"` to remove keywords that OpenAI, Anthropic and Gemini structured-output decoders reject and to set `additionalProperties: false` on object definitions.

## API reference

### `createCatalog(options)`

Builds a scoped vocabulary for an agent from `elicitjs/agent`. A catalog compiles a system prompt, builds a pruned JSON Schema for structured output, validates specs against the catalog’s allowlist, repairs common slips and compiles specs for `Elicit()`.

No JSON form: this is called in JavaScript.

```ts
createCatalog({ preset?, widgets?, marks?, edits?, constraints?, guides?, elements?, layouts?, looks?, maxWidth?, examples? }) → AgentCatalog
catalog.prompt({ mode?, header?, includeBoardData?, includeExamples? }) → string
catalog.schema({ target?, title?, baseSchema? }) → Record<string, unknown>
catalog.validate(json, options?) → ValidationResult
catalog.repair(json, options?) → RepairResult
catalog.compile(json, { repair?, lossy?, validate?, functions? }) → CatalogCompileResult
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `preset` | `'questions' \| 'boards' \| 'quantitative' \| 'spatial' \| 'diagrams' \| 'glyphs' \| 'full'` | `'full'` | Starts the catalog from a built-in slice in `CATALOG_PRESETS`. `questions` enables survey widgets only. `boards` enables diagram widgets only. `quantitative`, `spatial`, `diagrams` and `glyphs` scope custom specs to each domain. |
| `widgets / marks / edits / constraints / guides / elements / layouts / looks` | `boolean \| string[]` | `from preset` | Overrides one bucket of the preset. `true` allows every keyword in the bucket, `false` disables the bucket and a list allows only those keywords. An unknown keyword throws with closest suggestions. |
| `maxWidth` | `number` |   | Adds a width limit to `prompt()`, `validate()` and `repair()`. |
| `examples` | `Array<{ title: string, spec: object }>` | `[]` | Few-shot JSON specs appended by `prompt()` unless `includeExamples: false`. |
| `catalog.schema({ target })` | `'json-schema' \| 'structured'` | `'json-schema'` | Prunes `spec.schema.json` to the catalog’s enabled keywords and removes unreachable definitions. `"structured"` also strips unsupported keywords and sets `additionalProperties: false` for OpenAI, Anthropic and Gemini structured outputs. |
| `catalog.compile(json, options)` | `{ repair?, lossy?, validate?, functions? }` | `{ repair: false, lossy: false, validate: true }` | Runs optional repair, validates the spec against the catalog, throws a single batched error if validation finds errors, and returns `{ spec, json, repairs, validation }`. |

Returns / emits: An `AgentCatalog` with `allow`, `prompt`, `schema`, `validate`, `repair` and `compile`.

## Where next

1. [Validate and repair a spec](https://elicitjs.github.io/agents/sdk/validation.md) before mounting the chart.
2. [Read an answer](https://elicitjs.github.io/agents/sdk/readback.md) after the person edits the chart.

- **[Co-authoring & exchange](https://elicitjs.github.io/agents/co-authoring.md)** wraps a live chart with revision checks, delta writes and readiness rules.
- **[MCP server](https://elicitjs.github.io/agents/mcp.md)** shows how `elicitjs-mcp` wires `elicitjs/agent` into a chat card and headless spec checker.
- **[JSON specs](https://elicitjs.github.io/json.md)** documents the declarative JSON grammar that `validateSpec`, `repairSpec` and `createCatalog` operate on.
