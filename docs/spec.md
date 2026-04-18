# typeflow — Typed Workflow DSL for GitHub Actions

## Overview

`typeflow` is a TypeScript library for authoring GitHub Actions workflows as typed TS values that compile to `.github/workflows/*.yml`. The core premise: a workflow should have a *type*, not just a shape. References between steps, secret handling, reusable workflow contracts, and step needs should all be verified at compile time.

## Goals

1. Cross-step type safety: output-to-input references are checked against accumulated step types.
2. Branded secret types that cannot be interpolated into `run:` scripts without explicit unwrapping.
3. Reusable workflows with real function signatures (not stringly-typed `workflow_call` inputs).
4. Three step authoring modes: shell, external script, and typed TS handler.
5. Compile to clean, reviewable Actions YAML that GitHub executes without a build step.
6. Escape hatches for Actions features the DSL doesn't yet model.

## Non-goals

- Replacing shell/Python inside steps. The DSL types *boundaries* between steps, not internals.
- Runtime execution of workflows outside GitHub Actions (no local runner).
- Covering every Actions feature on day one. `raw:` is the escape hatch.
- Supporting non-GitHub CI systems. Forkable later; not a v1 concern.

## Architecture

Three layers:

- **Definition layer** — chained builder (`workflow().step(...).step(...)`) producing a `Workflow` value.
- **Type layer** — accumulated type parameter on the builder that grows with each `.step()` call; drives `ref()` resolution, `needs` validation, and handler context typing.
- **Execution layer** — a `compile()` function that walks the `Workflow` value and emits YAML + handler bundles.

## Core Types

```ts
// Primitive schema markers (branded at the type level)
type Str = { __kind: "str" };
type Num = { __kind: "num" };
type Bool = { __kind: "bool" };
type Obj<T> = { __kind: "obj"; shape: T };

declare const str: Str;
declare const num: Num;
declare const bool: Bool;

// A step's declared outputs shape
type OutputsShape = Record<string, Str | Num | Bool>;

// Resolved type from a schema marker
type Resolve<T> =
  T extends Str ? string :
  T extends Num ? number :
  T extends Bool ? boolean :
  T extends Obj<infer S> ? { [K in keyof S]: Resolve<S[K]> } :
  never;

// Accumulated workflow shape
type WorkflowShape = {
  env: Record<string, string>;
  steps: Record<string, OutputsShape>;
};

// Builder carries shape as a type parameter
interface WorkflowBuilder<S extends WorkflowShape> {
  step<Name extends string, Outputs extends OutputsShape>(
    name: Name,
    config: StepConfig<S, Outputs>,
  ): WorkflowBuilder<S & { steps: Record<Name, Outputs> }>;

  build(): Workflow;
}
```

## Ref System

`ref("path.to.value")` produces a `Ref<T>` where `T` is resolved by walking the accumulated shape at the type level.

```ts
// Template literal type that walks a dotted path against a shape
type Lookup<S, Path extends string> =
  Path extends `${infer Head}.${infer Rest}`
    ? Head extends keyof S
      ? Lookup<S[Head], Rest>
      : never
    : Path extends keyof S
      ? S[Path]
      : never;

// ref() signature (simplified; real version lives in a context passed to each step)
declare function ref<S, Path extends string>(
  path: Path,
): Ref<Resolve<Lookup<S, Path>>>;
```

Refs carry their resolved type as a phantom parameter. Consumers (e.g. input fields) use that parameter to constrain what they accept.

At compile time, a `Ref` is serialised to the corresponding Actions expression:

- `ref("build.artifact_path")` → `${{ steps.build.outputs.artifact_path }}`
- `ref("env.AWS_REGION")` → `${{ env.AWS_REGION }}`
- `ref("test.failed").eq(0)` → `${{ steps.test.outputs.failed == 0 }}`

## Step Kinds

Three discriminated variants:

### 1. `uses` — third-party action

```ts
.step("checkout", {
  uses: "actions/checkout@v4",
  inputs: { ref: ref("env.SHA") },   // typed against action's declared inputs
  outputs: { sha: str, ref: str },   // user-declared; action's contract
})
```

Action input/output types come from a typed action registry (`d.ts`-style declarations). Ships with definitions for popular actions; extensible by users.

### 2. `run` — shell (or alternative interpreter)

```ts
.step("build", {
  needs: ["checkout"],
  shell: "bash",   // default; also "python", "pwsh", etc.
  run: tpl`npm ci && npm run build -- --sha=${ref("checkout.sha")}`,
  outputs: { artifact_path: str },
})
```

`tpl` is a tagged template that accepts interleaved `Ref` values and produces a compile-time-validated script. Outputs are declared on the step; the runner trusts the script to write them to `$GITHUB_OUTPUT`. Optional: auto-append a validator step that asserts declared outputs were set.

### 3. `handler` — typed TS function

```ts
.step("analyze", {
  needs: ["test", "build"],
  handler: async (ctx) => {
    // ctx is typed: { test: { passed: number, failed: number }, build: { ... } }
    return { severity: ctx.test.failed > 5 ? "high" : "low" };
  },
  outputs: { severity: str },
})
```

Handler is bundled with esbuild into a standalone Node script. A small runtime shim (~30 lines) reads inputs from env vars, invokes the handler, writes returned outputs to `$GITHUB_OUTPUT`. Errors surface as step failures with stack traces.

## Secret Handling

```ts
type Secret = { readonly __brand: "secret"; readonly name: string };
declare function secret(name: string): Secret;
```

- `Secret` is a nominal type; only assignable to fields explicitly declared as `Secret | Ref<...>`.
- Tagged template `tpl` rejects `Secret` values in interpolation slots (compile error), forcing the user to pass secrets via `env:` blocks where Actions masks them.
- Compiles to `${{ secrets.NAME }}`.

## Workflow Top-Level

```ts
workflow({
  name: "Deploy",
  on: { push: { branches: ["main"] }, workflow_dispatch: {} },
  env: { AWS_REGION: "ap-southeast-2" },
  runsOn: "ubuntu-latest",      // or matrix
  permissions: { contents: "read", id-token: "write" },
})
```

`env` keys become available via `ref("env.KEY")`. `on` triggers are typed against the Actions event catalogue.

## Reusable Workflows

A workflow can be exported as a function with a typed signature:

```ts
export const deployService = (inputs: {
  service: string;
  environment: "staging" | "production";
  bundleSize: Ref<number>;
}) => workflow({ name: `Deploy ${inputs.service}`, ... }) /* … */;
```

Callers import and invoke with type-checked inputs. Compiler emits a callable workflow (`workflow_call`) with schema-generated `inputs:` that matches the TS signature.

## Needs & Execution Order

`needs: ["step-a", "step-b"]` is a literal-type array checked against step names defined earlier in the builder chain. Unknown names produce a compile error. Used for both dependency ordering and scoping which refs are reachable in downstream steps.

## Conditionals

```ts
.step("deploy", {
  needs: ["test"],
  if: ref("test.failed").eq(0),        // Ref<boolean>
  run: tpl`...`,
})
```

`if` accepts `Ref<boolean>` or a typed expression builder. Compiles to Actions `if:` expression syntax.

## Matrix

```ts
.step("test", {
  strategy: { matrix: { node: [18, 20, 22], os: ["ubuntu-latest", "macos-latest"] } },
  run: tpl`npm test`,
  outputs: { /* … */ },
})
```

Matrix context is typed: `matrix.node: number`, `matrix.os: string`, accessible via `ref("matrix.node")`.

## Compilation

`compile(wf: Workflow): { yaml: string; handlers: HandlerBundle[] }`

Pure function. Walks the workflow value and emits:

- YAML doc: `name`, `on`, `env`, `jobs`, `steps`. `js-yaml` for serialisation with `noRefs: true, lineWidth: -1`.
- Handler bundles: one per `handler:` step, bundled with esbuild (platform node, target node20, format cjs, include shim footer).
- Ref resolution: `Ref` values stored structurally during authoring (`{ kind: "ref", path: [...] }`), converted to `${{ … }}` strings at emit time.

## Repo Layout (consumer project)

```
repo/
├── .github/
│   ├── workflows/              ← generated YAML, committed
│   └── handlers/               ← generated JS bundles, committed
├── workflows/                  ← authored TS, source of truth
│   ├── deploy.ts
│   ├── ci.ts
│   └── shared/
├── package.json                ← depends on "typeflow"
└── typeflow.config.ts          ← optional config (paths, esbuild overrides)
```

## Build CLI

`typeflow build` — finds all `workflows/*.ts`, imports each, calls `compile()`, writes YAML + handler bundles.

`typeflow watch` — same as build but with file watcher (chokidar) for sub-second rebuild during authoring.

`typeflow check` — runs build to a temp dir and asserts no drift from committed files. For CI.

## Drift Enforcement

Three layers, document all three; users opt in:

1. Pre-commit hook running `typeflow build && git diff --exit-code .github/`.
2. CI workflow (itself generated) running `typeflow check`.
3. Optional CODEOWNERS on `.github/workflows/*.yml` pointing at a bot so generated files can't be hand-edited.

## Escape Hatches

- **`raw:`** on any step — passes a YAML fragment through unchanged. For Actions features not yet modelled.
- **Untyped action registry fallback** — `uses:` with an unknown action is accepted with `inputs: Record<string, unknown>` and `outputs: Record<string, string>`.
- **`passthrough:`** on the workflow — additional top-level YAML keys merged into the output.

## Implementation Phases

**Phase 1 — MVP (no inference yet)**
- `workflow()`, `.step()`, `.build()`.
- Step kinds: `run` (shell string only, no tagged template), `uses` (untyped inputs/outputs).
- `compile()` emits YAML.
- Concrete types only; no ref system yet.
- Deliverable: author a workflow equivalent to a simple CI pipeline, compile it, check the YAML into a real repo, confirm it runs.

**Phase 2 — Typed outputs and step references**
- `OutputsShape` on each step.
- `ref("step.field")` with template-literal-type resolution.
- `needs` checked against defined step names.
- `tpl` tagged template for `run:` with `Ref` interpolation.
- Compile-time errors on typo'd refs.

**Phase 3 — Accumulated context for handlers**
- `handler:` step kind.
- esbuild bundling.
- Runtime shim for env-var input / $GITHUB_OUTPUT output.
- Typed `ctx` parameter built from the accumulated shape.

**Phase 4 — Secrets, conditionals, matrix**
- Branded `Secret` type.
- `if:` with expression builder.
- Matrix strategy with typed matrix context.

**Phase 5 — Reusable workflows**
- Workflow-as-function export.
- `workflow_call` inputs generated from TS signatures.
- Caller-side type checking of reusable workflow invocations.

**Phase 6 — Action registry**
- `.d.ts`-style declarations for common actions.
- Typed inputs/outputs on `uses:`.
- Community-maintainable as a separate package (`@typeflow/actions`).

## Dependencies

- `typescript` (peer) — 5.3+ for improved template-literal-type performance.
- `js-yaml` — YAML serialisation.
- `esbuild` — handler bundling.
- `chokidar` — watch mode.
- `commander` or `cac` — CLI.

No runtime dependencies for end users beyond `typeflow` itself; everything is dev-time.

## Open Questions for Implementer

1. **Builder vs plain object for workflow definition.** Builder chain is typed more easily but is awkward for deeply dynamic workflows. Plain object with `satisfies` requires more inference machinery but composes better. Prototype both for phase 1.
2. **How far to push `tpl` strictness.** Rejecting `Secret` in interpolation is clearly right. Rejecting `undefined`? Forcing explicit string conversion for numbers? Decide based on what produces readable error messages.
3. **Handler cold-start cost.** Each handler is a ~1MB bundle (node_modules included). For a 20-step workflow that's a lot. Evaluate: shared bundle with per-step entry points vs per-step bundles vs lazy imports.
4. **Reusable workflow input types — generate JSON schema or rely on TS?** TS gives better authoring; JSON schema is what `workflow_call` actually validates. Probably generate both and keep them in sync.
5. **Error message ergonomics.** Deep conditional types produce notoriously bad errors. Plan for custom error types via branded "error" types (`type InvalidRef<Msg> = { __error: Msg }`) that surface readable messages at the callsite.

## References for the Implementer

- **tRPC** — similar accumulated-builder pattern with procedure chaining.
- **Kysely** — template-literal-type parsing of SQL-like strings.
- **Zod** — schema-to-type inference patterns.
- **type-fest** — general type utility grab bag, especially `Get<>` and path-walking types.
- **actions/toolkit** source — for understanding the runtime environment handlers execute in.
- **nektos/act** source — for Actions expression language semantics (ref resolution, `if:` evaluation).

## Success Criteria

- A workflow with 10+ steps, including secrets, matrix, and a reusable workflow call, authored in TS, compiles to YAML that GitHub Actions runs without modification.
- Typo'd refs, missing steps in `needs`, and secret misuse produce compile errors with line numbers pointing at the authoring site.
- A rename of a step's output field causes every downstream ref to light up red in VS Code within 500ms.
- Generated YAML is diff-reviewable: minimal, deterministic, no internal IDs or ordering churn between builds.
- Handler bundles are reproducible: same TS source → byte-identical JS output.