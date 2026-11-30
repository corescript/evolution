---
id: proposal.0002
title: TypeScript-First Effect Projection (@corescript/std and @corescript/vitest)
authors: [Mark Malstrom]
status: draft
pull-request: https://github.com/corescript/evolution/pull/6
supersedes: []
---

# CS-0002: TypeScript-First Effect Projection (`@corescript/std` and `@corescript/vitest`)

* **Proposal:** CS-0002 (`proposal.0002`)
* **Author(s):** Mark Malstrom
* **Status:** Draft
* **Repository:** `github:corescript/core-effect-ts`
* **Targets:** Browsers, Node 26+, Cloudflare Workers (Bun via Node compatibility initially)
* **Pinned Upstream Specification:** `effect@4.1.7` and `@effect/vitest@4.1.7` (commit `ddc5b589c6cb1e77b9e0ea6deaf8b9279b2d7050`, `Effect-TS/effect`)
* **Companion Proposal:** [Proposal 0001: Swift-First Effect Projection](0001-swift-effect-projection.md) (`github:corescript/core-effect-swift`)
* **Implementation:** Pending

## Summary

This proposal specifies the TypeScript-first projection of Effect 4, developed in a dedicated monorepo (`github:corescript/core-effect-ts`) and published under `@corescript/*`. It covers the core standard-library foundation:

- **`@corescript/std`** — a subset-clean, zero-dependency TypeScript implementation of Effect 4's core surface: `Effect`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `ManagedRuntime`, `Scheduler`, `Clock`, `Random`, concurrency and coordination primitives, `Schedule`, `Stream` / `Sink` / `Channel` / `Pull`, `Schema` (with a decoupled synchronous kernel and an AST-free AOT codec path), core pure data structures, and `@corescript/std/testing` (`TestClock`, `TestConsole`, `TestSchema`).
- **`@corescript/vitest`** — Vitest integration mirroring `@effect/vitest` (`it.effect`, `it.live`, `it.scoped`, `it.scopedLive`, `it.layer`, `it.prop`).

The projection serves two goals at once:

1. **Immediate TypeScript adoption for web apps and servers.** Developers and agents can write production TypeScript code against `@corescript/std` today across **browsers, Node, and Cloudflare Workers** (with Bun supported via Node compatibility initially), with drop-in API compatibility against upstream `effect@4.1.7` and measurably smaller web bundles.
2. **CoreScript compilation target.** Every source module in `@corescript/std` is authored strictly inside CoreScript's TypeScript subset—no `Proxy`, no `Reflect`, no `new Function` / `eval`, no `Object.setPrototypeOf`, no `arguments` inspection, and no value-level `any`—and ships verified TypeScript source alongside compiled JS. Its core runtime contracts align semantically with Proposal 0001 (the Swift-first Effect projection), so applications written against `@corescript/std` today transition to CoreScript's native compiler without rewriting business logic.

HTTP (`@corescript/std/http`, `http-api`, `rpc`), SQL (`@corescript/std/sql`, `@corescript/sql-*`), platform service packages (`@corescript/platform-*`), and CoreScript UI (`@corescript/ui*`) are explicitly deferred to follow-up proposals built on this foundation.

## Motivation

[VISION.md](../VISION.md) commits CoreScript to projecting Effect's API while owning its implementation (Principle 8). Depending directly on the upstream `effect` npm package leaves three problems unsolved, each backed by direct measurement of `effect@4.1.7` (commit `ddc5b589c6`):

### 1. Upstream's implementation cannot compile natively without fragile source rewrites

Auditing all 635 TypeScript files in `packages/effect/src/` of `effect@4.1.7` reveals extensive reliance on dynamic JavaScript constructs that CoreScript's strict subset refuses:

| Construct in `packages/effect/src/` (`effect@4.1.7`) | Occurrences | Files | CoreScript subset status |
| --- | ---: | ---: | --- |
| `dual` (runtime `arguments` dispatch) | 1,592 | 140 | Refused (`arguments` inspection) |
| `arguments` | 1,136 | 146 | Refused |
| `Object.create(...)` prototype assembly | 386 | 115 | Replaced by nominal ES classes |
| Dynamic `class ... extends call()` | 367 | 77 | Restricted to finite recognized factories |
| `Object.setPrototypeOf(...)` | 48 | 20 | Refused (post-declaration prototype mutation) |
| `new Proxy(...)` | 16 | 7 | Refused (Limit) |
| `Reflect.*` | 86 | 5 | Refused (Limit) |
| Value-level & type-level `any` (`: any`, `as any`, `<any>`) | 2,814 | 257 | Value-level `any` refused |
| `@ts-ignore` / `@ts-expect-error` / `@ts-nocheck` | 15 | 10 | Refused |

Compiling upstream directly requires patching its source text on every release (as `nativescript-compiler`'s 769-line regex rewriter demonstrates). Authoring `@corescript/std` inside the subset from the start keeps it compilable by construction under CoreScript's own checker.

### 2. Upstream's web bundle boundaries drag unused runtime machinery

Post-terser sourcemap attribution of `effect@4.1.7` (Rollup 4.68.8 + esbuild 0.28.2 + terser 5.51.4, gzip-9 and Brotli-11, every bundle executed and verified) exposes avoidable download weight on the web (Principle 6):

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
| `Schema` JIT (`SchemaJITCompiler`) | 90,108 B | 28.74 kB | 26.00 kB | Uses `new Function` (disallowed on Cloudflare Workers and CoreScript native targets) |

In addition, rotating-input benchmarks on Node 26 show that AOT-compiled `Schema` decoding achieves an **11.5x speedup** on valid nested structs (299.9 ns interpreted → 26.0 ns AOT), while runtime-toggled `withTracerEnabled(false)` actually *slows* `Effect.fn` slightly on Node (1,406 ns → 1,446 ns, 0.956x) compared to untraced internals (`Effect.fnUntraced`, 325 ns, 4.32x faster). A purpose-built projection can draw module boundaries so synchronous `Schema` consumers pay zero bytes for fibers and AST-free AOT makes bundles *smaller* as well as faster.

### 3. Adoption before the compiler is finished

Shipping `@corescript/std` and `@corescript/vitest` early lets teams and agents write web apps, servers, and shared domain logic in the exact CoreScript style immediately. Combined with Proposal 0001 on the Swift side, both halves of the `@corescript/*` programming model become usable in real products right away, de-risking the compiler and proving the API surface before code generation begins.

## Domain Grounding

### Pinned upstream oracle

- **Upstream version:** `effect@4.1.7` and `@effect/vitest@4.1.7` at commit `ddc5b589c6cb1e77b9e0ea6deaf8b9279b2d7050` (`Effect-TS/effect`).
- **Upstream test inventory for this proposal's covered surface:**
  - **190 runtime test files:** 134 root core module tests (`packages/effect/test/*.test.ts`), 55 schema tests (`packages/effect/test/schema/**/*.test.ts`, including `representation/`), and 1 testing-module test (`packages/effect/test/testing/`), plus `@effect/vitest` tests.
  - **70 type-level test files (`tstyche`):** 48 root core `.tst.ts` files (`packages/effect/typetest/*.tst.ts`) and 22 schema `.tst.ts` files (`packages/effect/typetest/schema/*.tst.ts`).
  - **Runnable doc examples:** All `import.meta.vitest` examples belonging to covered modules (out of 242 total files across `effect`).

### Alignment with `VISION.md` and Proposal 0001

- **Principles:** Directly advances Principle 1 (agent-first guides and mechanical verification), Principle 2 (pure TypeScript, no dialect), Principle 4 (explicit `Effect<A, E, R>` contracts), Principle 6 (native web bundle budgets and host-neutral WinterTC primitives), Principle 7 (library-first core), and Principle 8 (project the API, own the implementation).
- **Semantic intersection with Proposal 0001 (Swift-first Effect projection):** Both projections implement the same Effect 4 behavioral contract:
  - `Effect<A, E, R>` lazy, reusable descriptions of computations.
  - `Cause<E>` as a flat sequence of typed `Reason<E>` entries (`Fail<E>`, `Die`, `Interrupt`) with per-reason annotations—matching Effect 4's flat `reasons: ReadonlyArray<Reason<E>>` model rather than Effect 3's binary tree.
  - `Exit<A, E>` distinguishing `Success<A>` and `Failure<E>` (carrying `Cause<E>`).
  - Structured concurrency with parent-child fiber ownership, cooperative interruption, nested `uninterruptibleMask`, and LIFO `Scope` finalization that awaits asynchronous cleanup.
  - Typed `Context` service maps with `Service` keys, `Reference` default values, and `Layer` sharing via `MemoMap`.
  - Deterministic virtual time via `TestClock` and cooperative scheduler fairness.

## Repository, Packaging, and Runtime Targets

### Monorepo layout (`github:corescript/core-effect-ts`)

The implementation lives in a dedicated pnpm monorepo at `github:corescript/core-effect-ts`, managed with Changesets and published to npm under the `@corescript` scope:

```text
github:corescript/core-effect-ts
├── packages/
│   ├── std/            # @corescript/std (published)
│   └── vitest/         # @corescript/vitest (published)
├── tooling/
│   ├── oracle/         # Upstream effect@4.1.7 runtime, typetest, and api-diff harness (private)
│   ├── benchmarks/     # Bundle size (gzip + Brotli + attribution) & serial perf suite (private)
│   └── docgen/         # Type-checked JSDoc & LLMS.md agent guide generator (private)
├── examples/
│   ├── web-vite/       # Browser SPA smoke app (Vite)
│   ├── server-node/    # Node 26 server smoke app (node:http + @corescript/std)
│   └── worker-cf/      # Cloudflare Workers smoke app (fetch handler + ManagedRuntime)
├── .oxlintrc.jsonc     # CoreScript subset enforcement ruleset
├── tsconfig.base.json  # Strict TypeScript config (no any, exactOptionalPropertyTypes, etc.)
└── pnpm-workspace.yaml
```

### Package distribution contract

1. **Zero runtime dependencies:** `@corescript/std` has `dependencies: {}` and zero dependency on upstream `effect`. `@corescript/vitest` declares `peerDependencies` on `@corescript/std` and `vitest` (`>=5.0.0 <6.0.0`).
2. **Mirror Effect 4's package exports:** `@corescript/std` exports `.` (root barrel), `./*` (per-module subpaths such as `@corescript/std/Effect`, `@corescript/std/Schema`, `@corescript/std/Stream`), `./testing`, `./schema`, and `./package.json`. A bundler alias (`"effect": "@corescript/std"`) works for every covered module with one configuration line.
3. **Dual-delivery package contents (JS + subset-verified TS source):** Per [VISION.md](../VISION.md), shared-code dependencies compiled to native targets must ship verified TypeScript source rather than declaration files alone. Every published tarball of `@corescript/std` includes:
   - Compiled ESM JavaScript (`dist/esm/*.js`), `.d.ts` declarations, and source maps under standard `types` / `import` / `default` export conditions.
   - Clean, subset-checked TypeScript source (`src/*.ts`) exposed under a `"corescript"` export condition in `package.json`.
   - `"sideEffects": false` on `@corescript/std` so Rollup, Rolldown, esbuild, and Vite tree-shake aggressively without special bundler config.
4. **Shipped agent guide:** Each release of `@corescript/std` ships a generated `LLMS.md` (and per-topic `ai-docs/`) checked against the exact published version, teaching CoreScript's preferred function spellings (`Context.Service<Shape>("id")`, `Schema.Struct(...)`, `Effect.fn(...)`) while documenting upstream compatibility forms.
5. **Preserve Effect 4 `TypeId` string brands:** Runtime type-brand constants (`"~effect/Effect"`, `"~effect/Cause"`, `"~effect/Cause/Reason"`, `"~effect/Exit"`, `"~effect/Stream"`, `"~effect/Context/Service"`, etc.) match `effect@4.1.7` verbatim so upstream type tests, `is*` guards, and aliased third-party code interoperate cleanly. Two Effect runtimes must never run side-by-side in one application.

### Tier-1 JavaScript runtime targets

`@corescript/std` is strictly host-neutral and imports **zero `node:*` modules**. It targets three Tier-1 runtimes (with Bun supported via Node compatibility initially):

| Runtime | Supported version | Scheduling & platform invariants |
| --- | --- | --- |
| **Browsers** | Modern evergreen (Chromium, Safari, Firefox) | Cooperative macrotask yielding via `MessageChannel` (with `setTimeout(0)` fallback) so fibers never starve input/paint and avoid `setTimeout`'s 4 ms nested clamp. Strict tree-shaking and bundle budgets enforced. |
| **Node.js** | Node 26+ (LTS/current) | Uses standard `queueMicrotask` / `setTimeout` / `AbortSignal` / Web Crypto; unrefs or clears every timer on fiber completion and scope close so processes exit cleanly with no leaked handles. |
| **Cloudflare Workers** | `workerd` (latest compatibility date) | **Zero module-top-level I/O or timer creation** (no global `Date.now()`, `Math.random()`, `setTimeout`, or `MessageChannel` at import time; all scheduler dispatchers and clocks initialize lazily on first execution). Full per-request `ManagedRuntime` and `AbortSignal` teardown with zero cross-request state leaks. |

## Module Surface and Architecture

### Covered modules in `@corescript/std`

The initial scope is organized into six strict dependency layers. Lower layers must never import from higher layers—enforced mechanically in CI by a module-graph lint rule.

#### Layer 0 — Pure foundations and data structures (0 bytes of fiber runtime)

| Group | Modules | Notes |
| --- | --- | --- |
| Function & types | `Function`, `Pipeable`, `Types`, `HKT`, `Unify`, `UndefinedOr`, `Predicate`, `Equivalence`, `Order`, `Ordering`, `Combiner`, `Reducer`, `Filter`, `Brand`, `Newtype` | Subset-clean `dual` (see Compiler Contract below); zero `arguments` usage. |
| Equality & inspection | `Equal`, `Hash`, `Inspectable`, `Redactable`, `Redacted`, `Formatter` | Non-reflective `Formatter` (zero `Reflect.*`); lightweight `Inspectable` boundary so `Option`/`Result` stay small. `Equal.byReference` in Deviation Ledger. |
| Core ADTs & matching | `Option`, `Result`, `Data`, `Match` | Concrete ES classes for `Some`/`None`, `Success`/`Failure`, `Data.Class`/`Data.Error`/`Data.TaggedError`. `Data.taggedEnum` in Deviation Ledger. |
| Primitives & time | `Array`, `NonEmptyIterable`, `Iterable`, `Record`, `Struct`, `Tuple`, `String`, `Number`, `Boolean`, `BigInt`, `BigDecimal`, `Bytes`, `ByteSize`, `Duration`, `DateTime` | Pure value operations; zero fiber imports. |
| Collections | `Chunk`, `HashMap`, `HashSet`, `MutableRef`, `MutableList`, `MutableHashMap`, `MutableHashSet` | Immutable HAMT `HashMap`/`HashSet` and `Chunk` implemented as concrete classes with honest types. |

#### Layer 1 — Core Effect runtime, context, scopes, and layers

| Module | Scope & core behavior |
| --- | --- |
| `Cause` | Flat `reasons: ReadonlyArray<Reason<E>>` (`Fail<E>`, `Die`, `Interrupt`), per-reason `annotations`, `combine`, `hasFails`/`hasDies`/`hasInterrupts`, `findError`/`findDefect`, `pretty`, `squash`. |
| `Exit` | `Success<A>` and `Failure<E>` concrete classes implementing `Effectable`, `Equal`, `Hash`, `Pipeable`. |
| `Effectable` | Lightweight protocol allowing `Option`, `Result`, `Exit`, `Context.Service`, and `Context.Reference` to be yielded directly in `Effect.gen`. |
| `Context` | Immutable service map; `Context.Service` (function spelling + class-extends compatibility), `Context.Reference` (with default values), `Key`, fiber-cached keys, `make`/`get`/`getOption`/`add`/`merge`/`omit`/`pick`. Zero `Object.setPrototypeOf`. |
| `Scheduler` | `Scheduler` / `SchedulerDispatcher` interfaces, `MixedScheduler` (lazy browser/Node/Workers-safe macrotask yielding), `SyncScheduler`, `MaxOpsBeforeYield`, `PreventSchedulerYield`. |
| `Clock` & `Random` | Live `Clock` (`currentTimeMillis`, `currentTimeNanos`, `sleep`) and `Random` services as `Context.Reference` defaults, initialized lazily (Workers-safe). |
| `Fiber` & `Supervisor` | Cooperative trampoline fiber interpreter, `FiberId`, `await`, `join`, `interrupt`, `interruptAs`, `children`, `poll`, lazy observer/child allocation, optional `Supervisor` hooks. |
| `Scope` | `Scope` & `Closeable` with LIFO finalizer execution (`addFinalizer`, `addFinalizerExit`), awaited async cleanup, `fork`, `close`, `extend`, `use`, `provide`. |
| `Effect` | Full Effect 4.1.7 core combinators: constructors (`succeed`, `fail`, `die`, `sync`, `suspend`, `try`, `tryPromise`, `callback`, `promise`, `gen`, `fn`, `fnUntraced`, `fnUntracedEager`), composition (`map`, `flatMap`, `andThen`, `tap`, `as`, `zip`, `all`, `forEach`, `race`, `raceAll`, `timeout`, `retry`, `repeat`, `schedule`), error handling (`catch`, `catchTag`, `catchTags`, `catchIf`, `catchFilter`, `catchCause`, `catchDefect`, `mapError`, `orElse`, `result`, `option`, `exit`), resources (`acquireRelease`, `acquireUseRelease`, `addFinalizer`, `ensuring`, `onExit`, `onInterrupt`, `scoped`), interruption (`interrupt`, `uninterruptible`, `interruptible`, `uninterruptibleMask`, `disconnect`), concurrency (`forkChild`, `forkDetach`, `forkScoped`, `forkIn`, `yieldNow`, `sleep`), services (`provide`, `provideService`, `provideServiceEffect`, `updateService`), runners (`runSync`, `runSyncExit`, `runPromise`, `runPromiseExit`, `runFork`, `runCallback` with `AbortSignal`). |
| `Layer` | Composable dependency graphs with `MemoMap` sharing (`succeed`, `sync`, `effect`, `scoped`, `unwrap`, `provide`, `provideMerge`, `merge`, `mergeAll`, `fresh`, `memoize`, `build`, `buildWithMemoMap`, `catch`, `catchCause`, `retry`, `launch`). `Layer.mock` in Deviation Ledger. |
| `ManagedRuntime` & `Runtime` | Reusable application runtime owning a memoized `Layer` and shared `Scope` (`make`, `runSync`, `runPromise`, `runFork`, `runCallback`, `dispose`, `disposeEffect`). Ideal for per-request Workers and long-lived servers/SPAs. |
| Observability & config | `References`, `Logger`, `LogLevel`, `Console`, `Config`, `ConfigProvider`, `ErrorReporter`, `Tracer`, `Metric` (core service contracts + lightweight default/noop providers so user code and Effect internals compose without pulling heavy exporters). |

#### Layer 2 — Concurrency, coordination, scheduling, and caching

- **Mutable state:** `Ref`, `SynchronizedRef`, `SubscriptionRef`, `ScopedRef`
- **Coordination:** `Deferred`, `Latch`, `Semaphore`, `PartitionedSemaphore`
- **Queues & broadcast:** `Queue`, `PubSub`, `Take`
- **Fiber collections:** `FiberSet`, `FiberMap`, `FiberHandle`
- **Scheduling:** `Schedule`, `Cron`, `ExecutionPlan`
- **Caching, pooling, & batching:** `Pool`, `Resource`, `Cache`, `ScopedCache`, `RcRef`, `RcMap`, `LayerMap`, `LayerRef`, `Request`, `RequestResolver`

*(STM modules `TxRef`–`TxSubscriptionRef` are listed in [Open Questions](#open-questions) for a scope call: default lean is to defer them to a follow-up.)*

#### Layer 3 — Streaming

- `Pull`, `Channel`, `Sink`, `Stream` — full Effect 4.1.7 pull-based chunked streaming with backpressure, scoped resource cleanup, interruption propagation, concurrency combinators (`merge`, `flatMap` with concurrency, `broadcast`, `buffer`), scheduling (`debounce`, `throttle`, `schedule`, `retry`), and Web Streams interop (`Stream.fromReadableStream` / `Stream.toReadableStream`) for immediate Browser and Cloudflare Workers usability.

#### Layer 4 — Schema (Decoupled Sync Kernel + Effect Adapter + AST-Free AOT)

- **Core modules:** `Schema`, `SchemaAST`, `SchemaParser`, `SchemaIssue`, `SchemaGetter`, `SchemaTransformation`, `SchemaRepresentation`, `StandardSchema`, `JsonSchema`, plus `@corescript/std/schema` (`Model`, `VariantSchema`, `SchemaCompiler`, `SchemaAOTCompiler`).
- **Key architectural departure from upstream:**
  1. **Zero-fiber synchronous kernel:** `SchemaAST` nodes are plain immutable data classes with **no parser methods attached to AST prototypes**. Synchronous parsing (`Schema.decodeUnknownSync`, `Schema.encodeUnknownSync`, `Schema.decodeUnknownResult`, `Schema.is`, `Schema.asserts`, `SchemaParser.decodeUnknownSync`) runs on a standalone synchronous engine returning `Result<A, SchemaIssue>` directly—importing **zero bytes** from `Effect`, `Fiber`, `Context`, or `Scheduler`.
  2. **Additive Effect adapter:** Effectful schema operations (`Schema.decodeUnknownEffect`, `Schema.encodeUnknownEffect`, async checks, service-dependent transformations) live in a separate adapter module that imports the Effect runtime only when referenced by the consumer.
  3. **AST-free AOT codec emission:** `@corescript/std/schema` (`SchemaAOTCompiler`) supports generating **standalone typed decoder, guard, and encoder modules** that do not install into or retain `SchemaAST` roots at runtime, while still matching `SchemaIssue` error formatting and stripping excess properties identically to the interpreter. Upstream's `install(asts)` registry mode remains supported for dynamic/hybrid schemas, while static application schemas can compile AST-free.
  4. **No `SchemaJITCompiler` (`new Function`):** Runtime code generation via `new Function` violates CoreScript's subset and fails under strict CSP / Cloudflare Workers. Recorded in the Deviation Ledger; replaced by AOT compilation.
- **Property testing support:** `Arbitrary` (tree-shaken unless imported by tests or `@corescript/vitest`).

#### Layer 5 — Testing (`@corescript/std/testing` and `@corescript/vitest`)

- `@corescript/std/testing`: `TestClock` (deterministic virtual time with `adjust`, `setTime`, `withLive`, `layer`), `TestConsole`, `TestSchema`.
- `@corescript/vitest`: full drop-in projection of `@effect/vitest` (`it.effect`, `it.live`, `it.scoped`, `it.scopedLive`, `it.layer`, `it.prop`, `layer(...)`, and Vitest re-exports).

### Explicitly deferred to follow-up proposals

The following Effect 4 module families and packages are **out of scope** for Proposal 0002 and will be proposed separately once this foundation lands:

- Networking & APIs: `@corescript/std/http`, `http-api`, `rpc`, `socket`, `net`
- Persistence & databases: `@corescript/std/sql`, `@corescript/sql-*`, `persistence`, `eventlog`
- Platform service packages: `@corescript/platform-browser`, `platform-node`, `platform-bun`, `platform-cloudflare`, `platform-apple` (along with OS-specific `FileSystem`, `Path`, `Terminal`, `Stdio`, `PlatformError`, `process`)
- User interfaces & reactivity: `@corescript/ui`, `ui-dom`, `ui-ssr`, `ui-kit`, `ui-devtools`, `@corescript/std/reactivity` (Atoms)
- Distributed & specialized subpaths: `cluster`, `workflow`, `workers`, `ai`, `chat`, `cli`, `graphql`, `jose`, `protobuf`, `crypto`, `encoding`, `observability`, `devtools`, `@corescript/opentelemetry`

> **Note on immediate server/web apps before the HTTP/Platform proposals land:** Developers using `@corescript/std` immediately can wrap standard `fetch`, Cloudflare Workers `export default { fetch }`, Node's `node:http` / Hono / Remix handlers, and browser DOM events directly via `ManagedRuntime.make(AppLayer)`, `Effect.tryPromise`, `Effect.callback`, `Schema.decodeUnknownSync` / `StandardSchema`, and `Stream.fromReadableStream` / `toReadableStream`.

## CoreScript Subset Compliance and Compiler Contract

Because `@corescript/std` is both a TypeScript runtime library and a compilation target for CoreScript, its own source code obeys six mechanical invariants enforced in CI:

### 1. Concrete nominal ES classes (no `Object.setPrototypeOf` or `Object.create` prototype graphs)

All core runtime structures—`Effect` op nodes, `Cause`, `Reason` variants (`Fail`, `Die`, `Interrupt`), `Exit` (`Success`, `Failure`), `Option` (`Some`, `None`), `Result` (`Success`, `Failure`), `Context`, `Scope`, `Fiber`, `Layer`, `Stream`, `Chunk`, `SchemaAST` nodes—are declared as ordinary ES `class` definitions with explicitly typed `readonly` or initialized fields set in their constructors.

- Eliminates all 48 `Object.setPrototypeOf` sites and 386 `Object.create` sites found in upstream core.
- Gives V8 and JSC monomorphic hidden classes (faster field access, zero prototype-reassignment deopts).
- Maps 1-to-1 onto CoreScript's lowered form (classes / tagged enums in Swift, Kotlin, and C#).

### 2. Zero `arguments` inspection and compiler-recognizable `dual`

Upstream uses `Function.dual` with runtime `arguments` inspection across 140 files. `@corescript/std` replaces it with a two-part design that preserves 100% API compatibility:

1. **Public `Function.dual` (for user code and upstream parity):** Keeps Effect 4's exact overload signatures (`dual(arity, body)` and `dual(isDataFirst, body)`), implemented using typed rest parameters (`...args`) instead of the magic `arguments` object—preserving exact arity behavior even when an argument is explicitly `undefined`.
2. **Structured internal `dual` for `@corescript/std` exports:** Every dual library function in `@corescript/std` is declared using fixed-arity, statically typed constructors (`dual2(dataFirst, dataLast)`, `dual3(dataFirst, dataLast)`, `dual4(dataFirst, dataLast)`, `dualPred(isDataFirst, dataFirst, dataLast)`) that expose explicit typed function references rather than `body.apply(this, arguments)`.
   - **On JS/TS runtimes:** Both `Effect.map(eff, f)` and `pipe(eff, Effect.map(f))` execute with zero `arguments` deopt and full upstream parity.
   - **In the CoreScript compiler:** Direct calls to any `dual`-declared export resolve statically at compile time to either `dataFirst` or `dataLast` by call-site arity/types, emitting a direct monomorphic call with zero runtime dispatch. Higher-order uses where arity cannot be resolved statically are refused by the native compiler with a rewrite to an explicit arrow function `(x) => fn(x, arg)`.

### 3. Finite allowlist of nominal class factories (`Context.Service`, `Schema.TaggedError`, `Schema.Class`, `Data.TaggedError`)

Upstream's idioms include `class Foo extends Context.Service<Foo, Shape>()("Foo") {}` and `class CartNotFound extends Schema.TaggedError<CartNotFound>()("CartNotFound", { id: Schema.String }) {}`.

- `@corescript/std` supports **both** CoreScript's preferred function spelling (`const CartStore = Context.Service<CartStore>("shop/CartStore")`, `Schema.Struct(...)`) **and** upstream's class-extension spelling (`Context.Service<Self, Shape>()("id")`, `Schema.TaggedError`, `Schema.Class`, `Schema.TaggedClass`, `Data.TaggedError`, `Data.Error`, `Data.Class`).
- Every such factory is implemented by returning a clean concrete base `class` expression with static nominal metadata fields (`readonly _tag`, `readonly key`, `readonly fields`)—**never** by calling `Object.setPrototypeOf` on a function object.
- The set of compiler-recognized class factories is finite, explicitly listed in `@corescript/std`'s compiler contract manifest, and statically readable by CoreScript's front end as nominal type declarations.

### 4. Honest types: zero value-level `any`, zero checker-silencing comments

- **Value-level `any` is strictly forbidden** (0 occurrences of `: any`, `as any`, or `<any>` on runtime values, parameters, fields, or return types). Untrusted inputs enter as `unknown` and are narrowed through explicit type guards or `Schema`.
- **Zero `@ts-ignore`, `@ts-expect-error`, or `@ts-nocheck`** in `packages/std/src/**`.
- **Type-level wildcard `any` (explicitly bounded):** TypeScript's variance rules occasionally require `any` solely inside erased type-level conditional constraints (e.g., `export type Any = Effect<any, any, any>` for `Effect.Success<T>` / `Layer.Layer.Any`). Any such type-level wildcard is restricted strictly to `type` / `interface` declarations (never value positions), annotated with an explicit lint justification, and audited so no runtime value ever carries `any`.

### 5. Zero `Proxy`, zero `Reflect`, zero `eval` / `new Function` / `with`

Enforced by Oxlint across 100% of `packages/std/src/**`. Every upstream core site using `Proxy` or `Reflect` is either replaced cleanly (`Formatter`, `SchemaAST` prototype-key set) or explicitly recorded in the [Deviation Ledger](#upstream-compatibility-and-deviation-ledger).

### 6. Dual compilation relationship with [Proposal 0001](0001-swift-effect-projection.md) (`CoreEffect` / `CoreEffectRuntime`)

When CoreScript compiles shared TypeScript code to Swift, `@corescript/std` supports two complementary lowering paths by design:

1. **Direct subset compilation:** Pure combinators, data structures, user domain logic, and derived utilities in `@corescript/std/src` are valid CoreScript subset TypeScript and can compile directly through the CoreScript compiler.
2. **Runtime intrinsic binding to `CoreEffectRuntime`:** Core runtime primitives (`Effect` execution/trampoline, `Fiber`, `Scope`, `Context` lookup, `Layer` memoization, `Scheduler`, `Clock`, `TestClock`, `Ref`, `Deferred`, `Queue`, `PubSub`, `Schedule`) carry stable internal intrinsic annotations (or sidecar mapping metadata) aligned 1-to-1 with [Proposal 0001](0001-swift-effect-projection.md)'s `CoreEffectRuntime` (`github:corescript/core-effect-swift`). This lets the CoreScript compiler emit direct calls into the native Swift runtime instead of compiling a JS fiber trampoline to Swift—so hand-written Swift using `CoreEffect` and compiled TypeScript using `@corescript/std` share one fiber scheduler, one `Scope`/`Context` hierarchy, and one `Cause`/`Exit` representation.

## Bundle Size and Performance Design

### Architectural levers

1. **Decoupled synchronous `Schema` kernel:** Separate AST data structures from interpreters and route sync decoding (`decodeUnknownSync`, `decodeUnknownResult`, `is`, `asserts`) through a pure `Result<A, SchemaIssue>` engine with **zero Effect runtime imports**.
2. **AST-free AOT `Schema` codecs:** Emit self-contained typed validator/decoder/encoder functions that perform direct structural checks and emit identical `SchemaIssue` trees without importing `SchemaAST` or the interpreter.
3. **Lightweight `Equal` / `Hash` / `Inspectable`:** Keep full structural equality and hashing semantics while avoiding pinning heavy reflective formatting tables onto minimal `Option` and `Result` classes.
4. **Build-time observability separation:** Keep `Tracer`, `Supervisor`, and `Metric` hooks cleanly tree-shakeable when unused, and prefer untraced internal combinators under explicit span boundaries (`Effect.fn` at feature/request boundaries, `Effect.fnUntraced` in hot inner loops).
5. **Hard safety invariant ([VISION.md](../VISION.md)):** No size optimization or build profile may ever turn cancellation, finalizers, interruption masks, or schema validation into silent no-ops.

### Concrete size and speed budgets

Measured with the exact Rollup + esbuild + terser (gzip-9 and Brotli-11) pipeline established in the projection study, executing every bundled fixture and checking its stdout:

| Consumer fixture | `effect@4.1.7` gzip | `effect@4.1.7` Brotli | `@corescript/std` target (gzip) | Hard structural invariant |
| --- | ---: | ---: | ---: | --- |
| `Option` / `Result` utilities | 3.88 kB | 3.57 kB | ≤ 2.50 kB | 0 bytes of fiber runtime |
| `Effect.gen` + `map` + `runSync` | 8.28 kB | 7.60 kB | ≤ 6.50 kB | Tree-shakes unused async/concurrency |
| Async `sleep` + `promise` + `Effect.all` | 12.41 kB | 11.37 kB | ≤ 10.50 kB | Full interruption & structured concurrency |
| `Stream.range` → `map` → `filter` → `runFold` | 10.58 kB | 9.66 kB | ≤ 9.00 kB | Full chunked backpressure & scope cleanup |
| Service + `Layer.succeed` + `ManagedRuntime` | 12.00 kB | 11.00 kB | ≤ 10.00 kB | Full `MemoMap` sharing & `dispose` |
| `Schema.decodeUnknownSync` (interpreted) | 21.68 kB | 19.72 kB | ≤ 9.00 kB | **0 bytes of `FiberImpl` / `Effect` runtime** |
| `Schema.is` (type guard) | 20.82 kB | 18.98 kB | ≤ 7.00 kB | **0 bytes of `FiberImpl` / `Effect` runtime** |
| `Schema` AOT (AST-free generated codec) | 23.88 kB | 21.68 kB | **≤ 5.00 kB** (smaller than interpreted) | **0 bytes of `SchemaAST` and `FiberImpl`** |

Both gzip-9 and Brotli-11 are tracked in CI (since micro-optimizations can shrink gzip while inflating Brotli).

**Runtime performance gates (serial-repeat fresh-process benchmarks on Node 26 against `effect@4.1.7`):**

- Core runtime operations (`fork`/`join`, bounded `Queue`, `Pool`, `HashMap`, service + `Layer` request, `Effect.gen` loops): no regression > 5% on any path, targeting parity or improvement from monomorphic class shapes and elimination of `arguments`/`setPrototypeOf`.
- `Schema` AOT valid-input decoding on rotating 256-input nested records: ≥ 10x speedup over interpreted decoding (matching the 11.5x measured headroom), with invalid-input paths explicitly measured and visible (no hidden slowdowns).

## Upstream Compatibility and Deviation Ledger

Compatibility with pinned `effect@4.1.7` (`ddc5b589c6`) is the default for every covered module. Every intentional deviation is recorded below with its category (per [VISION.md](../VISION.md)) and mechanical rewrite:

| ID | Upstream API (`effect@4.1.7`) | Category | `@corescript/std` behavior & mechanical rewrite |
| --- | --- | --- | --- |
| `DEV-001` | `Data.taggedEnum<T>()` | Subset refusal (`Proxy` with type-only tags) | Refused in CoreScript subset (no runtime tag list exists without `Proxy`). Rewrite to `Schema.TaggedStruct` / `Schema.TaggedUnion`, `Data.tagged<T>("Tag")`, or explicit constructor map. *(See Open Question 2 on JS-only shim vs omission.)* |
| `DEV-002` | `Equal.byReference(obj)` | Subset refusal (`Proxy` wrapper) | Refused in CoreScript subset (`new Proxy(obj, {})`). Rewrite to `Equal.byReferenceUnsafe(obj)` (already in Effect 4, uses identity table without `Proxy`) or an explicit wrapper class. |
| `DEV-003` | `Layer.mock(service, partial)` | Subset refusal (`Proxy` + `Object.setPrototypeOf`) | Refused in CoreScript subset. Rewrite to explicit test double `Layer.succeed(Service, { ... })` with `Effect.die` for unimplemented methods. *(See Open Question 2 on JS-only `@corescript/std/testing` helper vs omission.)* |
| `DEV-004` | `effect/schema/SchemaJITCompiler` (`enable`) | Engine-only Limit (`new Function`) | Omitted. `new Function` cannot run on CoreScript native targets or Cloudflare Workers without `unsafe-eval`. Rewrite to `@corescript/std/schema` `SchemaAOTCompiler` (AST-free build-time codec generation). |
| `DEV-005` | Arbitrary dynamic `class X extends expr()` | Subset refusal | Only the finite allowlist of recognized `@corescript/std` factories (`Context.Service`, `Schema.TaggedError`, `Schema.Class`, `Schema.TaggedClass`, `Data.TaggedError`, `Data.Error`, `Data.Class`) is supported. |
| `DEV-006` | Higher-order `dual` values with unresolvable arity | Native compiler constraint | Works identically to upstream at runtime on JS targets (via rest parameters). On native compilation targets, passing a `dual` function as a value where call arity is not statically known is refused with rewrite `(a) => fn(a, b)`. |
| `DEV-007` | `Formatter` internal `Reflect.*` inspection | Subset refusal (`Reflect`) | Implemented with `Inspectable` protocol + `Object.keys` / `Object.getOwnPropertySymbols` instead of `Reflect.ownKeys`/`Reflect.get`/`Reflect.apply`. Matches upstream formatted output across all Effect/Cause/Exit/Data/Schema values. |

Any additional deviation discovered during implementation must be proposed, reviewed, and added to this ledger before tests for it may be skipped—never silently worked around.

## Verification and Acceptance Criteria

Proposal 0002 cannot move to `active-review` until every gate below passes in CI with zero weakened assertions:

1. **Upstream runtime oracle (3 runtimes):** Run all 190 covered upstream `effect@4.1.7` runtime test files (134 core + 55 schema + 1 testing) plus `@effect/vitest` tests against `@corescript/std` via module alias (`"effect"` → `"@corescript/std"`):
   - **Node 26:** 100% pass (excluding only explicitly ledgered `DEV-*` test cases, each tracked by named skip entry with ledger ID).
   - **Cloudflare Workers (`workerd` via `@cloudflare/vitest-pool-workers`):** Full core, concurrency, stream, and schema suites pass with zero global-scope I/O errors and zero dangling handles.
   - **Browser (headless Chromium via Vitest browser mode):** Full core, concurrency, stream, and schema suites pass, including cooperative yielding checks.
2. **Upstream type-level oracle (`tstyche`):** All 70 covered `.tst.ts` files (48 core + 22 schema) pass under TypeScript's strict checker against `@corescript/std` via module alias.
3. **API surface diff:** Automated export & signature comparison against pinned `effect@4.1.7` reports zero unledgered missing exports or incompatible signatures across all covered modules.
4. **Subset purity gate:** Strict `tsconfig` + Oxlint CoreScript subset ruleset passes with 0 errors across 100% of `packages/std/src/**` (0 `Proxy`, 0 `Reflect`, 0 `eval`/`new Function`/`with`, 0 `Object.setPrototypeOf`, 0 `arguments`, 0 value-level `any`, 0 `@ts-ignore`/`@ts-expect-error`, 0 `node:*` imports) and verifies layer-dependency direction (Layer 0 and Layer 4 sync kernel have zero imports from Layer 1+).
5. **Bundle size & attribution gate:** Automated Rollup + esbuild + terser measurement checks every fixture's runtime stdout, asserts all gzip-9 and Brotli-11 budgets above, and verifies post-terser sourcemap attribution shows **0 bytes of `FiberImpl`** in sync `Schema` fixtures and **0 bytes of `SchemaAST`** in AST-free AOT fixtures.
6. **Serial performance gate:** Reproducible fresh-process serial-repeat benchmarks against pinned `effect@4.1.7` on Node 26 meet the regression and AOT speedup gates (both valid and invalid schema paths reported).
7. **Runnable docs & agent guide:** All JSDoc `import.meta.vitest` examples and `LLMS.md` examples type-check and pass under Vitest.
8. **Three real-consumer smoke apps:** Working, tested example apps in `examples/`—a Vite browser SPA, a Node 26 HTTP server, and a Cloudflare Worker—exercising `Effect.gen`, `Context.Service`, `Layer`, `ManagedRuntime`, `Schema` (interpreted + AOT), `Stream`, structured concurrency, and `@corescript/vitest`.

## Phased Implementation Plan

The implementing agent executes inside `github:corescript/core-effect-ts` in seven verifiable milestones:

1. **Milestone 1 — Repo, tooling, and oracles:** Bootstrap `github:corescript/core-effect-ts` (pnpm, Changesets, strict `tsconfig`, Oxlint subset ruleset), wire up `tooling/oracle` pinned to `effect@4.1.7` (`ddc5b589c6`) for Vitest (Node + Chromium + `workerd`), `tstyche`, API diff, and `tooling/benchmarks` for gzip/Brotli attribution and serial perf.
2. **Milestone 2 — Layer 0 (Pure foundations):** Implement `Function` (subset-clean `dual`), `Pipeable`, `Types`, `HKT`, `Predicate`, `Order`, `Equivalence`, `Equal`, `Hash`, `Inspectable`, `Formatter`, `Option`, `Result`, `Data`, `Match`, primitives, collections (`Chunk`, `HashMap`, `HashSet`, `Mutable*`), `Duration`, and `DateTime`. Pass upstream Layer 0 runtime + type tests and hit the `option-result` bundle budget.
3. **Milestone 3 — Layer 1 (Fiber runtime, Context, Scope, Layer, ManagedRuntime):** Implement concrete-class `Cause`, `Exit`, `Effectable`, `Context`, `Scheduler` (Browser/Node/Workers-safe lazy init), `Clock`, `Random`, `Fiber` trampoline, `Scope`, `Effect`, `Layer` (`MemoMap`), `ManagedRuntime`, and core `Config`/`Logger`/`Console`/`Tracer`/`Metric` contracts. Pass upstream Layer 1 runtime + type tests and hit `core-sync`, `core-async`, and `layer-managed-runtime` bundle budgets.
4. **Milestone 4 — Layer 2 & Layer 5 (Concurrency, Scheduling, Caching, Testing):** Implement `Ref`, `SynchronizedRef`, `SubscriptionRef`, `ScopedRef`, `Deferred`, `Latch`, `Semaphore`, `PartitionedSemaphore`, `Queue`, `PubSub`, `Take`, `FiberSet`, `FiberMap`, `FiberHandle`, `Schedule`, `Cron`, `ExecutionPlan`, `Pool`, `Resource`, `Cache`, `ScopedCache`, `RcRef`, `RcMap`, `LayerMap`, `LayerRef`, `Request`, `RequestResolver`, `@corescript/std/testing` (`TestClock`, `TestConsole`, `TestSchema`), and `@corescript/vitest`.
5. **Milestone 5 — Layer 3 (Streaming):** Implement `Pull`, `Channel`, `Sink`, `Stream` (including Web `ReadableStream` interop). Pass upstream Stream/Sink/Channel tests and hit the `stream-fold` bundle budget.
6. **Milestone 6 — Layer 4 (Decoupled Schema & AST-free AOT):** Implement data-only `SchemaAST`, zero-fiber sync `SchemaParser` + `SchemaIssue` + `Schema`, additive Effect adapter, `SchemaTransformation`, `SchemaRepresentation`, `StandardSchema`, `JsonSchema`, `Arbitrary`, and AST-free `SchemaAOTCompiler`. Pass upstream Schema runtime + type tests and hit `schema-decode-sync`, `schema-is`, and `schema-aot` size and speed budgets.
7. **Milestone 7 — Cross-runtime verification, docs, and smoke apps:** Green CI across Node 26, Chromium, and `workerd`; generate and verify `LLMS.md` agent guide; build and test `examples/web-vite`, `examples/server-node`, and `examples/worker-cf`.

## Alternatives Considered

### Re-exporting upstream `effect` with build-time patches

Wrapping `effect@4.1.7` and patching dynamic patterns during compilation avoids reimplementing the runtime, but directly violates [VISION.md](../VISION.md)'s non-goal ("Neither is the `effect` package at run time"): it keeps regex/AST patch debt on every upstream release, cannot decouple `Schema` from the 19.5 kB fiber runtime without forking `SchemaAST`, and cannot enforce CoreScript subset purity by construction.

### Designing a brand-new, smaller TypeScript Effect API

Dropping Effect 4's API for a bespoke minimal API could shave a few additional kilobytes, but sacrifices Effect 4's 190+ core runtime tests, 70+ type tests, bundler-alias compatibility, and the massive training corpus agents already know (Principles 1 and 8). Per the projection study's gate, API changes are only justified after a compatible projection is measured and remaining cost is proven to come from a required public behavior.

### Including HTTP, SQL, Platforms, and CoreScript UI in Proposal 0002

Specifying the entire full-stack surface in one proposal would delay landing the core foundation and entangle core fiber/schema semantics with platform-specific HTTP/DB/UI host contracts. Keeping Proposal 0002 tightly scoped to `@corescript/std` core and `@corescript/vitest` mirrors the layered roadmap, allows immediate verification against Effect 4's core oracle, and gives follow-up proposals (HTTP/Platforms, SQL, CoreScript UI) a rock-solid, already-shipped base.

## Open Questions

Please weigh in on these decisions during review before approving Proposal 0002 to `awaiting-implementation`:

1. **Software Transactional Memory (`Tx*` modules):** Effect 4 includes 11 STM modules (`TxRef`, `TxChunk`, `TxDeferred`, `TxHashMap`, `TxHashSet`, `TxPriorityQueue`, `TxPubSub`, `TxQueue`, `TxReentrantLock`, `TxSemaphore`, `TxSubscriptionRef`). Should we **defer `Tx*` to a follow-up proposal** (recommended, keeping Proposal 0002 focused on the primitives needed for web apps and servers) or include them in Layer 2?
2. **Proxy-based upstream conveniences (`Data.taggedEnum`, `Equal.byReference`, `Layer.mock`):** Should `@corescript/std` **omit them outright** so every exported API is 100% subset-clean everywhere (recommended), or ship them behind a clearly marked JS-only compatibility escape hatch (e.g., `Layer.mock` in `@corescript/std/testing`) that the native compiler refuses?
3. **AST-free `Schema` AOT delivery:** Should Proposal 0002 stop at the programmatic `SchemaAOTCompiler` API (generating standalone `.ts`/`.js` codec modules at build time, recommended), or also specify a Vite/Rolldown bundler plugin in this proposal?
4. **Shared cross-runtime conformance vectors with [CS-0001](0001-swift-effect-projection.md):** Both `github:corescript/core-effect-swift` and `github:corescript/core-effect-ts` pin `effect@4.1.7` (`ddc5b589c6`). Should we define a shared JSON/YAML differential test-vector pack (covering `Cause` reasons, interruption/masking order, LIFO `Scope` cleanup, `Layer` `MemoMap` sharing, and `TestClock` scheduling) that both repos execute in CI, or rely solely on each repo running upstream `effect@4.1.7`'s own tests independently?
