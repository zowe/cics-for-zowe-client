# CICS Code Generation System — Design Document

## Table of Contents
1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Component Design](#component-design)
4. [Data Flow](#data-flow)
5. [Diagrams](#diagrams)
6. [Extension Points](#extension-points)
7. [Known Design Gaps](#known-design-gaps)

---

## Overview

The CICS Code Generation System is a template-based code generator that produces SDK and CLI code for CICS resources from a single JSON specification. Resources are the primary organising unit: each resource declares the actions it supports, and the generator derives all naming, constants, and file structure from that declaration.

### Key Features
- **Single Source of Truth**: All resource definitions in `resourceSpecification.json`
- **Template-Based Generation**: Handlebars templates for consistent code structure
- **Multi-Package Support**: Generates code for the SDK and CLI packages
- **Automated Testing**: Generates unit tests alongside implementation code
- **CI Integration**: The `Codegen Check` GitHub workflow runs `pnpm run codegen` and fails if the working tree changes
- **Hand-written Coexistence**: Files without the `GENERATED FILE - DO NOT EDIT MANUALLY` header are never overwritten by the group/test templates (see [`skipIfHandWritten`](#3-generator-generatets))

### Running the Generator

| Script | Run from | Effect |
|---|---|---|
| `pnpm run codegen` | repo root | `pnpm --filter cics-codegen run generate`; used by CI |
| `pnpm run generate` | `codegen/` | `ts-node generate.ts` |

### Supported Packages

| Package | Status |
|---|---|
| `packages/sdk` | Fully generated |
| `packages/cli` | Partially generated — `enable`, `disable`, `open`, `close` fully; `define`, `delete`, `discard`, `install`, `refresh` for Program only — see [Known Design Gaps](#known-design-gaps) |
| `packages/vsce` | Not yet in scope |

---

## System Architecture

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      Code Generation System                       │
├──────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌──────────────────┐          ┌──────────────────┐              │
│  │  Specification   │─────────▶│  JSON Schema     │              │
│  │  (JSON)          │          │  Validator       │              │
│  └──────────────────┘          └──────────────────┘              │
│           │                              │                         │
│           │                              ▼                         │
│           │                     ┌────────────────┐                │
│           └────────────────────▶│   Generator    │                │
│                                 │  (TypeScript)  │                │
│                                 └────────────────┘                │
│                                          │                         │
│                    ┌─────────────────────┼────────────────────┐   │
│                    ▼                     ▼                     ▼   │
│          ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│          │  SDK Templates  │  │  CLI Templates   │  │ Test Templates   │
│          │  (Handlebars)   │  │  (Handlebars)    │  │ (Handlebars)     │
│          └─────────────────┘  └──────────────────┘  └──────────────────┘
│                    │                     │                     │    │
│                    └─────────────────────┼─────────────────────┘    │
│                                          ▼                           │
│                               ┌─────────────────────┐               │
│                               │   Generated Code    │               │
│                               │   - SDK resources   │               │
│                               │   - CLI handlers    │               │
│                               │   - Unit tests      │               │
│                               └─────────────────────┘               │
└──────────────────────────────────────────────────────────────────┘
```

### Repository Structure

```
cics-for-zowe-client/
├── codegen/
│   ├── resourceSpecification.json        # Single source of truth
│   ├── resourceSpecification.schema.json # Validates the spec
│   ├── generate.ts                        # Main generator
│   ├── templates/
│   │   ├── sdk/
│   │   │   ├── resource.file.hbs          # One file per resource
│   │   │   ├── resource.index.hbs
│   │   │   ├── parms.interface.hbs        # One interface per resource
│   │   │   ├── doc.index.hbs
│   │   │   ├── utils.resourceactions.hbs
│   │   │   ├── utils.index.hbs
│   │   │   └── constants.hbs
│   │   ├── cli/
│   │   │   ├── resource.definition.hbs    # Generic — covers Pattern A and Pattern B
│   │   │   ├── resource.handler.hbs       # Pattern A (shared handler) and Pattern B (per-resource handler)
│   │   │   ├── group.definition.hbs       # Children list driven by spec
│   │   │   ├── strings.en.snippet.hbs
│   │   │   └── en.ts.hbs
│   │   └── tests/
│   │       ├── sdk.resource.unit.test.hbs
│   │       ├── cli.resource.definition.unit.test.hbs
│   │       ├── cli.resource.handler.unit.test.hbs   # Pattern B handler test
│   │       ├── cli.shared.handler.unit.test.hbs     # Pattern A handler test
│   │       └── cli.group.definition.unit.test.hbs
│   ├── package.json                       # `generate` script (ts-node generate.ts)
│   └── docs/
│       ├── codegen.md                     # User guide
│       ├── DESIGN.md                      # This document
│       └── CLI_CODEGEN_ROADMAP.md         # CLI ownership roadmap
│
└── packages/
    ├── sdk/
    │   ├── src/
    │   │   ├── resources/              # ✅ Fully generated
    │   │   │   ├── LocalFile.ts
    │   │   │   ├── Program.ts
    │   │   │   ├── URIMap.ts
    │   │   │   ├── Library.ts
    │   │   │   └── index.ts
    │   │   ├── doc/                    # ✅ Fully generated
    │   │   │   ├── ILocalFileParms.ts
    │   │   │   └── ...
    │   │   ├── utils/                  # ✅ Fully generated
    │   │   │   ├── ResourceActions.ts
    │   │   │   └── index.ts
    │   │   └── constants.ts            # ✅ Fully generated
    │   └── __tests__/__unit__/         # ✅ Fully generated
    │
    └── cli/
        ├── src/
        │   ├── -strings-/en.ts              # ✅ Generated (static template)
        │   ├── common/
        │   │   └── LocalFileHandler.ts      # ✅ Generated (Pattern A)
        │   ├── enable/                      # ✅ Generated: group + localFile, program, urimap
        │   ├── disable/                     # ✅ Generated: group + localFile, program, urimap
        │   ├── open/                        # ✅ Generated: group + localFile
        │   ├── close/                       # ✅ Generated: group + localFile
        │   ├── define/                      # ◐ program generated; group + other resources hand-written
        │   ├── delete/                      # ◐ program generated; group + other resources hand-written
        │   ├── discard/                     # ◐ program generated; group + other resources hand-written
        │   ├── install/                     # ◐ program generated; group + other resources hand-written
        │   ├── refresh/                     # ◐ program generated; group hand-written
        │   └── get/, add-to-list/, remove-from-list/   # ✗ Not generated (manually maintained)
        └── __tests__/__unit__/              # Generated tests sit next to their generated sources
```

---

## Component Design

### 1. Resource Specification (`resourceSpecification.json`)

The specification is organised hierarchically:

```json
{
  "resources": {
    "ResourceName": {
      "identifier": { /* metadata */ },
      "actions": [ /* action references or inline definitions */ ],
      "additionalOptions": [ /* optional: extra fields in Parms interface */ ]
    }
  },
  "actions": {
    "ActionName": {
      "identifier": { /* metadata */ },
      "options": [ /* option references or inline definitions */ ]
    }
  },
  "options": {
    "OptionName": { /* option definition */ }
  }
}
```

**Design Principles:**
- Resources are the primary organising unit
- Actions and options can be shared across resources
- Inline definitions allow resource-specific customisation
- `additionalOptions` adds fields to the Parms interface that aren't tied to a specific action (e.g. backward-compat fields for Define operations)
- All naming, constants, and file paths are derived — nothing is manually specified

**Special identifier fields:**

| Field | Purpose | Example |
|---|---|---|
| `snakeKey` | Overrides the `SCREAMING_SNAKE` suffix used for constants. Needed when the naive capitalisation split would be wrong. | `CICSURIMap` → `URI_MAP` (without: `U_R_I_M_A_P`) |
| `constantName` | Overrides the full resource-type constant name. For legacy resources that predate the `CICS_CMCI_` prefix convention. | `CICS_URIMAP` instead of `CICS_CMCI_URI_MAP` |

### 2. JSON Schema Validator (`resourceSpecification.schema.json`)

Referenced from `resourceSpecification.json` via `$schema`, so editors validate the spec as it is edited. `generate.ts` only does `JSON.parse` on the spec and does not run schema validation itself, so a spec that violates the schema may still fail later during derivation (e.g. `Action "X" not found in spec.actions`). The schema currently covers the SDK-facing structure only; the CLI fields (`cliName`, `cliDir`, `cliClass`, `cliAliases`, `cliPositionalName`, `useSharedHandler`, `noCicsPlex`, `sdkFunction`, `cliOnly`, `extraPositionals`, `urimapVariant`, `getAction`) and the root `groupMeta` section are not yet described in it. The schema checks:
- Required fields are present
- Data types are correct
- Referenced shared actions and options exist
- Naming conventions are followed

### 3. Generator (`generate.ts`)

**Class: `ResourceGenerator`**

```
┌──────────────────────────────────────────────────────────────────┐
│                       ResourceGenerator                           │
├──────────────────────────────────────────────────────────────────┤
│ - spec: ResourceSpecification                                     │
│ - templateDir: string                                             │
│ - outputDir: string                                               │
│ - generatedTestFiles: string[]                                    │
├──────────────────────────────────────────────────────────────────┤
│ + generateAll(): void                                             │
│ - generateSDK(resources): void                                    │
│ - generateCLI(resources): void                                    │
│ - generateTests(resources): void                                  │
│ - deriveResources(): DerivedResource[]                            │
│ - deriveResource(name, resource): DerivedResource                 │
│ - deriveAction(action, resourceName): DerivedAction               │
│ - deriveOptions(options): DerivedOption[]                         │
│ - deriveParameters(options): DerivedParameter[]                   │
│ - generateFromTemplate(template, output, context): void           │
│ - ensureDir(path): void                                           │
│ + runTests(): void                                                │
└──────────────────────────────────────────────────────────────────┘
```

The generator is run as a script (`if (require.main === module)`) with `outputDir` set to `../packages`. `generateAll()` calls three sub-generators in sequence:
1. `generateSDK()` — runs over all resources in the spec (actions marked `cliOnly` are excluded)
2. `generateTests()` — generates SDK unit tests for all resources
3. `generateCLI()` — runs over every resource that sets `cliName` or `useSharedHandler` on its identifier (`CICSLocalFile`, `CICSProgram`, `CICSURIMap`). Entries are grouped by action group (`groupMap`); for each group it renders the group definition, group test, and per-resource definition, handler and tests.

`generateFromTemplate(..., skipIfHandWritten)` is used for group definitions, group tests, SDK tests and Pattern B handler tests. When the target file exists and has no `GENERATED FILE - DO NOT EDIT MANUALLY` header it is treated as hand-written and skipped.

### 4. Templates (`templates/`)

Each template is Handlebars (`.hbs`). The generator compiles a template once and renders it with a `DerivedResource` or `DerivedAction` context object.

**SDK templates** — generic; rendered once per resource:

| Template | Output per resource |
|---|---|
| `sdk/resource.file.hbs` | `packages/sdk/src/resources/<Resource>.ts` |
| `sdk/resource.index.hbs` | `packages/sdk/src/resources/index.ts` |
| `sdk/parms.interface.hbs` | `packages/sdk/src/doc/I<Resource>Parms.ts` |
| `sdk/doc.index.hbs` | `packages/sdk/src/doc/index.ts` |
| `sdk/utils.resourceactions.hbs` | `packages/sdk/src/utils/ResourceActions.ts` |
| `sdk/utils.index.hbs` | `packages/sdk/src/utils/index.ts` |
| `sdk/constants.hbs` | `packages/sdk/src/constants.ts` |

**CLI templates:**

| Template | Pattern | Output |
|---|---|---|
| `cli/resource.definition.hbs` | A + B | `packages/cli/src/<group>/<resourceDir>/<Resource>.definition.ts` |
| `cli/resource.handler.hbs` | A — `{{#if useSharedHandler}}` branch | `packages/cli/src/common/<Resource>Handler.ts` |
| `cli/resource.handler.hbs` | B — `{{else}}` branch | `packages/cli/src/<group>/<resourceDir>/<Resource>.handler.ts` |
| `cli/group.definition.hbs` | — | `packages/cli/src/<group>/<Group>.definition.ts` (children built from `imports[]`) |
| `cli/en.ts.hbs` | — | `packages/cli/src/-strings-/en.ts` |

Pattern A = `useSharedHandler: true` (CICSLocalFile) — definition points at the shared handler in `src/common/`; no per-action handler file is generated. One file handles all actions for the resource.
Pattern B = all other resources — definition and handler are co-located in the same subdirectory.

**Test templates** — rendered once per resource×action combination:

| Template | Output |
|---|---|
| `tests/sdk.resource.unit.test.hbs` | `packages/sdk/__tests__/__unit__/<action>/<Action>.<resource>.unit.test.ts` |
| `tests/cli.resource.definition.unit.test.hbs` | `packages/cli/__tests__/__unit__/<group>/<resourceDir>/<Resource>.definition.unit.test.ts` |
| `tests/cli.shared.handler.unit.test.hbs` (Pattern A) | `packages/cli/__tests__/__unit__/<group>/<resourceDir>/<Resource>.handler.unit.test.ts` |
| `tests/cli.resource.handler.unit.test.hbs` (Pattern B) | `packages/cli/__tests__/__unit__/<group>/<resourceDir>/<Resource>.handler.unit.test.ts` |
| `tests/cli.group.definition.unit.test.hbs` | `packages/cli/__tests__/__unit__/<group>/<Group>.definition.unit.test.ts` |

---

## Data Flow

### Generation Process

```
resourceSpecification.json
          │
          ▼
  Parse & validate against schema
          │
          ▼
  deriveResources()
  ┌────────────────────────────────────────────────────────────┐
  │ For each resource:                                          │
  │   • Remove "CICS" prefix → SDK file name                   │
  │   • Split on capitals → SCREAMING_SNAKE_CASE constant      │
  │   • Build interface name (IPascalCaseParms)                 │
  │   • For each action:                                        │
  │       – Resolve shared or inline action definition          │
  │       – Derive function name (camelCase: group+ResourceName)│
  │       – Resolve shared or inline options                    │
  │       – Derive SDK parameters from options                  │
  └────────────────────────────────────────────────────────────┘
          │
          ├──▶ generateSDK()   — renders one file per resource
          │
          ├──▶ generateTests() — renders one SDK test file per resource×action
          │
          └──▶ generateCLI()   — for each CLI-enabled resource: shared handler,
                                  en.ts, then per action group: group definition,
                                  resource definitions, handlers and tests
```

### Property Derivation Example

```
Input: "CICSLocalFile"
  │
  ├─▶ Strip "CICS" prefix ──▶ "LocalFile"
  │       │
  │       ├─▶ SDK file name:     LocalFile.ts
  │       └─▶ Parms interface:   ILocalFileParms
  │
  └─▶ Split on capitals, join with "_", uppercase
          │
          └─▶ "LOCAL_FILE"
                  │
                  ├─▶ Resource type constant:  CICS_CMCI_LOCAL_FILE
                  ├─▶ Criteria field constant: CICS_CMCI_LOCAL_FILE_CRITERIA_FIELD
                  ├─▶ Max length constant:     CICS_CMCI_LOCAL_FILE_MAX_LENGTH
                  └─▶ Busy values constant:    CICS_CMCI_LOCAL_FILE_BUSY_VALUES

  snakeKey / constantName override fields skip the derivation above
  when the naive algorithm would produce an incorrect result.
```

### Action Resolution

```
Action entry in spec
        │
        ▼
  Is it a string?
  ├── Yes ──▶ Look up in spec["actions"] ──▶ Not found? → throw error
  └── No  ──▶ Use the inline object directly
        │
        ▼
  Extract identifier (name, group, aliases, description, verbs)
        │
        ▼
  Derive function name = camelCase(group) + PascalCase(resourceName)
  e.g. group="enable", resource="LocalFile" → "enableLocalFile"
        │
        ▼
  Resolve options (shared lookup or inline)
        │
        ▼
  Derive SDK parameters from resolved options
        │
        ▼
  Return DerivedAction
```

---

## Diagrams

### Class Diagram

```
┌──────────────────────────────────────────────┐
│              ResourceSpecification            │
├──────────────────────────────────────────────┤
│ + resources: Record<string, Resource>         │
│ + actions?:  Record<string, ActionDefinition> │
│ + options?:  Record<string, OptionDefinition> │
└──────────────────────────────────────────────┘
                      │ contains
                      ▼
┌──────────────────────────────────────────────┐
│                   Resource                    │
├──────────────────────────────────────────────┤
│ + identifier:       ResourceIdentifier        │
│ + actions:          (string|ActionReference)[]│
│ + additionalOptions?: string[]                │
└──────────────────────────────────────────────┘
          │ has                    │ references
          ▼                        ▼
┌────────────────────┐   ┌────────────────────────┐
│ ResourceIdentifier │   │    ActionDefinition     │
├────────────────────┤   ├────────────────────────┤
│ aliases?: string[] │   │ identifier: ActionIdent │
│ humanNameSingular  │   │ options?: (string|Opt)[]│
│ humanNamePlural?   │   │ updateAttribute?        │
│ primaryKey         │   └────────────────────────┘
│ maxPrimaryKeyLength│             │ has
│ snakeKey?          │             ▼
│ constantName?      │   ┌────────────────────────┐
└────────────────────┘   │   ActionIdentifier      │
                         ├────────────────────────┤
                         │ name: string            │
                         │ aliases?: string[]      │
                         │ group: string           │
                         │ description: string     │
                         │ verb: string            │
                         │ verbPastTense: string   │
                         └────────────────────────┘
```

### Sequence Diagram — Code Generation

```
User         Generator      Specification    Templates     FileSystem
 │               │                │              │              │
 │ pnpm run       │                │              │              │
 │ codegen       │                │              │              │
 ├──────────────▶│                │              │              │
 │               │ Load & Parse   │              │              │
 │               ├───────────────▶│              │              │
 │               │◀───────────────┤              │              │
 │               │                │              │              │
 │               │  deriveResources() ───────────┤              │
 │               │  ┌─────────────────────────┐  │              │
 │               │  │ For each resource        │  │              │
 │               │  │   derive properties      │  │              │
 │               │  │   derive actions/options │  │              │
 │               │  └─────────────────────────┘  │              │
 │               │                │              │              │
 │               │  generateSDK() / generateCLI()│              │
 │               │  ┌─────────────────────────┐  │              │
 │               │  │ For each output file     │  │              │
 │               │  │   Load template          ├─▶│              │
 │               │  │   Render with context    │◀─┤              │
 │               │  │   Write output           ├──┼─────────────▶│
 │               │  └─────────────────────────┘  │              │
 │               │                │              │              │
 │               │  generateTests()              │              │
 │               │  ┌─────────────────────────┐  │              │
 │               │  │ For each resource×action │  │              │
 │               │  │   Render test template   ├─▶│              │
 │               │  │   Write test file        ├──┼─────────────▶│
 │               │  └─────────────────────────┘  │              │
 │◀──────────────┤                │              │              │
 │ Complete      │                │              │              │
```

---

## Extension Points

### Adding a New Resource

1. Add an entry to `resources` in `resourceSpecification.json`:

```json
{
  "resources": {
    "CICSNewResource": {
      "identifier": {
        "humanNameSingular": "New Resource",
        "humanNamePlural": "New Resources",
        "primaryKey": "name",
        "maxPrimaryKeyLength": 8
      },
      "actions": ["ENABLE", "DISABLE"]
    }
  }
}
```

2. Run `pnpm run codegen` (from the repo root).

Generated SDK files:
- `packages/sdk/src/resources/NewResource.ts`
- `packages/sdk/src/doc/INewResourceParms.ts`
- `packages/sdk/__tests__/__unit__/enable/Enable.newResource.unit.test.ts`
- `packages/sdk/__tests__/__unit__/disable/Disable.newResource.unit.test.ts`

> CLI files are only generated for resources that set `cliName` or `useSharedHandler` in their `identifier` (plus `cliDir`, `cliClass`, `cliAliases` and `cliPositionalName` as needed). Without those fields the resource is SDK-only, as `CICSLibrary` is today.

### Adding a New Shared Action

1. Define it in the `actions` section:

```json
{
  "actions": {
    "REFRESH": {
      "identifier": {
        "name": "REFRESH",
        "group": "refresh",
        "description": "Refresh a resource in CICS",
        "verb": "refreshing",
        "verbPastTense": "refreshed"
      },
      "options": []
    }
  }
}
```

2. Reference it by name in any resource's `actions` array:

```json
"actions": ["ENABLE", "DISABLE", "REFRESH"]
```

3. Run `pnpm run codegen`.

### Adding a New Shared Option

1. Define it in the `options` section:

```json
{
  "options": {
    "TIMEOUT": {
      "name": "timeout",
      "type": "number",
      "defaultValue": 30,
      "description": "Timeout in seconds."
    }
  }
}
```

2. Reference it by name in an action's `options` array.

3. Run `pnpm run codegen`.

### Adding a New Template

1. Create a `.hbs` file in the appropriate `templates/` subdirectory.
2. Add a `generateFromTemplate()` call in the relevant generator method (`generateSDK`, `generateCLI`, `generateTests`).
3. The context passed to the template is a `DerivedResource` or a subset of it — refer to the `DerivedResource` / `DerivedAction` interfaces in `generate.ts` for available fields.

---

## Known Design Gaps

> These are current limitations of the CLI generation layer. They are documented here as the authoritative record of what needs to change.

### 1. Part of the CLI surface is still hand-written

`enable`, `disable`, `open` and `close` are fully generated. `define`, `delete`, `discard`, `install` and `refresh` are modelled in the spec for `CICSProgram` only (as `cliOnly` actions); their other resources (Transaction, Bundle, WebService, URIMap variants) and their group definitions are hand-written. The `get`, `add-to-list` and `remove-from-list` groups are not modelled at all. Adding a group requires an entry in `groupMeta` and resources declaring the action.

See [CLI_CODEGEN_ROADMAP.md](CLI_CODEGEN_ROADMAP.md), Phase 5.

### 2. Group definitions are skipped when hand-written

The generated group definition builds `children` from the spec (`imports[]`), but for groups that still contain hand-written resources (`define`, `delete`, `discard`, `install`, `refresh`) the existing group file has no generated header, so `skipIfHandWritten` leaves it untouched. Hand-written resources must be wired into those group files manually until they are modelled in the spec.

### 3. i18n strings are not spec-driven

`src/-strings-/en.ts` is rendered from the static `en.ts.hbs` template. New resources or groups require manual edits to that template (see Roadmap Phase 6).
