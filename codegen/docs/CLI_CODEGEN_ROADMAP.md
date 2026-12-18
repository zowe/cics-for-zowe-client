# CLI Codegen Roadmap

> **Scope**: This document covers only the CLI package (`packages/cli`). It starts
> from the current state, identifies every gap, and defines the end-state where
> `codegen` owns the entire CLI surface area — every action group, every resource,
> every handler, every i18n string block, and every test file.

---

## Table of Contents

1. [Current State Audit](#1-current-state-audit)
2. [Target Architecture](#2-target-architecture)
3. [Gap Analysis](#3-gap-analysis)
4. [Implementation Phases](#4-implementation-phases)
   - [Phase 1 — Generic resource definition template](#phase-1--generic-resource-definition-template) ✅
   - [Phase 2 — Generic per-resource handler template](#phase-2--generic-per-resource-handler-template) ✅
   - [Phase 3 — Dynamic group definition children list](#phase-3--dynamic-group-definition-children-list) ✅
   - [Phase 4 — Bring open / close under codegen](#phase-4--bring-open--close-under-codegen) ✅
   - [Phase 5 — Bring all remaining action groups under codegen](#phase-5--bring-all-remaining-action-groups-under-codegen--in-progress) 🚧
   - [Phase 6 — i18n strings fully driven by spec](#phase-6--i18n-strings-fully-driven-by-spec)
   - [Phase 7 — Generic test templates for all patterns](#phase-7--generic-test-templates-for-all-patterns)
5. [Template Inventory — Before & After](#5-template-inventory--before--after)
6. [Data-flow Diagrams](#6-data-flow-diagrams)
7. [Spec Schema Extensions Required](#7-spec-schema-extensions-required)
8. [File-ownership Matrix](#8-file-ownership-matrix)
9. [Migration Strategy](#9-migration-strategy)
10. [Acceptance Criteria](#10-acceptance-criteria)

---

## 1. Current State Audit

> **Updated to reflect Phases 1–4 plus the first part of Phase 5** (`CICSProgram` is now
> modelled in the spec for `enable`, `disable`, `define`, `delete`, `discard`, `install`
> and `refresh`). Run `pnpm run codegen` from the repo root to regenerate; CI
> (`.github/workflows/codegen.yml`) fails if this produces a diff.

### What codegen owns (CLI) — after Phases 1–4

| File | Template | Notes |
|---|---|---|
| `src/common/LocalFileHandler.ts` | `cli/resource.handler.hbs` (Pattern A branch) | Shared multi-action handler for CICSLocalFile (Pattern A) |
| `src/-strings-/en.ts` | `cli/en.ts.hbs` | Full i18n strings file (static template, spec-driven in Phase 6) |
| `src/enable/Enable.definition.ts` | `cli/group.definition.hbs` | Dynamic children list — loops over spec imports |
| `src/enable/localFile/LocalFile.definition.ts` | `cli/resource.definition.hbs` | All names/aliases derived from spec |
| `src/enable/urimap/Urimap.definition.ts` | `cli/resource.definition.hbs` | ✨ **New** — generic definition template |
| `src/enable/urimap/Urimap.handler.ts` | `cli/resource.handler.hbs` | ✨ **New** — generic Pattern B handler |
| `src/disable/Disable.definition.ts` | `cli/group.definition.hbs` | Dynamic children list |
| `src/disable/localFile/LocalFile.definition.ts` | `cli/resource.definition.hbs` | All names/aliases derived from spec |
| `src/disable/urimap/Urimap.definition.ts` | `cli/resource.definition.hbs` | ✨ **New** |
| `src/disable/urimap/Urimap.handler.ts` | `cli/resource.handler.hbs` | ✨ **New** |
| `src/open/Open.definition.ts` | `cli/group.definition.hbs` | ✨ **New** — `open` group now codegen-owned |
| `src/open/localFile/LocalFile.definition.ts` | `cli/resource.definition.hbs` | ✨ **New** — replaces `OpenLocalFile.ts` |
| `src/close/Close.definition.ts` | `cli/group.definition.hbs` | ✨ **New** — `close` group now codegen-owned |
| `src/close/localFile/LocalFile.definition.ts` | `cli/resource.definition.hbs` | ✨ **New** — replaces `CloseLocalFile.ts` |
| `src/{enable,disable}/program/Program.{definition,handler}.ts` | `cli/resource.definition.hbs`, `cli/resource.handler.hbs` | ✨ **New** — `CICSProgram` (Pattern B) |
| `src/{define,delete,discard,install,refresh}/program/Program.{definition,handler}.ts` | `cli/resource.definition.hbs`, `cli/resource.handler.hbs` | ✨ **New** — Program-only `cliOnly` actions (Phase 5, partial) |
| **Tests** | | |
| `__tests__/__unit__/<group>/program/Program.definition.unit.test.ts` | `tests/cli.resource.definition.unit.test.hbs` | ✨ **New** — every generated definition has a generated test |
| `__tests__/__unit__/{enable,disable}/program/Program.handler.unit.test.ts` | `tests/cli.resource.handler.unit.test.hbs` | ✨ **New** — Pattern B handler test |
| `__tests__/__unit__/enable/localFile/LocalFile.handler.unit.test.ts` | `tests/cli.shared.handler.unit.test.hbs` | Pattern A handler test |
| `__tests__/__unit__/disable/localFile/LocalFile.handler.unit.test.ts` | `tests/cli.shared.handler.unit.test.hbs` | Pattern A handler test |
| `__tests__/__unit__/open/localFile/LocalFile.handler.unit.test.ts` | `tests/cli.shared.handler.unit.test.hbs` | ✨ **New** |
| `__tests__/__unit__/close/localFile/LocalFile.handler.unit.test.ts` | `tests/cli.shared.handler.unit.test.hbs` | ✨ **New** |
| `__tests__/__unit__/enable/Enable.definition.unit.test.ts` | `tests/cli.group.definition.unit.test.hbs` | Checks children count |
| `__tests__/__unit__/disable/Disable.definition.unit.test.ts` | `tests/cli.group.definition.unit.test.hbs` | Checks children count |
| `__tests__/__unit__/open/Open.definition.unit.test.ts` | `tests/cli.group.definition.unit.test.hbs` | ✨ **New** |
| `__tests__/__unit__/close/Close.definition.unit.test.ts` | `tests/cli.group.definition.unit.test.hbs` | ✨ **New** |

### What is manually maintained (not yet owned by codegen)

| File pattern | Action group | Notes |
|---|---|---|
| `src/define/*` (except `program/`) | define | Bundle, Transaction, 3× URIMap variants, WebService; plus `Define.definition.ts` (hand-written group, so `skipIfHandWritten` leaves it alone) |
| `src/delete/*` (except `program/`) | delete | Transaction, URIMap, WebService; plus `Delete.definition.ts` |
| `src/discard/*` (except `program/`) | discard | Transaction, URIMap; plus `Discard.definition.ts` |
| `src/install/*` (except `program/`) | install | Transaction, URIMap; plus `Install.definition.ts` |
| `src/refresh/Refresh.definition.ts` | refresh | Group definition only; `program/` is generated |
| `src/get/*` | get | Generic resource handler |
| `src/add-to-list/*` | add-to-list | CSDGroup |
| `src/remove-from-list/*` | remove-from-list | CSDGroup |
| `__tests__/__unit__/{enable,disable}/urimap/Urimap.handler.unit.test.ts` | enable / disable | Hand-written handler test; spy name aligned to generated handler |
| `__tests__/__unit__/{define,delete,discard,install,refresh}/program/Program.handler.unit.test.ts` | various | Hand-written handler tests alongside generated Program handlers |

### Handler patterns observed in the codebase

```mermaid
graph LR
    subgraph A["Pattern A — Shared multi-action handler"]
        A1["LocalFileHandler.ts"]
        A2["Determines action\nfrom parent command name"]
        A1 --> A2
    end

    subgraph B["Pattern B — Per-resource per-action handler"]
        B1["Urimap.handler.ts (enable)"]
        B2["Urimap.handler.ts (disable)"]
        B3["Program.handler.ts (define)"]
        B4["... (40+ more)"]
    end

    subgraph C["Pattern C — Special-purpose handlers"]
        C1["Resource.handler.ts (get)\nfull output formatting"]
        C2["Webservice.handler.ts (define)\npath normalisation for Git Bash"]
        C3["CSDGroup.handler.ts (add-to-list)\ntwo positionals"]
    end
```

---

## 2. Target Architecture

The end-state is a codegen system that generates **every** CLI file from templates and
the spec. The only hand-maintained files are the four static files listed below.

```mermaid
graph TD
    Spec["resourceSpecification.json"]
    Gen["generate.ts → generateCLI()"]

    subgraph templates["templates/cli/"]
        T3["resource.definition.hbs"]
        T4["resource.handler.hbs (Pattern A + B)"]
        T5["group.definition.hbs"]
        T6["en.ts.hbs (spec-driven loop)"]
        T7["strings.en.snippet.hbs"]
    end

    subgraph outputs["packages/cli/src/"]
        O1["common/<Res>Handler.ts"]
        O2["-strings-/en.ts"]
        O3["<group>/<Group>.definition.ts"]
        O4["<group>/<Res>/<Res>.definition.ts"]
        O5["<group>/<Res>/<Res>.handler.ts"]
    end

    subgraph static["Static (never generated)"]
        S1["CicsBaseHandler.ts"]
        S2["CicsSession.ts"]
        S3["main.ts"]
        S4["index.ts"]
    end

    Spec --> Gen
    Gen --> T4 --> O1
    Gen --> T6 --> O2
    Gen --> T5 --> O3
    Gen --> T3 --> O4
    Gen --> T4 --> O5
```

---

## 3. Gap Analysis

```mermaid
%%{init: {"theme": "base"}}%%
xychart-beta
    title "Files owned by codegen vs manually maintained"
    x-axis ["Today (before PR)", "After Phases 1-4 (this PR)", "After Phase 5", "After Phase 7 (full)"]
    y-axis "File count" 0 --> 120
    bar [14, 23, 90, 120]
    line [14, 23, 90, 120]
```

| Metric | Before this PR | After this PR | After Phase 5 | Full (Phase 7) |
|---|---|---|---|---|
| CLI source files owned by codegen | 8 | 14 | ~90 | ~100 |
| CLI test files owned by codegen | 4 | 8 | ~30 | ~50 |
| Action groups fully owned | 2 | 4 | 8 | 8 |
| Resources fully owned | 1 | 2 | ~10 | ~10 |

---

## 4. Implementation Phases

### Phase 1 — Generic resource definition template ✅ COMPLETE

**Goal**: Replace `localfile.definition.hbs` with a single `resource.definition.hbs`
that renders once per `(resource, action-group)` pair and reads all names, aliases,
positionals, options, and example strings from the spec.

#### What changed

```mermaid
flowchart LR
    OLD["localfile.definition.hbs\n• name: CICSLocalFile (hardcoded)\n• aliases: ['lf'] (hardcoded)\n• positionals: fileName (hardcoded)\n• strings key: LOCALFILE (hardcoded)"]
    NEW["resource.definition.hbs\n• name: {{cliName}}\n• aliases: {{cliAliases}}\n• positionals: derived from spec.cliPositionalName\n• strings key: {{stringsResourceKey}}"]
    OLD -- replaced by --> NEW
```

**Delivered**:
- `codegen/templates/cli/resource.definition.hbs` — new generic definition template
- `codegen/templates/cli/localfile.definition.hbs` — interim step; since removed, `resource.definition.hbs` now covers CICSLocalFile too
- `codegen/generate.ts` — new `generateCLI()` method with `CLIResourceEntry` context builder
- `codegen/resourceSpecification.json` — `cliName`, `cliDir`, `cliClass`, `cliAliases`, `cliPositionalName` fields added to `CICSLocalFile` and `CICSURIMap`

---

### Phase 2 — Generic per-resource handler template ✅ COMPLETE

**Goal**: Create `resource.handler.hbs` that generates a Pattern B handler —
one class, one SDK call, one action — for every `(resource, action-group)` pair.
This replaces the hand-written `Urimap.handler.ts`.

#### Two handler strategies

```mermaid
graph TD
    Q{"Does the resource use\nthe shared multi-action\nhandler? (CICSLocalFile)"}
    Q -->|Yes| PA["Pattern A:\nShared handler\ncli/resource.handler.hbs\n(useSharedHandler branch)"]
    Q -->|No| PB["Pattern B:\nPer-resource handler\ncli/resource.handler.hbs\n(DELIVERED ✅)"]
```

**Delivered**:
- `codegen/templates/cli/resource.handler.hbs` — new generic Pattern B handler template
- `codegen/resourceSpecification.json` — `useSharedHandler: true` on `CICSLocalFile`; `noCicsPlex: true` + explicit `sdkFunction` overrides on URIMap actions
- `codegen/generate.ts` — `generateCLI()` branches on `entry.useSharedHandler` to choose Pattern A vs B

---

### Phase 3 — Dynamic group definition children list ✅ COMPLETE

**Goal**: Remove the hardcoded `[LocalFileDefinition, UrimapDefinition]` from
`group.definition.hbs` and replace it with a loop over all resources that have
a definition for that action group.

#### What changed

**Before**:
```typescript
// group.definition.hbs — hardcoded:
children: [LocalFileDefinition, UrimapDefinition],
```

**After**:
```handlebars
{{!-- group.definition.hbs — dynamic loop --}}
{{#each imports}}
import { {{exportName}} } from "./{{dir}}/{{file}}";
{{/each}}
...
children: [{{#each imports}}{{exportName}}{{#unless @last}}, {{/unless}}{{/each}}],
```

**Delivered**:
- `codegen/templates/cli/group.definition.hbs` — updated to loop over `imports[]`
- `codegen/generate.ts` — builds `imports` array from `groupMap` entries
- `codegen/resourceSpecification.json` — `groupMeta` section added with `enable`, `disable`, `open`, `close` entries

---

### Phase 4 — Bring open / close under codegen ✅ COMPLETE

**Goal**: Generate `open` and `close` group definitions and `LocalFile.definition.ts`
from the same templates used by `enable` and `disable`. Delete the manually-maintained
`OpenLocalFile.ts` and `CloseLocalFile.ts`.

#### What was done

```mermaid
flowchart LR
    OLD1["src/open/OpenLocalFile.ts\n(hand-written — deleted)"]
    OLD2["src/close/CloseLocalFile.ts\n(hand-written — deleted)"]
    OLD3["src/open/Open.definition.ts\n(hand-written — replaced)"]
    OLD4["src/close/Close.definition.ts\n(hand-written — replaced)"]

    NEW1["src/open/localFile/LocalFile.definition.ts\n(generated by resource.definition.hbs)"]
    NEW2["src/close/localFile/LocalFile.definition.ts\n(generated by resource.definition.hbs)"]
    NEW3["src/open/Open.definition.ts\n(generated by group.definition.hbs)"]
    NEW4["src/close/Close.definition.ts\n(generated by group.definition.hbs)"]

    OLD1 -- replaced by --> NEW1
    OLD2 -- replaced by --> NEW2
    OLD3 -- updated to --> NEW3
    OLD4 -- updated to --> NEW4
```

**Delivered**:
- `src/open/Open.definition.ts` and `src/close/Close.definition.ts` — now generated
- `src/open/localFile/LocalFile.definition.ts` and `src/close/localFile/LocalFile.definition.ts` — new generated files
- `src/open/OpenLocalFile.ts` and `src/close/CloseLocalFile.ts` — **deleted** (codegen-owned replacements exist)
- `__tests__/__unit__/open/Open.definition.unit.test.ts` and `__tests__/__unit__/close/Close.definition.unit.test.ts` — now generated
- `__tests__/__unit__/open/localFile/LocalFile.handler.unit.test.ts` and `__tests__/__unit__/close/localFile/LocalFile.handler.unit.test.ts` — now generated

---

### Phase 5 — Bring all remaining action groups under codegen 🚧 IN PROGRESS

**Goal**: Model `discard`, `install`, `define`, `delete`, `refresh`, `get`,
`add-to-list`, and `remove-from-list` in `resourceSpecification.json` and delete
all hand-written files in those directories.

#### Progress so far

`CICSProgram` now declares `DEFINE`, `DELETE`, `DISCARD`, `INSTALL` and `REFRESH` as inline
actions flagged `cliOnly: true` (excluded from SDK generation), and `groupMeta` has entries
for `define`, `delete`, `discard`, `install` and `refresh`. `CICSProgram/refresh` uses
`sdkFunction: "programNewcopy"`. The corresponding `src/<group>/program/` definition,
handler and definition-test files are generated. The group definition files for these
groups remain hand-written (they also list Transaction/URIMap/etc.), so the generator
skips them via `skipIfHandWritten`.

Still to do: `CICSTransaction`, `CICSBundle`, `CICSWebService`, `CICSCSDGroup`, `CICSResource`
(meta), URIMap `define`/`delete`/`discard`/`install`, URIMap define variants, and removal of the
hand-written group definitions once every child is generated.

#### Spec modelling work

Each action group and its per-resource variants must be described in the spec.
The table below shows the minimum additions required:

| Action group | New `actions` section entry | Resources to add actions to |
|---|---|---|
| `discard` | `DISCARD` shared action | `CICSProgram`, `CICSURIMap`, add `CICSTransaction` |
| `install` | `INSTALL` shared action | `CICSProgram`, `CICSURIMap`, add `CICSTransaction` |
| `refresh` | `REFRESH` shared action | `CICSProgram` |
| `delete` | `DELETE` shared action | `CICSProgram`, `CICSURIMap`, add `CICSTransaction`, `CICSWebService` |
| `define` | `DEFINE` action (may need sub-types for URIMap variants) | `CICSProgram`, `CICSURIMap`, add `CICSTransaction`, `CICSWebService`, `CICSBundle` |
| `get` | `GET` action — special generic handler | New `CICSResource` meta-resource |
| `add-to-list` | `ADD_TO_LIST` action | New `CICSCSDGroup` resource |
| `remove-from-list` | `REMOVE_FROM_LIST` action | New `CICSCSDGroup` resource |

New resources that need to be added to the spec:

```mermaid
graph LR
    subgraph existing["Existing in spec"]
        R1[CICSLocalFile]
        R2[CICSProgram]
        R3[CICSURIMap]
        R4[CICSLibrary]
    end

    subgraph new["New resources needed for Phase 5"]
        R5[CICSTransaction]
        R6[CICSBundle]
        R7[CICSWebService]
        R8[CICSCSDGroup]
        R9["CICSResource (meta — get only)"]
    end
```

#### URIMap `define` sub-types

The `define` action for URIMap has three variants (`urimap-server`, `urimap-client`,
`urimap-pipeline`). Each variant is a separate CLI sub-command with its own options
and handler. Modelling these requires a `variants` array on the action reference:

```json
{
  "identifier": { "name": "DEFINE", "group": "define", ... },
  "variants": ["server", "client", "pipeline"],
  "variantOptions": {
    "server": ["PATH", "HOST", "SCHEME", "PROGRAMNAME", "TCPIPSERVICE", "DESCRIPTION", "ENABLEATTR"],
    "client": ["PATH", "HOST", "SCHEME", "AUTHENTICATE", "CERTIFICATE", "DESCRIPTION", "ENABLEATTR"],
    "pipeline": ["PATH", "HOST", "SCHEME", "PIPELINENAME", "TRANSACTIONNAME", "WEBSERVICENAME", "DESCRIPTION", "ENABLEATTR"]
  }
}
```

---

### Phase 6 — i18n strings fully driven by spec

**Goal**: Remove the static monolithic `en.ts.hbs` template and replace it with a
spec-driven generator that emits exactly the i18n keys each resource and action
requires — nothing more, nothing less.

#### Current problem

`en.ts.hbs` is a ~610-line static TypeScript file embedded in a template. Every
time a new resource or action group is added, the template body must be manually
edited. There is no loop over spec resources.

#### Target

```mermaid
flowchart TD
    Spec["resourceSpecification.json\n(resources + actions + options)"]
    StrTemplate["cli/en.ts.hbs\n(outer shell with a loop)"]
    SnippetTemplate["cli/strings.en.snippet.hbs\n(per-group × per-resource block)"]
    Output["src/-strings-/en.ts\n(fully generated)"]

    Spec --> StrTemplate
    SnippetTemplate --> StrTemplate
    StrTemplate --> Output
```

The outer `en.ts.hbs` loops over all action groups and all resources within each
group, including the snippet partial for each:

```handlebars
export default {
  {{#each actionGroups}}
  {{toUpperCase this.name}}: {
    SUMMARY: "...",
    DESCRIPTION: "...",
    RESOURCES: {
      {{#each this.resources}}
      {{> strings.en.snippet resource=this action=../this}}
      {{/each}}
    },
  },
  {{/each}}
};
```

The snippet partial (`strings.en.snippet.hbs`) owns the
`DESCRIPTION / POSITIONALS / OPTIONS / MESSAGES / EXAMPLES` block for one
`(resource, action-group)` pair and reads all text from new `strings` fields on
the spec.

#### Spec additions required

Each resource action requires a `strings` object:

```json
{
  "identifier": { "name": "DISCARD", "group": "discard", ... },
  "strings": {
    "description": "Discard a program from CICS.",
    "positionals": {
      "PROGRAMNAME": "The name of the program to discard..."
    },
    "options": {
      "REGIONNAME": "The CICS region name from which to discard the program",
      "CICSPLEX": "The name of the CICSPlex from which to discard the program"
    },
    "messages": {
      "SUCCESS": "The program '%s' was discarded successfully.",
      "PROGRESS": "Discarding program from CICS"
    },
    "examples": {
      "EX1": "Discard a program named PGM123 from the region named MYREGION"
    }
  }
}
```

Adding strings to the spec is the largest non-code work item in this phase —
but it eliminates the last category of manual edits to generated files.

---

### Phase 7 — Generic test templates for all patterns ✅ TEMPLATES DELIVERED

**Goal**: Every generated `definition.ts` and `handler.ts` file has a corresponding
generated unit test. Both test templates are now in place; what remains is for the
hand-written handler tests (e.g. `urimap`, `define/program`) to be deleted so that the
generator can own them.

#### Current test coverage by template

| Template | Tests | Pattern |
|---|---|---|
| `tests/cli.resource.definition.unit.test.hbs` | Resource definition shape | Pattern A + B ✅ |
| `tests/cli.shared.handler.unit.test.hbs` | `<Resource>Handler` (Pattern A) | Shared multi-action handler |
| `tests/cli.group.definition.unit.test.hbs` | Group definition children count | Group definition |
| `tests/cli.resource.handler.unit.test.hbs` | Pattern B per-resource handler | Per-action handler ✅ (written with `skipIfHandWritten`, so existing hand-written handler tests are preserved) |

#### Templates

**`tests/cli.resource.handler.unit.test.hbs`** — Pattern B handler test:
- Mocks the SDK function via `jest.spyOn`
- Calls `handler.process(params)` with required positional + `regionName`
- Asserts the SDK function was called with the correct session and parms
- If the action has `additionalOptions`, asserts those are forwarded

**`tests/cli.resource.definition.unit.test.hbs`** — Resource definition test:
- Loads the definition module
- Asserts `name`, `aliases`, `type`, and `positionals[0].name` match the spec
- Snapshot-tests the full definition object

#### Generator changes

After rendering each `<Resource>.handler.ts` (Phase 2), also render
`tests/cli.resource.handler.unit.test.hbs` into
`__tests__/__unit__/<group>/<resourceDir>/<Resource>.handler.unit.test.ts`.

After rendering each `<Resource>.definition.ts` (Phase 1), also render
`tests/cli.resource.definition.unit.test.hbs` into
`__tests__/__unit__/<group>/<resourceDir>/<Resource>.definition.unit.test.ts`.

---

## 5. Template Inventory — Before & After

```mermaid
block-beta
    columns 2

    block:before["Before (PR start)"]:2
        B1["localfile.handler.hbs\n(CICSLocalFile only — deleted)"]
        B2["localfile.definition.hbs\n(CICSLocalFile only, hardcoded names)"]
        B3["group.definition.hbs\n(hardcoded children list)"]
        B4["en.ts.hbs\n(static 595-line file)"]
        BT1["cli.localfile.handler.unit.test.hbs\n(deleted)"]
        BT2["cli.group.definition.unit.test.hbs\n(enable + disable only)"]
    end

    block:after["After (handler templates merged)"]:2
        A2["localfile.definition.hbs\n(removed — superseded by resource.definition.hbs ✅)"]
        A3["resource.definition.hbs ✅\n(generic — all Pattern A + B)"]
        A4["resource.handler.hbs ✅\n(Pattern A + B merged ✅)"]
        A5["group.definition.hbs\n(dynamic children loop ✅)"]
        A6["en.ts.hbs\n(static — spec-driven loop in Phase 6)"]
        AT1["cli.shared.handler.unit.test.hbs ✅\n(generic Pattern A test)"]
        AT2["cli.group.definition.unit.test.hbs\n(all 4 groups ✅)"]
    end
```

---

## 6. Data-flow Diagrams

### Generation sequence (current state — Phases 1–4 complete)

```mermaid
sequenceDiagram
    actor Dev
    participant Spec as resourceSpecification.json
    participant Gen as generate.ts → generateCLI()
    participant Tpl as templates/cli/
    participant CLI as packages/cli/

    Dev->>Spec: edit / add resource or action

    Gen->>Spec: deriveResources()
    Note over Gen: builds DerivedResource[]<br/>with all action groups

    Gen->>Tpl: render resource.handler.hbs (Pattern A branch, once per useSharedHandler resource)
    Tpl-->>CLI: src/common/<Resource>Handler.ts

    Gen->>Tpl: render en.ts.hbs (static)
    Tpl-->>CLI: src/-strings-/en.ts

    loop for each action group in spec.groupMeta
        Gen->>Gen: collect resources that have this group
        Gen->>Gen: build imports[] array

        Gen->>Tpl: render group.definition.hbs
        Tpl-->>CLI: src/<group>/<Group>.definition.ts

        Gen->>Tpl: render cli.group.definition.unit.test.hbs
        Tpl-->>CLI: __tests__/.../<Group>.definition.unit.test.ts

        loop for each resource in this group
            Gen->>Tpl: render resource.definition.hbs
            Tpl-->>CLI: src/<group>/<res>/<Res>.definition.ts
            Gen->>Tpl: render cli.resource.definition.unit.test.hbs
            Tpl-->>CLI: __tests__/.../<Res>.definition.unit.test.ts
            alt useSharedHandler (CICSLocalFile)
                Gen->>Tpl: render cli.shared.handler.unit.test.hbs
                Tpl-->>CLI: __tests__/.../<Resource>.handler.unit.test.ts
            else Pattern B (CICSURIMap, future resources)
                Gen->>Tpl: render resource.handler.hbs
                Tpl-->>CLI: src/<group>/<res>/<Res>.handler.ts
            end
        end
    end
```

### Property derivation for CLI (current state)

```mermaid
flowchart TD
    RI["resource identifier\n(from spec)"]
    AI["action identifier\n(from spec)"]

    RI --> CN["cliCommandName\n= identifier.cliName\n  ?? lower(humanNameSingular)"]
    RI --> RC["resourceClass\n= cliClass ?? toPascalCase(cliCommandName)"]
    RI --> RD["resourceDir\n= cliDir ?? cliCommandName"]
    RI --> PKC["positionalArgName\n= cliPositionalName ?? camelCase(primaryKey)"]
    RI --> ALS["cliAliases array"]
    RI --> USH["useSharedHandler flag"]

    AI --> GRP["actionGroup\n= identifier.group"]
    AI --> SFN["sdkFunction\n= actionDef.sdkFunction (explicit)\n  ?? camelCase(actionName + sdkFileName)"]
    AI --> NCP["noCicsPlex flag"]
    USH -->|true| SHA["handler path\n= ../../common/LocalFileHandler"]
    USH -->|false| PBH["handler path\n= ./<ResourceClass>.handler"]

    SFN --> IMP["SDK import statement"]
    GRP --> GPATH["output dir:\nsrc/<group>/<resourceDir>/"]
    RC --> FNAMES["<ResourceClass>.definition.ts\n<ResourceClass>.handler.ts (Pattern B)"]
```

---

## 7. Spec Schema Extensions Required

The following fields are needed across phases. **Status ✅ Done** means the field is
present in `resourceSpecification.json` and consumed by `generate.ts`. Note that
`resourceSpecification.schema.json` has **not yet** been updated to describe the CLI
fields (`cli*`, `useSharedHandler`, `noCicsPlex`, `sdkFunction`, `cliOnly`, `extraPositionals`,
`urimapVariant`, `getAction`) or the root `groupMeta` section. The schema does not set
`additionalProperties: false`, so these are accepted but not validated or autocompleted.
Bringing the schema in line is a follow-up.

| Field | Location | Type | Required | Purpose | Status |
|---|---|---|---|---|---|
| `identifier.cliName` | resource identifier | `string` | No | CLI command name when it differs from `lower(humanNameSingular)` | ✅ Done |
| `identifier.cliDir` | resource identifier | `string` | No | Subdirectory name inside the group dir | ✅ Done |
| `identifier.cliClass` | resource identifier | `string` | No | PascalCase class name override | ✅ Done |
| `identifier.cliAliases` | resource identifier | `string[]` | No | CLI command aliases | ✅ Done |
| `identifier.cliPositionalName` | resource identifier | `string` | No | camelCase name for the primary positional argument | ✅ Done |
| `identifier.useSharedHandler` | resource identifier | `boolean` | No | Signals Pattern A (shared handler) | ✅ Done |
| `action.noCicsPlex` | action reference | `boolean` | No | Omit `cics-plex` option from this action's definition | ✅ Done |
| `action.sdkFunction` | action reference | `string` | No | Explicit SDK function name override | ✅ Done |
| `action.cliOnly` | action reference | `boolean` | No | Generate for the CLI only; skip SDK function and SDK test generation | ✅ Done |
| `action.extraPositionals` | action reference | `string[]` | No | Shared option names rendered as extra CLI positionals (e.g. `CSDGROUP`) | ✅ Done |
| `action.urimapVariant` | action reference | `string` | No | Appends a variant suffix to the CLI name, class and directory | ✅ Done |
| `action.getAction` | action reference | `boolean` | No | Marks the action as a `get`-style action in the CLI entry | ✅ Done |
| `groupMeta.<group>` | root | `object` | No | Aliases, summary, description, stringsKey for a group (`enable`, `disable`, `open`, `close`, `define`, `delete`, `discard`, `install`, `refresh`) | ✅ Done |
| `action.strings` | action reference | `object` | No | i18n strings for `(resource, action)` pair (Phase 6) | ⏳ Phase 6 |
| `action.variants` | action reference | `string[]` | No | Sub-command variant names (URIMap define pattern) (Phase 5) | ⏳ Phase 5 |
| `action.variantOptions` | action reference | `Record<string, string[]>` | No | Options per variant (Phase 5) | ⏳ Phase 5 |

---

## 8. File-ownership Matrix

The table below shows each file or file pattern under `packages/cli/` and its
ownership status across phases.

```mermaid
%%{init: {"theme": "base"}}%%
block-beta
  columns 5
  H1["File / pattern"] H2["Before this PR"] H3["After Ph 1–4 (this PR) ✅"] H4["After Ph 5"] H5["After Ph 6–7"]

  F1["src/common/LocalFileHandler.ts"]
  S1a["codegen"] S1b["codegen"] S1c["codegen"] S1d["codegen"]

  F2["src/enable|disable/localFile/LocalFile.definition.ts"]
  S2a["codegen"] S2b["codegen"] S2c["codegen"] S2d["codegen"]

  F3["src/enable|disable/urimap/Urimap.definition.ts"]
  S3a["manual"] S3b["codegen ✅"] S3c["codegen"] S3d["codegen"]

  F4["src/enable|disable/urimap/Urimap.handler.ts"]
  S4a["manual"] S4b["codegen ✅"] S4c["codegen"] S4d["codegen"]

  F5["src/enable|disable/<Group>.definition.ts"]
  S5a["codegen"] S5b["codegen (dynamic) ✅"] S5c["codegen"] S5d["codegen"]

  F6["src/open|close/localFile/LocalFile.definition.ts"]
  S6a["manual (OpenLocalFile.ts)"] S6b["codegen ✅"] S6c["codegen"] S6d["codegen"]

  F7["src/open|close/Open|Close.definition.ts"]
  S7a["manual"] S7b["codegen ✅"] S7c["codegen"] S7d["codegen"]

  F8["src/discard|install|…/<Res>.definition.ts"]
  S8a["manual"] S8b["manual"] S8c["codegen ✨"] S8d["codegen"]

  F9["src/discard|install|…/<Res>.handler.ts"]
  S9a["manual"] S9b["manual"] S9c["codegen ✨"] S9d["codegen"]

  F10["src/-strings-/en.ts"]
  S10a["codegen (static)"] S10b["codegen (static)"] S10c["codegen (static)"] S10d["codegen (spec-driven) ✨"]
```

---

## 9. Migration Strategy

Each phase follows the same safe migration sequence to avoid breaking the CI check
(re-running `pnpm run codegen` must produce no diff) or the test suite:

```mermaid
flowchart TD
    A["1. Write / update template\n   (no generator change yet)"]
    B["2. Update generator to render\n   the new template"]
    C["3. Run pnpm run codegen\n   from the repo root"]
    D["4. Diff generated output vs\n   existing hand-written files\n   (should be identical or near-identical)"]
    E{"Diff clean?"}
    F["5. Delete hand-written files\n   (they are now generated)"]
    G["Fix template until diff is clean\nor update the spec to match"]
    H["6. Run full test suite\n   packages/cli: pnpm test"]
    I["7. Re-run pnpm run codegen\n   — must produce zero diff"]
    J["8. Commit spec + templates +\n   generated files together"]

    A --> B --> C --> D --> E
    E -->|Yes| F --> H --> I --> J
    E -->|No| G --> C
```

### Phase ordering rationale

Phases are ordered to minimise the risk window where some files are generated and
others are not:

1. **Phase 1** before **Phase 3**: the group definition template cannot loop over
   resource definitions that don't exist yet.
2. **Phase 2** before **Phase 4**: open/close will use the new definition template;
   without the handler template they would reference a non-existent file.
3. **Phase 5** last: it requires the spec to be fully extended with new resources
   and actions. Schema changes and spec additions are the highest-risk edits and
   benefit from all templates being proven correct on existing resources first.
4. **Phase 6** can run in parallel with Phase 5 (strings additions to the spec can
   be done resource-by-resource).
5. **Phase 7** can run in parallel with any other phase — test templates are
   additive and do not affect generation of source files.

---

## 10. Acceptance Criteria

A phase is complete when **all** of the following are true:

- [x] `pnpm run codegen` (from the repo root) runs without error
- [x] Re-running `pnpm run codegen` produces zero diff (generated files match committed files)
- [x] All 12 affected unit tests inside `packages/cli/__tests__/__unit__/` pass with no new failures
- [ ] `pnpm test` inside `packages/cli/` passes with no new failures (full suite — run before merge)
- [ ] No file under `packages/cli/src/` or `packages/cli/__tests__/` (excluding the four static files listed in §2) is manually maintained
- [ ] Adding a new resource to the spec and running `pnpm run codegen` produces a fully functional CLI command with definition, handler, i18n strings, and unit tests — with zero manual edits required

### Phases 1–4 acceptance results

| Check | Result |
|---|---|
| `pnpm run codegen` runs without error | ✅ |
| Re-running `pnpm run codegen` zero diff | ✅ |
| `packages/cli` unit tests for enable/disable/open/close | ✅ 12 suites, 20 tests passing |
| `enableUrimap` / `disableUrimap` SDK function names correct | ✅ |
| `CicsCmciConstants.CICS_LOCAL_FILE_BUSY_VALUES` correct | ✅ |
| `open/OpenLocalFile.ts` and `close/CloseLocalFile.ts` deleted | ✅ |
| No out-of-scope files changed (SDK, define, delete, discard, …) | ✅ |
