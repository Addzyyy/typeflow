# CLAUDE.md

Guidance for Claude Code when working on this repository (`typeflow`).

## Project

`typeflow` is a TypeScript library that compiles typed workflow definitions to GitHub Actions YAML. The authoring surface is TS; the runtime artefact is YAML. See `SPEC.md` for the full design.

The core value is **correctness at the boundary between steps**. Types must catch cross-step mistakes (bad refs, missing `needs`, secret misuse) at `tsc` time, not at job runtime.

## Engineering Principles

These are non-negotiable. When a change violates one, either change the approach or flag the trade-off explicitly in the PR description.

### Open for extension, closed for modification

New step kinds, new triggers, new action types, new compile targets must be addable *without* editing the core types or the compile pipeline.

- Step kinds are discriminated unions with a `kind` field. Adding a new kind means adding a new variant and a new case in the compiler — never modifying existing cases.
- The action registry is an external module. Adding support for a new third-party action means publishing or registering a new `.d.ts`; never patching core.
- Compile emitters (YAML, future targets) are pluggable. The core walks a `Workflow` AST; emitters are consumers.

When tempted to add `if (stepKind === "my-new-thing")` inside an existing switch, stop. Add a new variant and a new handler.

### Types are the spec; runtime is plumbing

If a class of bug can be prevented at the type level, it must be. Runtime validation is a fallback for things the type system can't express (e.g. action registry lookups at bundle time), never a replacement for type safety we chose not to write.

Corollary: do not add runtime checks that duplicate type-level guarantees. They rot, diverge, and teach readers that the types can't be trusted.

### Parse, don't validate

Inputs to every public function are parsed into a narrower type once, at the boundary. Internal functions operate on the parsed types and assume validity. No defensive re-checking.

Example: `compile(wf: Workflow)` assumes `wf` is a valid `Workflow`. The builder is what guarantees validity. If someone constructs a `Workflow` by hand and gets it wrong, that's their problem and TS will catch most of it.

### Pure core, effectful shell

- `compile()`, ref resolution, type derivation, YAML emission: pure functions.
- File I/O, esbuild invocation, CLI argument parsing, watch mode: isolated in `src/cli/` and `src/bundle/`.
- Tests for the pure core must not touch the filesystem.

### Small, composable modules

No file over ~400 lines. If a module grows beyond that it's signalling two concerns glued together — split it.

Public API lives in `src/index.ts`. Everything else is internal until explicitly re-exported.

### Naming is part of the interface

- `ref()`, `secret()`, `tpl`, `workflow()`, `step` — these names are the DSL. Changing them is a breaking change even if types are compatible.
- Internal names should describe what, not how: `resolveRef` not `walkShapeAndEmitExpression`.
- Prefix internal-only helpers with `_` only when they leak through re-exports and we need to signal "don't touch."

### Error messages are a product surface

A typo'd ref should produce an error a user can act on. Generic conditional-type errors are unacceptable.

- Use branded error types (`type RefNotFound<Path, Shape> = { __error: "ref not found"; path: Path; shape: keyof Shape }`) at ref resolution points.
- Runtime errors from the compiler must name the workflow, the step, and the offending field. `Error: compile failed` is never acceptable; `Error: workflow "deploy" step "notify" references unknown step "buld" in needs` is the target.
- Every error the user can hit should be reproducible in a test case.

### No magic

- No decorators.
- No module-level side effects (registration-by-import is banned).
- No implicit conversions between types (`Ref<string>` is not a `string`; unwrap explicitly).
- Configuration is passed as arguments, not read from globals or env vars inside pure functions.

### Backwards compatibility

Pre-1.0: breaking changes allowed, must be documented in `CHANGELOG.md` with a migration note.
Post-1.0: breaking changes require a major version bump and a codemod where feasible.

The DSL surface (`workflow`, `step`, `ref`, `tpl`, `secret`) is the compatibility boundary. Internals can refactor freely.

## Code Style

- TypeScript strict mode, `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes: true`.
- Prefer `type` over `interface` except where declaration merging is needed.
- Prefer `readonly` on all fields and arrays in public types.
- Prefer discriminated unions over optional fields with implicit meaning.
- Prefer `satisfies` over type annotations when the value should keep its narrow literal type.
- No `any`. `unknown` where a type truly can't be known; narrow at the boundary.
- No non-null assertions (`!`). If you "know" something is defined, prove it with a check or a type guard.
- No `as` casts except at parse boundaries with a comment explaining why the cast is sound.
- Use `const` assertions for literal tables.
- Async functions only when there's actual async work. Do not return `Promise<T>` from sync functions "for flexibility."

## Testing

- `vitest` for unit tests. Test file colocated with source: `foo.ts` → `foo.test.ts`.
- Type-level tests via `expect-type` or `tsd`. Every public type utility (e.g. `Lookup`, `Resolve`) has dedicated type tests.
- Integration tests: author a TS workflow, compile it, snapshot the YAML. Diff the snapshot; human-review changes.
- End-to-end: a small set of real workflows committed under `examples/`, compiled in CI, run against a scratch GitHub repo. Failures here are release-blockers.

Rule: a bug fix without a regression test gets rejected in review. No exceptions.

## Error Philosophy

Three kinds of errors, handled differently:

1. **User errors at author time** — typo'd ref, bad `needs`, secret misuse. These must be *compile errors* via the type system. Zero tolerance for these surfacing at runtime.
2. **User errors at build time** — workflow file fails to import, config is malformed, action registry lookup fails. Surface with a clear message naming the file and the offending construct. Fail the build.
3. **Internal errors** — compiler invariant violated, unreachable branch hit. Throw with a message starting `internal: ` and a link to open an issue. These are bugs in `typeflow`, not user mistakes.

Never silently recover from category 3. Never treat category 1 as category 2.

## Dependencies

- Peer: `typescript` (5.3+).
- Runtime: `js-yaml`, `esbuild`.
- Dev: `vitest`, `expect-type`, `chokidar`, a CLI framework (`cac` preferred for size).

Adding a new dependency requires a PR comment justifying it. Default answer is no. Bundle size and supply-chain surface both matter.

## Commit & PR Conventions

- Conventional commits (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`).
- One logical change per PR. Refactors don't ship with features.
- PR description includes: what changed, why, what was considered and rejected, what tests were added.
- If a PR touches the public DSL surface, it must update `SPEC.md` and `CHANGELOG.md`.

## When Working in This Repo

Claude should:

- **Read `SPEC.md` before writing code.** The spec is the source of truth; this file is the how.
- **Start from tests when fixing a bug.** Write the failing test first, then fix.
- **Start from types when adding a feature.** Define the public type signature before the implementation. If the types are awkward, the feature is wrong.
- **Propose, don't assume, when unsure about a design trade-off.** Flag it in the PR description with the alternatives considered.
- **Never hide complexity behind `any`, `as`, or `@ts-ignore`.** If the types are genuinely impossible, say so and discuss alternatives before writing code.
- **Keep generated files out of the authoring surface.** `.github/workflows/*.yml` and `.github/handlers/*.js` in consumer repos are build output. Never edit them by hand, never read them as source.
- **Preserve purity in the core.** If a feature needs I/O, put the I/O in `src/cli/` or `src/bundle/` and call the pure core from there.

Claude should not:

- Add runtime validation for things already enforced by types.
- Introduce a new step kind by patching the existing switch. Add a variant.
- Widen public types to "make a test pass." The test is describing a real constraint.
- Silently catch and log errors. Either handle them meaningfully or let them propagate.
- Write defensive code for internal callers. Internal invariants are proven by types.

## Commands

```
pnpm build         # tsc + bundle CLI
pnpm test          # vitest run
pnpm test:types    # type-level tests only
pnpm test:e2e      # end-to-end against examples/
pnpm lint          # eslint + prettier check
pnpm check         # all of the above; run before pushing
```

`pnpm check` must pass before any PR is opened. CI runs the same command.