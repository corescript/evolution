---
id: proposal.0002
title: TypeScript-First Effect Projection (@corescript/std and @corescript/vitest)
authors: [Mark Malstrom]
status: implemented
pull-request: https://github.com/corescript/evolution/pull/6
supersedes: []
---

# CS-0002: TypeScript-First Effect Projection (`@corescript/std` and `@corescript/vitest`)

* **Proposal:** CS-0002 (`proposal.0002`)
* **Author(s):** Mark Malstrom
* **Status:** Implemented (accepted by the owner on 2026-12-04)
* **Repository:** `github:corescript/core-effect-ts` (with shared conformance suite in `github:corescript/core-effect-conformance`)
* **Targets:** Browsers, Node 26+, Cloudflare Workers (Bun via Node compatibility initially)
* **Pinned Upstream Specification:** `effect@4.2.0` and `@effect/vitest@4.2.0` (release tag commit `b16fde22dd9ade441a56c0b05006b171cf3a31a8`, `Effect-TS/effect`)
* **Sibling Projections:**
  * [CS-0001: Swift-First Effect Projection](0001-swift-effect-projection.md) (`github:corescript/core-effect-swift` — `CoreEffect` / `CoreEffectRuntime`)
  * [Rust-First Effect Projection](https://github.com/corescript/core-effect-rs/blob/main/proposals/0001-rust-effect-projection.md) (`github:corescript/core-effect-rs` — `core_effect` / `effect_rt` / `effect_std`, already under active implementation)
* **Implementation:** [corescript/core-effect-ts#1](https://github.com/corescript/core-effect-ts/pull/1). The first npm release of `@corescript/std` and `@corescript/vitest` is still to come: it waits for the owner to authorize Knope's release pull request.

## Summary

This proposal specifies the TypeScript-first projection of Effect 4, developed in a dedicated monorepo (`github:corescript/core-effect-ts`) and published under `@corescript/*`. It covers the core standard-library foundation:

- **`@corescript/std`** — a host-native JavaScript/TypeScript implementation of Effect 4's core surface: `Effect`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `ManagedRuntime`, `Scheduler`, `Clock`, `Random`, concurrency and coordination primitives, `Schedule`, `Stream` / `Sink` / `Channel` / `Pull`, `Schema` (with a decoupled synchronous kernel and programmatic AST-free AOT codec generation), core pure data structures, and `@corescript/std/testing` (`TestClock`, `TestConsole`, `TestSchema`).
- **`@corescript/vitest`** — Vitest integration mirroring `@effect/vitest` (`it.effect`, `it.live`, `it.scoped`, `it.scopedLive`, `it.layer`, `it.prop`).
- **`github:corescript/core-effect-conformance`** — a lightweight, language-neutral cross-runtime conformance suite (verified against pinned `effect@4.2.0`) executed across all three host-native Effect projections—`core-effect-ts` (CS-0002), `core-effect-swift` (CS-0001), and `core-effect-rs` (`github:corescript/core-effect-rs`)—as well as future projections (Kotlin, C#).

The projection serves two roles at once:

1. **Immediate TypeScript adoption for web apps and servers.** Developers and agents can write production TypeScript code against `@corescript/std` today across **browsers, Node, and Cloudflare Workers** (with Bun supported via Node compatibility initially), with drop-in API compatibility against upstream `effect@4.2.0` and measurably smaller web bundles.
2. **Public API contract and JS-host runtime for CoreScript.** Rather than compiling `@corescript/std`'s own JavaScript implementation to Swift or other native targets, CoreScript adopts **host-native Effect runtime implementations per target language**: `core-effect-ts` for JS/TS, `core-effect-swift` ([CS-0001](0001-swift-effect-projection.md)) for Swift, `core-effect-rs` (`github:corescript/core-effect-rs`, already under active implementation) for Rust, and future host runtimes for Kotlin and C#. Native CoreScript backends read `@corescript/std`'s public TypeScript declarations and compiler intrinsic manifest (`corescript-intrinsics.json`) and emit direct calls to the target's host-native runtime. On JavaScript targets, `@corescript/std` *is* the host-native runtime—so its private internals prioritize **bundle size and JS runtime performance** over cross-compiling themselves to Swift.

HTTP (`@corescript/std/http`, `http-api`, `rpc`), SQL (`@corescript/std/sql`, `@corescript/sql-*`), STM (`Tx*`), platform service packages (`@corescript/platform-*`), build-time bundler plugins (`@corescript/vite/*`), and CoreScript UI (`@corescript/ui*`) are explicitly deferred to follow-up proposals built on this foundation.

### Relationship to `VISION.md`

This proposal follows Principles 1–8 of [VISION.md](../VISION.md) and adopts the same strategic refinement introduced in [CS-0001](0001-swift-effect-projection.md):

- **Host-native Effect runtimes behind one TypeScript API contract.** `VISION.md` initially sketched compiling `@corescript/std`'s TypeScript implementation itself to Swift/Kotlin/C#. Together, `core-effect-rs` (`github:corescript/core-effect-rs`), `CS-0001` (`core-effect-swift`), and `CS-0002` (`core-effect-ts`) realize that refinement as host-native Effect runtime implementations per target language bound through one shared TypeScript API surface, compiler intrinsic manifest, and shared conformance suite.
- **Performance and bundle size come first inside `@corescript/std`'s JS internals.** Avoiding restricted CoreScript subset constructs (`Object.create`, `arguments`, `Object.setPrototypeOf`, etc.) remains the preferred default style on principle, but because `@corescript/std`'s private JS implementation is never compiled to Swift or Rust, private internals may use measured JS-specific optimizations whenever dropping them would cause a noticeable bundle-size or runtime regression. Portable user code still obeys CoreScript's subset and portability annotations strictly.

## Motivation

[VISION.md](../VISION.md) commits CoreScript to projecting Effect's API while owning its implementation (Principle 8). Depending directly on the upstream `effect` npm package leaves three problems unsolved, each grounded in direct measurement of `effect@4.2.0` (commit `ddc5b589c6`):

### 1. Upstream's web bundle boundaries drag unused runtime machinery

Post-terser sourcemap attribution of `effect@4.1.7`, measured in the projection study before this proposal moved its pin to 4.2.0 (Rollup 4.68.8 + esbuild 0.28.2 + terser 5.51.4, gzip-9 and Brotli-11, every bundle executed and verified) exposes large, avoidable download weight on the web (Principle 6):

| Upstream fixture (`effect@4.1.7`) | Minified | Gzip-9 | Brotli-11 | Key attribution finding |
| --- | ---: | ---: | ---: | --- |
| `Option` / `Result` utilities | 10,111 B | 3.88 kB | 3.57 kB | ~7.0 kB (69%) is `Equal`/`Hash`/`Formatter`/`Redactable`/`Inspectable` pinned to prototypes |
| `Effect.gen` + `map` + `runSync` | 23,161 B | 8.28 kB | 7.60 kB | `internal/effect` 6.7 kB + `internal/core` 4.3 kB + `Equal`/`Hash`/`Formatter` 6.8 kB |
| Async `sleep` + `promise` + `Effect.all` | 35,665 B | 12.41 kB | 11.37 kB | Full async fiber + concurrency baseline |
| `Stream.range` → `map` → `filter` → `runFold` | 29,862 B | 10.58 kB | 9.66 kB | Pull/Channel/Stream pipeline baseline |
| Service + `Layer.succeed` + `ManagedRuntime` | 34,333 B | 12.00 kB | 11.00 kB | Layer memoization + runtime baseline |
| `Schema.decodeUnknownSync` (interpreted) | 65,615 B | 21.68 kB | 19.72 kB | Retains **19,531 B (29.8%) of fiber runtime** (`FiberImpl`, `runSyncExit`) + **23,329 B (35.6%) of `SchemaAST`** |
| `Schema.is` (type guard) | 62,639 B | 20.82 kB | 18.98 kB | Retains the same 19.5 kB fiber runtime for a synchronous boolean check |
| `Schema` AOT (`SchemaAOTCompiler`) | 73,347 B | 23.88 kB | 21.68 kB | **+2.20 kB larger than interpreted** because AOT installs handlers onto retained `SchemaAST` roots |
| `Schema` JIT (`SchemaJITCompiler`) | 90,108 B | 28.74 kB | 26.00 kB | Uses `new Function` (disallowed on Cloudflare Workers and strict CSP) |

In addition, rotating-input benchmarks on Node 26 show that AOT-compiled `Schema` decoding achieves an **11.5x speedup** on valid nested structs (299.9 ns interpreted → 26.0 ns AOT), while runtime-toggled `withTracerEnabled(false)` actually *slows* `Effect.fn` slightly on Node (1,406 ns → 1,446 ns, 0.956x) compared to untraced internals (`Effect.fnUntraced`, 325 ns, 4.32x faster). A dedicated JS projection can draw module boundaries so synchronous `Schema` consumers pay zero bytes for fibers and AST-free AOT makes bundles *smaller* as well as faster.

### 2. Immediate adoption aligned with host-native Effect projections

Shipping `@corescript/std` and `@corescript/vitest` early lets teams and agents write web apps, servers, and shared domain logic in the exact CoreScript style immediately. Combined with [CS-0001](0001-swift-effect-projection.md) on Swift (`core-effect-swift`) and the existing Rust projection (`github:corescript/core-effect-rs`), the `@corescript/*` programming model becomes usable across TypeScript, Swift, and Rust products right away—de-risking the compiler and proving the API and semantic contract across three host languages before code generation begins.

### 3. Owned compiler contract and Workers/CSP safety without upstream patch debt

Owning `@corescript/std` gives CoreScript full control over:

- **Compiler intrinsic and portability metadata:** Every public API carries stable cross-host intrinsic identifiers, recognized nominal factory declarations (`Context.Service`, `Schema.TaggedError`, `Schema.Class`, `Schema.Struct`), and explicit `@corescript-js-only` portability annotations—without fragile regex rewrites or waiting on upstream internal layouts.
- **Cloudflare Workers and strict CSP compatibility by default:** No `new Function` / `eval`, no module-top-level I/O or global timer initialization, and zero `node:*` imports in the core package.
- **Clean internal code by default, with measured JS-host optimization freedom:** Upstream's `packages/effect/src/` (635 files) contains 1,592 `dual` sites, 1,136 `arguments` sites, 386 `Object.create` sites, 48 `Object.setPrototypeOf` sites, 16 `new Proxy` sites, 86 `Reflect.*` sites, and 2,814 `any` sites. `@corescript/std` avoids these by default for clarity and maintainability, while allowing isolated, benchmark-justified JS optimizations inside `src/internal/**` whenever they beat pure-subset alternatives on bundle size or execution speed.

## Domain Grounding

### Pinned upstream oracle

- **Upstream version:** `effect@4.2.0` and `@effect/vitest@4.2.0`, the release tagged at commit `b16fde22dd9ade441a56c0b05006b171cf3a31a8` (`Effect-TS/effect`). The oracle, the API diff, the conformance suite and the size and speed benchmarks all compare against this one release. An earlier revision pinned commit `ddc5b589c6`, which lies after the `effect@4.1.7` tag but in no release, while the benchmarks compared against the npm 4.1.7 release; pinning a release tag removes that mismatch.
- **Upstream test inventory for this proposal's covered surface:**
  - **Runtime test files:** `packages/effect/test/` has 135 root test files. 107 test covered modules and run as they are. 23 test only modules this proposal defers or does not list (the 11 `Tx*` modules, `HttpClient`, `Migrator`, `AtomRef`, `Stdio`, `TestTerminal`, which tests a double of the deferred `Terminal`, `Glob`, `HashRing`, `IgnoreFile`, `Symbol`, `TextDiff`, `Trie` and `Version`) and do not run. 5 test covered modules but import a deferred family at the top of the file (`Cache` and `Request` import `effect/persistence`; `Metric` and `Tracer` import `effect/http` and `effect/observability`; `StackCapture` imports `effect/reactivity`), so trimmed copies without the cases that use it run instead. The covered surface adds 55 schema test files (`packages/effect/test/schema/**/*.test.ts`, including `representation/`), the 7 `arbitrary/` files, `internal/Uuid.test.ts` (its sibling `Utf8` belongs to `effect/encoding`), 1 testing-module file (`packages/effect/test/testing/`), and the 8 `@effect/vitest` test files.
  - **Type-level test files (`tstyche`):** 71 `.tst.ts` files in the covered directories: 48 root (`packages/effect/typetest/*.tst.ts`), 22 schema (`packages/effect/typetest/schema/*.tst.ts`) and 1 `arbitrary/`. Three root files exercise only deferred or unlisted subpaths (`AiError`, `ChannelSchema`, `MigratedSubpaths`) and do not run.
  - **Runnable doc examples:** All `import.meta.vitest` examples belonging to covered modules (135 source files outside the deferred subpaths carry them, of 341 across `effect@4.2.0`).

### Semantic intersection across host-native projections (`core-effect-ts`, `core-effect-swift`, `core-effect-rs`)

All three host-native Effect projections—`core-effect-ts` (`CS-0002`), `core-effect-swift` (`CS-0001`), and `core-effect-rs` (`github:corescript/core-effect-rs`, `core_effect` over `effect_rt` / `effect_std` / `effect_testing`)—along with every future projection (Kotlin, C#) implement the same Effect 4 behavioral contract, mechanically verified by the shared conformance suite (`github:corescript/core-effect-conformance`):

- `Effect<A, E, R>` lazy, reusable descriptions of computations.
- `Cause<E>` as a flat sequence of typed `Reason<E>` entries (`Fail<E>`, `Die`, `Interrupt`) with per-reason annotations—matching Effect 4's flat `reasons: ReadonlyArray<Reason<E>>` model.
- `Exit<A, E>` distinguishing `Success<A>` and `Failure<E>` (carrying `Cause<E>`).
- Structured concurrency with parent-child fiber ownership, cooperative interruption, nested `uninterruptibleMask`, and LIFO `Scope` finalization that awaits asynchronous cleanup.
- Typed `Context` service maps with `Service` keys, `Reference` default values, and `Layer` sharing via `MemoMap`.
- Deterministic virtual time via `TestClock` and cooperative scheduler fairness.

## Repository, Packaging, and Runtime Targets

### Monorepo layout (`github:corescript/core-effect-ts`)

The TypeScript projection lives in a dedicated pnpm monorepo at `github:corescript/core-effect-ts`, versioned with Knope change files and published to npm under the `@corescript` scope:

```text
github:corescript/core-effect-ts
├── packages/
│   ├── std/            # @corescript/std (published)
│   └── vitest/         # @corescript/vitest (published)
├── tooling/
│   ├── oracle/         # Upstream effect@4.2.0 runtime, typetest, api-diff, and conformance runner (private)
│   ├── benchmarks/     # Bundle size (gzip + Brotli + attribution) & serial perf suite (private)
│   └── docgen/         # Type-checked JSDoc & LLMS.md agent guide generator (private)
├── examples/
│   ├── web-vite/       # Browser SPA smoke app (Vite)
│   ├── server-node/    # Node 26 server smoke app (node:http + @corescript/std)
│   └── worker-cf/      # Cloudflare Workers smoke app (fetch handler + ManagedRuntime)
├── .oxlintrc.jsonc     # Host-neutrality, layer-boundary, and code-hygiene ruleset
├── tsconfig.base.json  # Strict TypeScript config (exactOptionalPropertyTypes, etc.)
└── pnpm-workspace.yaml
```

### Package distribution contract

1. **Zero runtime dependencies:** `@corescript/std` has `dependencies: {}` and zero dependency on upstream `effect`. `@corescript/vitest` declares `peerDependencies` on `@corescript/std` and `vitest` (`>=5.0.0 <6.0.0`).
2. **Mirror Effect 4's package exports:** `@corescript/std` exports `.` (root barrel), `./*` (per-module subpaths such as `@corescript/std/Effect`, `@corescript/std/Schema`, `@corescript/std/Stream`), `./testing`, `./schema`, and `./package.json`. A bundler alias (`"effect": "@corescript/std"`) works for every covered module with one configuration line.
3. **Published artifacts:** Every published tarball of `@corescript/std` includes:
   - Compiled ESM JavaScript (`dist/esm/*.js`), `.d.ts` declarations, and source maps under standard `types` / `import` / `default` export conditions, with `"sideEffects": false` for aggressive tree-shaking in Rollup, Rolldown, esbuild, and Vite.
   - **`corescript-intrinsics.json`** — the machine-readable compiler contract manifest mapping public `@corescript/std` exports to cross-host intrinsic IDs, recognized nominal class factories, `dual` overload pairs, and `@corescript-js-only` portability tags, consumed by native CoreScript backends targeting `core-effect-swift` (`CoreEffectRuntime`), `core-effect-rs` (`effect_rt`), and future host runtimes (Kotlin, C#).
   - Version-pinned **`LLMS.md`** (and per-topic `ai-docs/`) generated from type-checked runnable examples, teaching CoreScript's preferred portable function spellings (`Context.Service<Shape>("id")`, `Schema.Struct(...)`, `Effect.fn(...)`) while documenting upstream compatibility forms.
4. **Preserve Effect 4 `TypeId` string brands:** Runtime type-brand constants (`"~effect/Effect"`, `"~effect/Cause"`, `"~effect/Cause/Reason"`, `"~effect/Exit"`, `"~effect/Stream"`, `"~effect/Context/Service"`, etc.) match `effect@4.2.0` verbatim so upstream type tests, `is*` guards, and aliased third-party code interoperate cleanly. Two Effect runtimes must never run side-by-side in one application.

### Tier-1 JavaScript runtime targets

`@corescript/std` is strictly host-neutral and imports **zero `node:*` modules**. It targets three Tier-1 runtimes (with Bun supported via Node compatibility initially):

| Runtime | Supported version | Scheduling & platform invariants |
| --- | --- | --- |
| **Browsers** | Modern evergreen (Chromium, Safari, Firefox) | Cooperative macrotask yielding via `MessageChannel` (with `setTimeout(0)` fallback) so fibers never starve input/paint and avoid `setTimeout`'s 4 ms nested clamp. Strict tree-shaking and bundle budgets enforced. |
| **Node.js** | Node 26+ (LTS/current) | Uses standard `queueMicrotask` / `setTimeout` / `AbortSignal` / Web Crypto; unrefs or clears every timer on fiber completion and scope close so processes exit cleanly with no leaked handles. |
| **Cloudflare Workers** | `workerd` (latest compatibility date) | **Zero module-top-level I/O or timer creation** (no global `Date.now()`, `Math.random()`, `setTimeout`, or `MessageChannel` at import time; all scheduler dispatchers and clocks initialize lazily on first execution). Full per-request `ManagedRuntime` and `AbortSignal` teardown with zero cross-request state leaks. Zero `eval` / `new Function`. |

## Module Surface and Architecture

### Covered modules in `@corescript/std`

The initial scope is organized into six strict dependency layers. Lower layers must never import from higher layers—enforced mechanically in CI by a module-graph lint rule.

#### Layer 0 — Pure foundations and data structures (0 bytes of fiber runtime)

| Group | Modules | Notes |
| --- | --- | --- |
| Function & types | `Function`, `Pipeable`, `Types`, `HKT`, `Unify`, `UndefinedOr`, `Predicate`, `Equivalence`, `Order`, `Ordering`, `Combiner`, `Reducer`, `Filter`, `Brand`, `Newtype` | Full `dual` / `pipe` / `flow` parity with compiler-resolvable metadata. |
| Equality & inspection | `Equal`, `Hash`, `Inspectable`, `Redactable`, `Redacted`, `Formatter` | Lightweight `Inspectable` boundary so `Option`/`Result` stay small. `Equal.byReference` supported on JS, marked `@corescript-js-only`. |
| Core ADTs & matching | `Option`, `Result`, `Data`, `Match` | Value ADTs + `Data.Class`/`Data.Error`/`Data.TaggedError`. `Data.taggedEnum` supported on JS, marked `@corescript-js-only`. |
| Primitives & time | `Array`, `NonEmptyIterable`, `Iterable`, `Record`, `Struct`, `Tuple`, `String`, `Number`, `Boolean`, `BigInt`, `BigDecimal`, `Bytes`, `ByteSize`, `Duration`, `DateTime` | Pure value operations; zero fiber imports. |
| Collections | `Chunk`, `HashMap`, `HashSet`, `MutableRef`, `MutableList`, `MutableHashMap`, `MutableHashSet` | Immutable HAMT `HashMap`/`HashSet` and `Chunk`. |

#### Layer 1 — Core Effect runtime, context, scopes, and layers

| Module | Scope & core behavior |
| --- | --- |
| `Cause` | Flat `reasons: ReadonlyArray<Reason<E>>` (`Fail<E>`, `Die`, `Interrupt`), per-reason `annotations`, `combine`, `hasFails`/`hasDies`/`hasInterrupts`, `findError`/`findDefect`, `pretty`, `squash`. |
| `Exit` | `Success<A>` and `Failure<E>` implementing `Effectable`, `Equal`, `Hash`, `Pipeable`. |
| `Effectable` | Lightweight protocol allowing `Option`, `Result`, `Exit`, `Context.Service`, and `Context.Reference` to be yielded directly in `Effect.gen`. |
| `Context` | Immutable service map; `Context.Service` (function spelling + class-extends compatibility), `Context.Reference` (with default values), `Key`, fiber-cached keys, `make`/`get`/`getOption`/`add`/`merge`/`omit`/`pick`. |
| `Scheduler` | `Scheduler` / `SchedulerDispatcher` interfaces, `MixedScheduler` (lazy browser/Node/Workers-safe macrotask yielding), `SyncScheduler`, `MaxOpsBeforeYield`, `PreventSchedulerYield`. |
| `Clock` & `Random` | Live `Clock` (`currentTimeMillis`, `currentTimeNanos`, `sleep`) and `Random` services as `Context.Reference` defaults, initialized lazily (Workers-safe). |
| `Fiber` & `Supervisor` | Cooperative trampoline fiber interpreter, `FiberId`, `await`, `join`, `interrupt`, `interruptAs`, `children`, `poll`, lazy observer/child allocation, optional `Supervisor` hooks. |
| `Scope` | `Scope` & `Closeable` with LIFO finalizer execution (`addFinalizer`, `addFinalizerExit`), awaited async cleanup, `fork`, `close`, `extend`, `use`, `provide`. |
| `Effect` | Full Effect 4.2.0 core combinators: constructors (`succeed`, `fail`, `die`, `sync`, `suspend`, `try`, `tryPromise`, `callback`, `promise`, `gen`, `fn`, `fnUntraced`, `fnUntracedEager`), composition (`map`, `flatMap`, `andThen`, `tap`, `as`, `zip`, `all`, `forEach`, `race`, `raceAll`, `timeout`, `retry`, `repeat`, `schedule`), error handling (`catch`, `catchTag`, `catchTags`, `catchIf`, `catchFilter`, `catchCause`, `catchDefect`, `mapError`, `orElse`, `result`, `option`, `exit`), resources (`acquireRelease`, `acquireUseRelease`, `addFinalizer`, `ensuring`, `onExit`, `onInterrupt`, `scoped`), interruption (`interrupt`, `uninterruptible`, `interruptible`, `uninterruptibleMask`, `disconnect`), concurrency (`forkChild`, `forkDetach`, `forkScoped`, `forkIn`, `yieldNow`, `sleep`), services (`provide`, `provideService`, `provideServiceEffect`, `updateService`), runners (`runSync`, `runSyncExit`, `runPromise`, `runPromiseExit`, `runFork`, `runCallback` with `AbortSignal`). |
| `Layer` | Composable dependency graphs with `MemoMap` sharing (`succeed`, `sync`, `effect`, `scoped`, `unwrap`, `provide`, `provideMerge`, `merge`, `mergeAll`, `fresh`, `memoize`, `build`, `buildWithMemoMap`, `catch`, `catchCause`, `retry`, `launch`). `Layer.mock` supported on JS, marked `@corescript-js-only`. |
| `ManagedRuntime` & `Runtime` | Reusable application runtime owning a memoized `Layer` and shared `Scope` (`make`, `runSync`, `runPromise`, `runFork`, `runCallback`, `dispose`, `disposeEffect`). Ideal for per-request Workers and long-lived servers/SPAs. |
| Observability & config | `References`, `Logger`, `LogLevel`, `Console`, `Config`, `ConfigProvider`, `ErrorReporter`, `Tracer`, `Metric` (core service contracts + lightweight default/noop providers so user code and Effect internals compose without pulling heavy exporters). |

#### Layer 2 — Concurrency, coordination, scheduling, and caching

- **Mutable state:** `Ref`, `SynchronizedRef`, `SubscriptionRef`, `ScopedRef`
- **Coordination:** `Deferred`, `Latch`, `Semaphore`, `PartitionedSemaphore`
- **Queues & broadcast:** `Queue`, `PubSub`, `Take`
- **Fiber collections:** `FiberSet`, `FiberMap`, `FiberHandle`
- **Scheduling:** `Schedule`, `Cron`, `ExecutionPlan`
- **Caching, pooling, & batching:** `Pool`, `Resource`, `Cache`, `ScopedCache`, `RcRef`, `RcMap`, `LayerMap`, `LayerRef`, `Request`, `RequestResolver`

#### Layer 3 — Streaming

- `Pull`, `Channel`, `Sink`, `Stream` — full Effect 4.2.0 pull-based chunked streaming with backpressure, scoped resource cleanup, interruption propagation, concurrency combinators (`merge`, `flatMap` with concurrency, `broadcast`, `buffer`), scheduling (`debounce`, `throttle`, `schedule`, `retry`), and Web Streams interop (`Stream.fromReadableStream` / `Stream.toReadableStream`) for immediate Browser and Cloudflare Workers usability.

#### Layer 4 — Schema (Decoupled Sync Kernel + Effect Adapter + Programmatic AST-Free AOT)

- **Core modules:** `Schema`, `SchemaAST`, `SchemaParser`, `SchemaIssue`, `SchemaGetter`, `SchemaTransformation`, `SchemaRepresentation`, `StandardSchema`, `JsonSchema`, plus `@corescript/std/schema` (`Model`, `VariantSchema`, `SchemaCompiler`, `SchemaAOTCompiler`).
- **Key architectural departures from upstream:**
  1. **Zero-fiber synchronous kernel:** `SchemaAST` nodes are plain immutable data records/classes with **no parser methods attached to AST prototypes**. Synchronous parsing (`Schema.decodeUnknownSync`, `Schema.encodeUnknownSync`, `Schema.decodeUnknownResult`, `Schema.is`, `Schema.asserts`, `SchemaParser.decodeUnknownSync`) runs on a standalone synchronous engine returning `Result<A, SchemaIssue>` directly—importing **zero bytes** from `Effect`, `Fiber`, `Context`, or `Scheduler`.
  2. **Additive Effect adapter:** Effectful schema operations (`Schema.decodeUnknownEffect`, `Schema.encodeUnknownEffect`, async checks, service-dependent transformations) live in a separate adapter module that imports the Effect runtime only when referenced by the consumer.
  3. **Programmatic AST-free AOT codec API:** `@corescript/std/schema` (`SchemaAOTCompiler`) provides the programmatic runtime/codegen API to emit **standalone typed decoder, guard, and encoder modules** that do not install into or retain `SchemaAST` roots at runtime, while matching `SchemaIssue` error formatting and excess-property stripping identically to the interpreter. Upstream's `install(asts)` registry mode remains supported for dynamic/hybrid schemas. Build-time bundler plugins (`@corescript/vite/*`) are explicitly deferred to a future proposal.
  4. **No `SchemaJITCompiler` (`new Function`):** Runtime code generation via `new Function` fails under Cloudflare Workers and strict CSP. Omitted everywhere and replaced by AOT compilation.
- **Property testing support:** `Arbitrary` (tree-shaken unless imported by tests or `@corescript/vitest`).

#### Layer 5 — Testing (`@corescript/std/testing` and `@corescript/vitest`)

- `@corescript/std/testing`: `TestClock` (deterministic virtual time with `adjust`, `setTime`, `withLive`, `layer`), `TestConsole`, `TestSchema`.
- `@corescript/vitest`: full drop-in projection of `@effect/vitest` (`it.effect`, `it.live`, `it.scoped`, `it.scopedLive`, `it.layer`, `it.prop`, `layer(...)`, and Vitest re-exports).

### Explicitly deferred to follow-up proposals

The following module families and packages are **out of scope** for CS-0002 and will be proposed separately once this foundation lands:

- **Software Transactional Memory (STM):** all 11 `Tx*` modules (`TxRef`, `TxChunk`, `TxDeferred`, `TxHashMap`, `TxHashSet`, `TxPriorityQueue`, `TxPubSub`, `TxQueue`, `TxReentrantLock`, `TxSemaphore`, `TxSubscriptionRef`)
- **Build-time bundler plugins:** `@corescript/vite/*` (including automatic Vite/Rolldown AOT `Schema` compilation plugins)
- **Networking & APIs:** `@corescript/std/http`, `http-api`, `rpc`, `socket`, `net`
- **Persistence & databases:** `@corescript/std/sql`, `@corescript/sql-*`, `persistence`, `eventlog`
- **Platform service packages:** `@corescript/platform-browser`, `platform-node`, `platform-bun`, `platform-cloudflare`, `platform-apple` (along with OS-specific `FileSystem`, `Path`, `Terminal`, `Stdio`, `PlatformError`, `process`)
- **User interfaces & reactivity:** `@corescript/ui`, `ui-dom`, `ui-ssr`, `ui-kit`, `ui-devtools`, `@corescript/std/reactivity` (Atoms), and `effect@4.2.0`'s unstable `effect/ui` subpaths (`ui`, `ui/html`, `ui/kit`, `ui/testing`, `ui/html/testing`), which a follow-up proposal will consider for CoreScript UI
- **Distributed & specialized subpaths:** `cluster`, `workflow`, `workers`, `ai`, `chat`, `cli`, `graphql`, `jose`, `protobuf`, `crypto`, `encoding`, `observability`, `devtools`, `@corescript/opentelemetry`

> **Note on immediate server/web apps before HTTP/Platform proposals land:** Developers using `@corescript/std` immediately can wrap standard `fetch`, Cloudflare Workers `export default { fetch }`, Node's `node:http` / Hono / Remix handlers, and browser DOM events directly via `ManagedRuntime.make(AppLayer)`, `Effect.tryPromise`, `Effect.callback`, `Schema.decodeUnknownSync` / `StandardSchema`, and `Stream.fromReadableStream` / `toReadableStream`.

## Compiler Contract and Internal Implementation Policy

Because CoreScript uses **host-native Effect runtime implementations per target language**, `@corescript/std` separates two distinct contracts: its **public API & compiler contract** (which binds all portable user code across JS, Swift, Rust, and future native targets) and its **private JS implementation** (which runs only on JS targets and optimizes first for bundle size and speed).

### Part A — Public API and Compiler Contract (Strict Portability & Static Binding)

1. **Cross-host intrinsic manifest (`corescript-intrinsics.json`):** Every core runtime API (`Effect`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `ManagedRuntime`, `Scheduler`, `Clock`, `TestClock`, `Ref`, `Deferred`, `Queue`, `PubSub`, `Schedule`, etc.) is mapped in `corescript-intrinsics.json` to a stable cross-host intrinsic ID aligned 1-to-1 with [CS-0001](0001-swift-effect-projection.md)'s `CoreEffectRuntime` (`github:corescript/core-effect-swift`), `core-effect-rs`'s `effect_rt` (`github:corescript/core-effect-rs`), and future host runtimes (Kotlin, C#). Native CoreScript backends bind calls through `@corescript/std`'s `.d.ts` + manifest directly to the host-native runtime without ever compiling `@corescript/std`'s JS implementation.
2. **Finite recognized nominal factories:** `@corescript/std` supports both CoreScript's preferred portable function spellings (`const CartStore = Context.Service<CartStore>("shop/CartStore")`, `Schema.Struct(...)`) and upstream's class-extension spellings (`Context.Service<Self, Shape>()("id")`, `Schema.TaggedError`, `Schema.Class`, `Schema.TaggedClass`, `Data.TaggedError`, `Data.Error`, `Data.Class`, `Data.TaggedClass`). The exact allowlist is recorded in `corescript-intrinsics.json` so native front ends recognize each declaration statically as a nominal type.
3. **Compiler-resolvable `dual` signatures:** Public `dual` functions declare explicit data-first and data-last TypeScript overloads and register their overload pairing in `corescript-intrinsics.json`. The few that `effect@4.2.0` declares with a single conditional-type signature instead (such as `Effect.forever`, `Effect.ignore` and `Stream.flatten`) keep that declaration, and the manifest marks them as resolved by signature: the argument's type selects the form. Native CoreScript backends resolve direct calls statically to the matching host-native overload with zero runtime dispatch.
4. **Honest public types:** No public parameter that receives a caller's value is typed `any`: the parameters `effect@4.2.0` types `any` (bare, or as the element of a rest parameter, such as `Console.log(...args)` and `Console.dir(item, options)`) take `unknown` instead, which accepts every argument (`DEV-007`). Type-level wildcard `any` (type-parameter constraints and defaults, conditional types, and wildcard type arguments such as `Fiber<any, any>`) stays exactly as `effect@4.2.0` declares it, because changing it would change assignability, and the projection adds no `any` beyond upstream's, which the API diff enforces.
5. **Explicit portability annotations (`@corescript-js-only`):** Public APIs that exist solely for JS-host compatibility with `effect@4.2.0` and have no direct native runtime equivalent (such as `Proxy`-backed `Data.taggedEnum`, `Equal.byReference`, and `Layer.mock`) are tagged `@corescript-js-only` in JSDoc and `corescript-intrinsics.json`. They work seamlessly on JS targets and tree-shake to zero bytes when unused, while CoreScript's checker refuses them in portable shared code targeting native hosts with a concrete rewrite.

### Part B — Private JS Implementation Policy (Size & Performance First, Clean Style by Default)

1. **Non-negotiable runtime invariants (never violated internally):**
   - **Zero `eval`, zero `new Function`, zero `with`** (required for Cloudflare Workers and strict browser CSP).
   - **Zero `node:*` imports** anywhere in `packages/std/src/**` (required for Browser and Workers portability).
   - **`"sideEffects": false`** and strict layer-dependency direction (Layer 0 and Layer 4's sync `Schema` kernel must import zero bytes from Layer 1+).
2. **Default style on principle:** Prefer concrete ES classes, typed rest parameters, non-reflective `Formatter`, and honest internal types—avoiding `Proxy`, `Reflect`, `Object.setPrototypeOf`, `arguments`, and internal `any` wherever they carry no bundle-size or speed penalty.
3. **Measured performance and bundle-size escape hatch:** Because `packages/std/src/internal/**` runs exclusively on JavaScript engines and is never compiled to Swift or Rust, private internals **may** use JS-specific techniques when benchmarks prove a meaningful gzip/Brotli or runtime speedup—for example:
   - `Object.create(Proto)` + `/*#__PURE__*/` annotations if an ES class hierarchy hurts Rollup/terser tree-shaking or gzip/Brotli size.
   - An `arguments`-based fast path inside `Function.dual` or `pipe` if rest-parameter array allocation regresses hot-path throughput.
   - Localized internal casts inside the fiber trampoline / interpreter loop behind sound, `tstyche`-verified public signatures.

   Code ported from `effect@4.2.0` keeps upstream's techniques where they are (its `Object.create` prototypes, the `arguments`-based `dual` fast paths, `Object.setPrototypeOf`, the `Proxy`-backed PORT APIs), held by upstream's runtime and `tstyche` tests and by this proposal's size and performance gates. New code follows the default style, and every escape hatch it adds must be isolated inside `src/internal/**`, annotated with a short benchmark rationale, and covered by upstream runtime + `tstyche` tests.

## Bundle Size and Performance Design

### Architectural levers

1. **Decoupled synchronous `Schema` kernel:** Separate AST data structures from interpreters and route sync decoding (`decodeUnknownSync`, `decodeUnknownResult`, `is`, `asserts`) through a pure `Result<A, SchemaIssue>` engine with **zero Effect runtime imports**.
2. **AST-free AOT `Schema` codecs:** Emit self-contained typed validator/decoder/encoder functions via `SchemaAOTCompiler` that perform direct structural checks and emit identical `SchemaIssue` trees without importing `SchemaAST` or the interpreter.
3. **Lightweight `Equal` / `Hash` / `Inspectable`:** Keep full structural equality and hashing semantics while avoiding pinning heavy reflective formatting tables onto minimal `Option` and `Result` values.
4. **Build-time observability separation:** Keep `Tracer`, `Supervisor`, and `Metric` hooks cleanly tree-shakeable when unused, and prefer untraced internal combinators under explicit span boundaries (`Effect.fn` at feature/request boundaries, `Effect.fnUntraced` in hot inner loops).
5. **Hard safety invariant ([VISION.md](../VISION.md)):** No size optimization or build profile may ever turn cancellation, finalizers, interruption masks, or schema validation into silent no-ops.

### Concrete size and speed budgets

Measured with the exact Rollup + esbuild + terser (gzip-9 and Brotli-11) pipeline established in the projection study, executing every bundled fixture and checking its stdout:

| Consumer fixture | `effect@4.2.0` gzip | `effect@4.2.0` Brotli | `@corescript/std` target (gzip) | Hard structural invariant |
| --- | ---: | ---: | ---: | --- |
| `Option` / `Result` utilities | 3.81 kB | 3.51 kB | ≤ 2.50 kB | 0 bytes of fiber runtime |
| `Effect.gen` + `map` + `runSync` | 8.41 kB | 7.73 kB | ≤ 6.50 kB | Tree-shakes unused async/concurrency |
| Async `sleep` + `promise` + `Effect.all` | 12.73 kB | 11.70 kB | ≤ 10.65 kB (amended from 10.50) | Full interruption & structured concurrency |
| `Stream.range` → `map` → `filter` → `runFold` | 10.76 kB | 9.83 kB | ≤ 9.00 kB | Full chunked backpressure & scope cleanup |
| Service + `Layer.succeed` + `ManagedRuntime` | 12.29 kB | 11.26 kB | ≤ 10.65 kB (amended from 10.00) | Full `MemoMap` sharing & `dispose` |
| `Schema.decodeUnknownSync` (interpreted) | 21.02 kB | 19.11 kB | ≤ 10.10 kB (amended from 9.00) | **0 bytes of `FiberImpl` / `Effect` runtime** |
| `Schema.is` (type guard) | 20.18 kB | 18.41 kB | ≤ 8.90 kB (amended from 7.00) | **0 bytes of `FiberImpl` / `Effect` runtime** |
| `Schema` AOT (AST-free generated codec) | 23.16 kB | 21.05 kB | **≤ 5.00 kB** (smaller than interpreted) | **0 bytes of `SchemaAST` and `FiberImpl`** |

The `effect@4.2.0` columns are measured by `core-effect-ts`'s size benchmark with the same pipeline. Four budgets were amended during implementation to measured sizes, because what remains in those bundles is behavior `effect@4.2.0` defines and the oracle checks. For the layer fixture that is `ManagedRuntime.runSync`'s async-effect error path, `toString` formatting of `Exit` and `Cause`, and `MemoMap`; moving to 4.2.0 then added upstream's own runtime growth to it and to the async fixture (the fiber context cache, the Workers-safe async-context resume, the `Effect.all` and `forEach` fast paths, and `Context`'s overlay-preserving merge), which effect grew by as much. For the two `Schema` fixtures it is the `make` getters every schema carries, `SchemaError`'s yieldability, and `is`'s defect `Cause`. Each could only reach its original target by removing one of those behaviors, so the owner chose to keep upstream behavior.

Both gzip-9 and Brotli-11 are tracked in CI (since micro-optimizations can shrink gzip while inflating Brotli).

**Runtime performance gates (serial-repeat fresh-process benchmarks on Node 26 against `effect@4.2.0`; each repeat runs both targets in a code layout of its own, and a case's time is the mean over those layouts, because where code lands in memory alone moves a nanosecond-scale case by up to 10%):**

- Core runtime operations (`fork`/`join`, bounded `Queue`, `Pool`, `HashMap`, service + `Layer` request, `Effect.gen` loops): no regression > 5% on any path, targeting parity or improvement.
- `Schema` AOT valid-input decoding on rotating 256-input nested records: ≥ 10x speedup over interpreted decoding (matching the 11.5x measured headroom), with invalid-input paths explicitly measured and visible (no hidden slowdowns).

## Upstream Compatibility, Portability, and Deviation Ledger

Compatibility with pinned `effect@4.2.0` (`b16fde22dd`) is the default for every covered module on JavaScript targets. Intentional deviations and native-portability boundaries are tracked in two explicit ledgers:

### Omitted on all targets

| ID | Upstream API (`effect@4.2.0`) | Reason | Replacement |
| --- | --- | --- | --- |
| `DEV-001` | `effect/schema/SchemaJITCompiler` (`enable`) | Uses `new Function` runtime codegen, which fails on Cloudflare Workers without `unsafe-eval`, strict browser CSP, and all native targets. | `@corescript/std/schema` `SchemaAOTCompiler` (programmatic AST-free codec generation). |

### Changed on all targets

| ID | Upstream behavior (`effect@4.2.0`) | Reason | What code observes instead |
| --- | --- | --- | --- |
| `DEV-002` | The `Equal` and `Hash` protocol methods on `Option`, `Result`, `Exit`, `Cause`, `Context`, `Duration` and the `Interrupt` reason import `Equal` and `Hash` to compare and hash nested values. | Those prototypes pinned 4.7 kB of minified structural equality and hashing into every bundle that creates such a value, even one that never compares or hashes. `Equal` and `Hash` now install their implementations into the protocol methods when they load, and every caller of the methods (`Equal.equals`, `Hash.hash`, `HashMap`, `HashSet`, `Data`, the runtime) loads them first. | Identical results wherever `Equal` or `Hash` is loaded. Calling a method by its key (`value["~effect/Equal"](other)`) in a program that never loads `Equal` throws an error naming the module, instead of answering. |
| `DEV-003` | Modules generated by `SchemaAOTCompiler.compile` and `SchemaAOTCompiler/Build` import `effect/schema/SchemaCompiler/runtime` and `effect/SchemaAST`. | A consumer of `@corescript/std` has no `effect` package, so those specifiers do not resolve without a bundler alias. | Generated modules import `@corescript/std/schema/SchemaCompiler/runtime` and `@corescript/std/SchemaAST`. The two upstream assertions on the generated text (`SchemaAOTCompiler.test.ts`, `SchemaAOTCompilerBuild.test.ts`) expect these specifiers instead. |
| `DEV-004` | Every `SchemaAST` node class has a public `getParser` method that builds the node's Effect-based parser, the leaf node classes carry the `toCodecJson`/`toCodecStringTree` members that derive their JSON and string-tree codecs, and `SchemaAST` exports the `@internal` helpers and node methods those parsers and projections use (`parseArray`, `parseProperties`, `stepArray`, `stepProperty`, the union candidate helpers, the key-matching methods of `String` and `Number`, and the node `flip` methods). | Layer 4 departure 1: parser methods on AST prototypes pin every node's parser, and through it the Effect runtime, into every bundle that constructs a schema, so synchronous decoding cannot shed the fiber runtime. | AST nodes are data and have no `getParser`; the parsing helpers live in the synchronous kernel, codec derivation in the module that derives codecs, and the internal `runtime` object that generated modules call follows the kernel. Every decoding, encoding and guard result is unchanged; code that called `ast.getParser` decodes through `SchemaParser` instead. One case differs: in a bundle that never loads the Effect adapter (it loads with every public constructor of an effectful getter, transformation, declaration or check), a hand-built AST node whose callback returns a non-`Exit` effect makes synchronous decoding die with a defect that names the adapter, where upstream would run the effect. In such a bundle `schema.makeEffect` also runs the constructor's transformations when called and returns their `Exit`, where upstream returns an effect that runs them when it runs; running either gives the same result. Index signatures are parsed and projected through code that `SchemaAST.IndexSignature`'s constructor installs, which every library path that builds one calls (`Schema.Record`, `StructWithRest`, `Json`, the JSON Schema and representation decoders); a program that hand-builds an `Objects` node with a plain-object index signature and never constructs an `IndexSignature` gets an error naming that constructor, where upstream parses it. |
| `DEV-006` | When the runtime combines the causes of an effect and its failed finalizer (`ensuring`, `onExit`, `acquireRelease`, scope finalizers), or of several failed fibers under `Effect.all`/`forEach` with concurrency, it drops reasons that are structurally equal by `Equal.equals`. | That dedupe pinned `Equal` and `Hash` (5.1 kB minified) into every program that can fail concurrently or run a finalizer. The runtime now dedupes through the same slot `Equal` and `Hash` fill under `DEV-002`. | Identical results wherever `Equal` or `Hash` is loaded, including every program that calls `Cause.combine`, `Equal`, `Hash`, `HashMap`, `HashSet` or `Data`. In a program that never loads them, the runtime drops only identical reasons (the same error, defect or fiber), so a combined cause can keep two structurally equal but distinct `Fail` or `Die` reasons (`reasons.length`, `Cause.pretty`) where upstream keeps one. Interruption and finalizers are unaffected. |
| `DEV-007` | A few public parameters are typed `any`: `Console`'s methods (`log(...args)`, `dir(item, options)`, `table(tabularData)`, …), the iterators' `next(...args)` on `Effect`, `Option` and `Result`, the rest arguments of `Match`'s `When` and `Not` predicates, and `Schema.makeClassTrusted`'s constructor input. | Part A item 4: no public parameter is typed `any`. | Those parameters are `unknown`. Every argument is still accepted; only code that reads the parameter's type back (`Parameters<typeof Console.log>`) sees `unknown`. The API diff ledger lists each one. Two kinds keep `any`: the parameters of callback types a caller supplies (`uniqueBy`, a JSON reviver), where `unknown` would reject narrower callbacks, and the constructor of the class `Effectable.Mixin` returns, which TypeScript's mixin rule requires to take `...args: any[]`. |

### Changed on hosts without `setImmediate` and `scheduler.postTask`

| ID | Upstream behavior (`effect@4.2.0`) | Reason | What code observes instead |
| --- | --- | --- | --- |
| `DEV-008` | The default scheduler yields with `setImmediate`, else `scheduler.postTask`, else `setTimeout(f, 0)`. | Hosts clamp nested `setTimeout(f, 0)` to 4 ms, so where neither of the first two exists (Safari, for one) a yielding fiber runs at most about 250 times a second; the browser row of Tier-1 runtimes requires `MessageChannel` yielding. | Where neither exists but `MessageChannel` does, the scheduler yields through one `MessageChannel` it creates on first use, never at import; `setTimeout(f, 0)` stays the last fallback. Hosts with `setImmediate` or `scheduler.postTask` keep upstream's behavior. |

### Changed on hosts without `node:assert`

| ID | Upstream behavior (`effect@4.2.0`) | Reason | What code observes instead |
| --- | --- | --- | --- |
| `DEV-005` | `TestSchema` (`effect/testing`) and `@effect/vitest`'s `assert` helpers import `node:assert`, so they throw `node:assert`'s `AssertionError` with Node's message text, and do not load on a host without `node:assert`. | CS-0002 runs the testing modules on browsers and `workerd`, and `@corescript/std` imports no `node:*` module. | On Node, and wherever `process.getBuiltinModule("node:assert")` exists, identical. Elsewhere `TestSchema` throws the projection's own error named `AssertionError` with the same fields, and `@corescript/vitest` asserts through Vitest's `chai` assert, whose message text differs (`expected { a: 1 } to deeply equal { a: 2 }`). The 9 upstream tests that check the class or Node's message text are skipped in the Chromium run under this entry. |

### Supported on JS targets, marked `@corescript-js-only` for native portability

These APIs remain available in `@corescript/std` on JavaScript targets (so existing `effect@4.2.0` code and upstream tests work as a drop-in alias, and tree-shake to zero bytes when unused), but are annotated `@corescript-js-only` in `corescript-intrinsics.json` and refused by CoreScript's checker when compiling portable shared code for native targets (`core-effect-swift`, `core-effect-rs`, and future Kotlin/C# hosts):

| ID | API | Why JS-only | Portable CoreScript rewrite (taught in `LLMS.md`) |
| --- | --- | --- | --- |
| `PORT-001` | `Data.taggedEnum<T>()` | Synthesizes constructors via `Proxy` from a type-only generic with no runtime tag list. | `Schema.TaggedStruct` / `Schema.TaggedUnion`, a `Data.TaggedClass("Tag")` per variant, or an explicit constructor map. |
| `PORT-002` | `Equal.byReference(obj)` | Wraps an object in `new Proxy(obj, {})` to opt out of structural equality without marking the original. | `Equal.byReferenceUnsafe(obj)` or an explicit reference wrapper class. |
| `PORT-003` | `Layer.mock(service, partial)` | Uses `Proxy` + dynamic property interception to synthesize unimplemented service stubs. | Explicit test double via `Layer.succeed(Service, { ... })` with `Effect.die` for unused methods. |
| `PORT-004` | Higher-order `dual` values with unresolvable arity | Passing a `dual` function as a value where call-site arity cannot be determined statically. | Explicit arrow function `(a) => fn(a, b)`. |
| `PORT-005` | Dynamic `class X extends expr()` outside recognized allowlist | Native targets cannot evaluate arbitrary computed base-class expressions at runtime. | Use the recognized factories (`Context.Service`, `Schema.Class`, `Schema.TaggedClass`, `Schema.TaggedError`, `Data.Class`, `Data.TaggedClass`, `Data.Error`, `Data.TaggedError`) or ordinary classes. |

Any additional deviation discovered during implementation must be proposed, reviewed, and added to this ledger before tests for it may be skipped—never silently worked around.

## Shared Cross-Runtime Conformance Suite (`github:corescript/core-effect-conformance`)

Because `core-effect-ts` (`CS-0002`), `core-effect-swift` (`CS-0001`), `core-effect-rs` (`github:corescript/core-effect-rs`), and future host-native Effect projections (Kotlin, C#) are independent implementations of the same Effect 4 contract, trusting each repo's hand-translated tests alone risks silent semantic drift. To make cross-host agreement mechanical (Principles 3 and 5), we define a small, language-neutral conformance repository: **`github:corescript/core-effect-conformance`**, pinned by exact git commit SHA in every host runtime's CI.

### Design principles

1. **Oracle-verified against `effect@4.2.0` first:** `core-effect-conformance` includes a small Node reference runner that executes every scenario against pinned upstream `effect@4.2.0` (`b16fde22dd`). No scenario can merge into `core-effect-conformance` unless upstream `effect@4.2.0` passes it—preventing the conformance suite itself from drifting from the specification.
2. **Closed declarative AST, not a scripting language:** Rather than inventing a general-purpose DSL, runtime scenarios use a compact, schema-validated JSON AST (~30 opcodes) mapped directly onto each host runtime's own APIs by a thin ~300–500 LOC adapter per language.
3. **Capability-tagged suites:** Every fixture declares a `capabilities` array (e.g., `["core", "scope", "interruption"]`, `["concurrency", "test-clock"]`, `["schema"]`). Each host runtime runs 100% of fixtures whose capabilities match its implemented surface, with zero per-test weakening.

### Suite structure

```text
github:corescript/core-effect-conformance
├── schema/
│   ├── scenario.schema.json    # JSON Schema validating all runtime scenario files
│   └── vector.schema.json      # JSON Schema validating data/schema contract vectors
├── scenarios/                  # Suite A: Declarative runtime behavior scenarios
│   ├── cause/                  # Fail/Die/Interrupt classification, combine, annotations
│   ├── core/                   # Laziness, reuse, flatMap stack safety, defect catching
│   ├── interruption/           # Fork/interrupt, uninterruptible, uninterruptibleMask/restore
│   ├── scope/                  # LIFO finalizers, async cleanup, acquireRelease on interrupt/fail
│   ├── context-layer/          # Service/Reference lookup, restoration, Layer MemoMap sharing vs fresh
│   ├── test-clock/             # Virtual sleep ordering, adjust/setTime, timeout/race determinism
│   ├── concurrency/            # Ref, Deferred, Queue backpressure, PubSub, Semaphore, Latch
│   └── schedule/               # Recurs, spaced, exponential, retry/repeat stop conditions
├── vectors/                    # Suite B: Language-neutral data & codec vectors
│   ├── duration.json           # Parsing, arithmetic, comparison, edge cases
│   ├── datetime.json           # ISO/millis parsing, formatting, zoned math
│   └── schema-json.json        # JSON decode/encode, excess-property stripping, union matching, issue paths
└── oracle-effect-4/            # Reference runner verifying every fixture against pinned effect@4.2.0
```

### Suite A opcode set and fixture example

The closed runtime opcode set covers ~30 primitives:

- **Values & errors:** `succeed`, `fail`, `die`, `syncRecord` (records an event label and returns a value), `flatMap`, `catchAll`, `catchTag`, `catchCause`, `mapError`
- **Resources & scopes:** `ensuring`, `acquireRelease`, `scoped`, `addFinalizer`
- **Fibers & interruption:** `forkChild`, `forkDetach`, `join`, `interrupt`, `interruptSelf`, `uninterruptible`, `uninterruptibleMask`, `restore`, `race`, `all` (with `concurrency`)
- **Context & layers:** `provideService`, `serviceGet`, `referenceGet`, `layerSucceed`, `layerScoped`, `layerMemoShared`, `layerFresh`
- **Time & concurrency:** `sleep`, `testClockAdjust`, `timeout`, `refMake`/`refUpdate`/`refGet`, `deferredMake`/`deferredSucceed`/`deferredAwait`, `queueBounded`/`queueOffer`/`queueTake`, `scheduleRecurs`/`scheduleSpaced`/`retry`/`repeat`
- **Tracing:** `recordEvent` (appends a string label to an ordered test event log)

Example fixture (`scenarios/scope/lifo-finalizers-on-interrupt.json`):

```json
{
  "id": "scope/lifo-finalizers-on-interrupt",
  "capabilities": ["core", "scope", "interruption", "test-clock"],
  "program": {
    "op": "scoped",
    "body": {
      "op": "sequence",
      "steps": [
        {
          "op": "acquireRelease",
          "acquire": { "op": "recordEvent", "label": "acquire:a" },
          "release": { "op": "recordEvent", "label": "release:a" }
        },
        {
          "op": "acquireRelease",
          "acquire": { "op": "recordEvent", "label": "acquire:b" },
          "release": { "op": "recordEvent", "label": "release:b" }
        },
        {
          "op": "forkChild",
          "bind": "worker",
          "body": { "op": "sleep", "millis": 1000 }
        },
        { "op": "interrupt", "fiber": "worker" },
        { "op": "recordEvent", "label": "done" }
      ]
    }
  },
  "expected": {
    "exit": { "kind": "success" },
    "events": ["acquire:a", "acquire:b", "done", "release:b", "release:a"]
  }
}
```

`core-effect-ts` (on Node 26, Chromium, and `workerd`), `core-effect-swift` (via `swift test` in `CS-0001`), and `core-effect-rs` (via `cargo test` against `core_effect` / `effect_testing`) all execute this exact fixture and assert identical `exit` structure and ordered `events` traces. Any future Kotlin or C# runtime joins the same guarantee by writing one ~300–500 LOC runner against the same pinned commit SHA.

## Verification and Acceptance Criteria

Proposal 0002 cannot move to `active-review` until every gate below passes in CI with zero weakened assertions:

1. **Upstream runtime oracle (3 runtimes):** Run every covered upstream `effect@4.2.0` runtime test file listed under [Pinned upstream oracle](#pinned-upstream-oracle), plus the `@effect/vitest` tests, against `@corescript/std` via module alias (`"effect"` → `"@corescript/std"`):
   - **Node 26:** 100% pass. The only upstream tests that do not run are those named in `core-effect-ts`'s oracle manifest, each with the deferral it exercises or its ledger ID: `DEV-001` excludes the 4 `SchemaJITCompiler*` test files and skips, by name, the cases in other schema compiler test files that enable the JIT compiler; cases in covered files that use a deferred module (such as `Effect.tx` with `TxRef`) are skipped by name, citing the deferral.
   - **Cloudflare Workers (`workerd` via `@cloudflare/vitest-plugin`, the renamed successor of `@cloudflare/vitest-pool-workers`, which supports Vitest 5):** Full core, concurrency, stream, and schema suites pass with zero global-scope I/O errors and zero dangling handles; a Worker that imports every public module at top level serves a request with and without Node compatibility.
   - **Browser (headless Chromium via Vitest browser mode):** Full core, concurrency, stream, and schema suites pass, including cooperative yielding checks.
   - **On both,** the only tests that do not run are those the Node run skips, those that use a facility the host lacks (`node:*` modules, Node-only globals, `vi.resetModules`, `vi.stubEnv`), which a static reader lists in `core-effect-ts`'s committed exclusion files, those that assert Node's or V8's own behavior (stack text, `setImmediate`), each skipped by name with the evidence that it fails on `effect@4.2.0` on that host too, and in Chromium the cases under `DEV-005`.
2. **Shared cross-runtime conformance oracle:** 100% of applicable `github:corescript/core-effect-conformance` scenarios and vectors pass on Node 26, Chromium, and `workerd` (verified against the same pinned commit SHA validated on `effect@4.2.0`).
3. **Upstream type-level oracle (`tstyche`):** All 68 covered `.tst.ts` files (45 root, 21 schema and 1 `arbitrary/`, plus a trimmed copy of `schema/SchemaCompiler.tst.ts` without its `SchemaJITCompiler` case under `DEV-001`) pass under TypeScript's strict checker against `@corescript/std` via module alias.
4. **API surface diff & compiler manifest check:** Automated export & signature comparison against pinned `effect@4.2.0` reports zero unledgered missing exports or incompatible signatures across all covered modules, and validates `corescript-intrinsics.json` completeness (every core primitive mapped, every `PORT-*` API tagged `@corescript-js-only`).
5. **Host-neutrality, layer-boundary, and hygiene gate:** Strict `tsconfig` + Oxlint passes with 0 errors across `packages/std/src/**` verifying:
   - 0 `eval` / `new Function` / `with`
   - 0 `node:*` imports
   - `"sideEffects": false`
   - Strict layer-dependency direction (Layer 0 and Layer 4 sync `Schema` kernel have 0 imports from Layer 1+)
   - 0 public parameters typed `any` (`DEV-007`) and no `any` beyond `effect@4.2.0`'s own declarations; every escape hatch new code adds in `src/internal/**` is annotated with its benchmark justification.
6. **Bundle size & attribution gate:** Automated Rollup + esbuild + terser measurement checks every fixture's runtime stdout, asserts all gzip-9 and Brotli-11 budgets above, and verifies post-terser sourcemap attribution shows **0 bytes of `FiberImpl`** in sync `Schema` fixtures and **0 bytes of `SchemaAST`** in AST-free AOT fixtures.
7. **Serial performance gate:** Reproducible fresh-process serial-repeat benchmarks against pinned `effect@4.2.0` on Node 26, averaged over varied code layouts, meet the regression and AOT speedup gates (both valid and invalid schema paths reported).
8. **Runnable docs & agent guide:** All JSDoc `import.meta.vitest` examples and `LLMS.md` examples type-check and pass under Vitest.
9. **Three real-consumer smoke apps:** Working, tested example apps in `examples/`—a Vite browser SPA, a Node 26 HTTP server, and a Cloudflare Worker—exercising `Effect.gen`, `Context.Service`, `Layer`, `ManagedRuntime`, `Schema` (interpreted + programmatic AOT), `Stream`, structured concurrency, and `@corescript/vitest`.

## Phased Implementation Plan

The implementing agent executes across seven verifiable milestones:

1. **Milestone 1 — Repos, tooling, and oracles:** Bootstrap `github:corescript/core-effect-ts` (pnpm, Knope, strict `tsconfig`, Oxlint ruleset) and `github:corescript/core-effect-conformance` (initial scenario/vector schemas + `effect@4.2.0` oracle verifier). Wire up `tooling/oracle` (Vitest across Node + Chromium + `workerd`, `tstyche`, API diff, conformance runner) and `tooling/benchmarks` (gzip/Brotli attribution and serial perf).
2. **Milestone 2 — Layer 0 (Pure foundations):** Implement `Function` (`dual`/`pipe`/`flow`), `Pipeable`, `Types`, `HKT`, `Predicate`, `Order`, `Equivalence`, `Equal`, `Hash`, `Inspectable`, `Formatter`, `Option`, `Result`, `Data`, `Match`, primitives, collections (`Chunk`, `HashMap`, `HashSet`, `Mutable*`), `Duration`, and `DateTime`. Pass upstream Layer 0 runtime + type tests and hit the `option-result` bundle budget.
3. **Milestone 3 — Layer 1 (Fiber runtime, Context, Scope, Layer, ManagedRuntime):** Implement `Cause`, `Exit`, `Effectable`, `Context`, `Scheduler` (Browser/Node/Workers-safe lazy init), `Clock`, `Random`, `Fiber` trampoline, `Scope`, `Effect`, `Layer` (`MemoMap`), `ManagedRuntime`, and core `Config`/`Logger`/`Console`/`Tracer`/`Metric` contracts. Pass upstream Layer 1 runtime + type tests, core conformance scenarios, and hit `core-sync`, `core-async`, and `layer-managed-runtime` bundle budgets.
4. **Milestone 4 — Layer 2 & Layer 5 (Concurrency, Scheduling, Caching, Testing):** Implement `Ref`, `SynchronizedRef`, `SubscriptionRef`, `ScopedRef`, `Deferred`, `Latch`, `Semaphore`, `PartitionedSemaphore`, `Queue`, `PubSub`, `Take`, `FiberSet`, `FiberMap`, `FiberHandle`, `Schedule`, `Cron`, `ExecutionPlan`, `Pool`, `Resource`, `Cache`, `ScopedCache`, `RcRef`, `RcMap`, `LayerMap`, `LayerRef`, `Request`, `RequestResolver`, `@corescript/std/testing` (`TestClock`, `TestConsole`, `TestSchema`), and `@corescript/vitest`. Pass concurrency/test-clock/schedule conformance scenarios.
5. **Milestone 5 — Layer 3 (Streaming):** Implement `Pull`, `Channel`, `Sink`, `Stream` (including Web `ReadableStream` interop). Pass upstream Stream/Sink/Channel tests and hit the `stream-fold` bundle budget.
6. **Milestone 6 — Layer 4 (Decoupled Schema & Programmatic AST-free AOT):** Implement data-only `SchemaAST`, zero-fiber sync `SchemaParser` + `SchemaIssue` + `Schema`, additive Effect adapter, `SchemaTransformation`, `SchemaRepresentation`, `StandardSchema`, `JsonSchema`, `Arbitrary`, and programmatic AST-free `SchemaAOTCompiler`. Pass upstream Schema runtime + type tests, schema conformance vectors, and hit `schema-decode-sync`, `schema-is`, and `schema-aot` size and speed budgets.
7. **Milestone 7 — Cross-runtime verification, manifest, docs, and smoke apps:** Finalize `corescript-intrinsics.json`; green CI across Node 26, Chromium, and `workerd`; generate and verify `LLMS.md` agent guide; build and test `examples/web-vite`, `examples/server-node`, and `examples/worker-cf`.

## Alternatives Considered

### Re-exporting upstream `effect` with build-time patches

Wrapping `effect@4.2.0` avoids reimplementing the runtime, but directly violates [VISION.md](../VISION.md)'s non-goal ("Neither is the `effect` package at run time"): it cannot decouple synchronous `Schema` decoding from the 19.5 kB fiber runtime without forking `SchemaAST`, cannot make AOT codecs AST-free and smaller than interpreted, and leaves CoreScript's compiler intrinsic contract dependent on upstream's internal layout.

### Enforcing strict CoreScript subset purity inside `@corescript/std`'s private JS internals

Requiring every private line of `packages/std/src/internal/**` to obey CoreScript's native-compilation subset would only be necessary if the CoreScript compiler compiled `@corescript/std`'s JS interpreter to Swift/Kotlin/C#. Because CoreScript instead ships dedicated host-native Effect runtimes (`core-effect-swift`, `core-effect-rs`, and future Kotlin/C# runtimes) behind one shared TypeScript API contract, forcing JS internals to take bundle-size or throughput regressions to satisfy a native compiler that never compiles them is pure downside. Keeping clean subset-friendly style as the default while allowing benchmark-justified JS optimizations inside `src/internal/**` delivers the best JS bundles and runtime speed with zero compromise on public portability.

### Designing a brand-new, smaller TypeScript Effect API

Dropping Effect 4's API for a bespoke minimal API could shave a few additional kilobytes, but sacrifices Effect 4's 190+ core runtime tests, 70+ type tests, bundler-alias compatibility, and the massive training corpus agents already know (Principles 1 and 8). Per the projection study's gate, API changes are only justified after a compatible projection is measured and remaining cost is proven to come from a required public behavior.

### Including HTTP, SQL, STM, Bundler Plugins, Platforms, and CoreScript UI in CS-0002

Specifying the entire full-stack surface in one proposal would delay landing the core foundation and entangle core fiber/schema semantics with platform-specific HTTP/DB/bundler/UI host contracts. Keeping CS-0002 tightly scoped to `@corescript/std` core, `@corescript/vitest`, and `core-effect-conformance` gives follow-up proposals (HTTP/Platforms, SQL, `@corescript/vite/*`, CoreScript UI) a rock-solid, already-verified base.

## Resolved Review Decisions

All open questions raised during initial review of PR #6 have been resolved:

1. **Host-native runtime strategy & JS internal policy:** Native targets bind to host-native Effect runtimes (`core-effect-swift`, `core-effect-rs`, and future Kotlin/C# runtimes) through `@corescript/std`'s public API + `corescript-intrinsics.json` rather than compiling `@corescript/std`'s JS internals. Avoiding restricted subset constructs inside `src/internal/**` remains the default style on principle, but bundle size and JS runtime performance take precedence via measured internal escape hatches.
2. **STM (`Tx*` modules):** Deferred to a follow-up proposal.
3. **Proxy-based upstream conveniences (`Data.taggedEnum`, `Equal.byReference`, `Layer.mock`):** Kept working on JS targets for drop-in `effect@4.2.0` parity (tree-shaken to 0 bytes when unused) and marked `@corescript-js-only` (`PORT-001`–`PORT-003`) in the compiler contract so portable shared code targeting native hosts gets static refusals and rewrites; `LLMS.md` teaches the portable idioms by default. `SchemaJITCompiler` (`new Function`) remains omitted everywhere (`DEV-001`).
4. **AST-free `Schema` AOT delivery:** Scoped to the programmatic `SchemaAOTCompiler` API in CS-0002; build-time bundler plugins (`@corescript/vite/*`) are deferred to a future proposal.
5. **Shared cross-runtime conformance testing:** Specified via `github:corescript/core-effect-conformance` (declarative JSON runtime scenarios + data/schema vectors verified against pinned `effect@4.2.0` and executed across `core-effect-ts`, `core-effect-swift`, and `core-effect-rs`, plus future Kotlin/C# runtimes).
