---
id: proposal.0001
title: Swift-First Effect Projection
authors: [Mark Malstrom]
status: active-review
pull-request: "https://github.com/corescript/evolution/pull/5"
supersedes: []
---

# CS-0001: Swift-First Effect Projection

* **Proposal:** CS-0001 (`proposal.0001`)
* **Author(s):** Mark Malstrom
* **Status:** Active Review
* **Repository:** `github:corescript/core-effect-swift`
* **Target:** Swift 6.4+ (`swift-tools-version: 6.4`; macOS, iOS, tvOS, visionOS, watchOS, Linux)
* **Pinned Upstream Specification:** `effect@4.1.7` (commit `ddc5b589c6cb1e77b9e0ea6deaf8b9279b2d7050`, `Effect-TS/effect`)
* **Companion & Sibling Projections:**
  * [Proposal 0002: TypeScript-First Effect Projection](0002-typescript-effect-projection.md) (`github:corescript/core-effect-ts`) — JS/TS runtime and CoreScript `@corescript/std` contract.
  * [Rust-First Effect Projection](https://github.com/corescript/core-effect-rs/blob/main/proposals/0001-rust-effect-projection.md) (`github:corescript/core-effect-rs`) — Rust 2024 / Tokio projection (`core_effect` facade over `effect_rt`, `effect_std`, `effect_macros`, `effect_testing`), governed independently in its own repository because CoreScript does not currently plan to target Rust.
* **Implementation:** [corescript/core-effect-swift#1](https://github.com/corescript/core-effect-swift/pull/1)

## Introduction

This proposal specifies a **Swift-first projection of Effect 4** (developed in `github:corescript/core-effect-swift`) that serves two roles from a single runtime implementation, following classic Apple framework naming (`Core*` for the low-level runtime, plain identifier for the high-level Swift API):

1. **A first-class Swift library (`Effect`)** for writing native Apple applications today—before the CoreScript compiler exists—using idiomatic Swift API design alongside Effect's architecture (`Effect<Success, Failure, Requirements>`, `ScopedEffect`, `Effectful`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `ManagedRuntime`, structured concurrency, and deterministic `TestClock` testing).
2. **The Swift runtime side of `@corescript/std` (`CoreEffect`)**, exposing the low-level erased runtime layer that CoreScript's Swift backend compiles TypeScript `Effect` code directly against.

Writing Swift applications against `Effect` now lets us validate the architecture on real products and makes migrating those applications to CoreScript mechanical, because the architecture, service boundaries, typed failures, statically checked requirements, resource lifetimes, and runtime semantics are already identical.

### Relationship to `VISION.md` and Sibling Projections

This proposal follows Principles 3–8 of [VISION.md](../VISION.md) and introduces two deliberate refinements to the initial sketch there:

1. **Native Swift ownership of `@corescript/std`'s Effect core.** `VISION.md` sketched `@corescript/std` as TypeScript compiled to Swift by the CoreScript compiler. Instead, this proposal owns the Swift implementation of the Effect core natively in Swift (`github:corescript/core-effect-swift`), while [Proposal 0002](0002-typescript-effect-projection.md) (`github:corescript/core-effect-ts`) owns the TypeScript/JavaScript projection and compiler intrinsic manifest (`corescript-intrinsics.json`) for web and server targets. Alongside them, `github:corescript/core-effect-rs` applies the exact same two-layer architecture (`effect_rt` + `effect_std` / `effect_macros` / `effect_testing`, distributed via `core_effect`) to Rust and Tokio; because CoreScript does not currently plan to target Rust, `core-effect-rs` is governed independently in its own repository while staying semantically aligned. All three projections pin the same upstream `effect@4.1.7` oracle (`ddc5b589c6cb1e77b9e0ea6deaf8b9279b2d7050`) and share cross-runtime behavioral parity. This simplifies the compiler, eliminates translating Effect's own runtime machinery through TypeScript, and makes the architecture consistent across Swift, TypeScript, and Rust today.
2. **Fibers built directly on Swift Structured Concurrency.** Rather than building a custom bytecode/interpreter fiber loop in Swift, fibers run directly on Swift Concurrency (`Task`, `TaskGroup`, `TaskLocal`, and custom `SerialExecutor` / `TaskExecutor`), paired with a synchronous stack-safe trampoline for pure steps and Swift macros (`#effect` / `#yield` / `@EffectFn`) that lower sequential code without Swift `async` suspension overhead. CoreScript's single-threaded JavaScript execution order is preserved by running compiled CoreScript domains on a deterministic FIFO `SerialExecutor` / `TaskExecutor`.

### Scope

This proposal covers the **Effect 4 core foundation**:

* Core execution & errors: `Effect<Success, Failure, Requirements>`, `ScopedEffect<Success, Failure, Requirements>`, `Effectful`, `Cause`, `Exit`, `Fiber`, `Scope`, `Runtime`, `ManagedRuntime`
* Dependency injection & ambient state: `Context`, `ServiceKey`, `ServiceWitness`, `ReferenceKey`, `Layer<Out, Failure, In>`
* Time, scheduling & observability: `Clock`, `Scheduler`, `Random`, `Logger`, `Schedule`
* Concurrency primitives: `Ref`, `SynchronizedRef`, `Deferred`, `Queue`, `PubSub`, `Semaphore`, `Latch`, `FiberSet`, `FiberMap`, `FiberHandle`
* Authoring & requirement macros: `#effect`, `#scoped`, `#scopedEffect`, `#yield`, `#mergeLayers`, `#provide`, `#provideService`, `@EffectFn`, `@Service`, `@Layer`
* Testing utilities (`EffectTesting`): `TestClock`, `TestExecutor`, `TestRandom`, `TestLogger`

Higher-level libraries—`Stream`/`Sink`, `Schema`, `HTTP`, `SQL`, platform service layers, and CoreScript UI (`Program` and SwiftUI/UIKit/AppKit hosts)—are explicitly left to follow-up proposals built on top of this foundation.

---

## Motivation

Consider the `loadCart` example from [VISION.md](../VISION.md):

```ts
import { Context, Effect, Schema } from "@corescript/std";

export interface Cart {
  readonly id: string;
}

export class StoreError extends Schema.TaggedError<StoreError>()("StoreError", {}) {}

export class CartNotFound extends Schema.TaggedError<CartNotFound>()("CartNotFound", {
  id: Schema.String,
}) {}

export interface CartStore {
  find(id: string): Effect.Effect<Cart | undefined, StoreError>;
}

export const CartStore = Context.Service<CartStore>("shop/CartStore");

export const loadCart = Effect.fn("loadCart")(function* (id: string) {
  const store = yield* CartStore;
  const cart = yield* store.find(id);
  if (cart === undefined) return yield* new CartNotFound({ id });
  return cart;
});
```

With this proposal, the same feature written by hand in Swift uses idiomatic Swift protocols and preserves **all three channels**—`Success`, `Failure`, and `Requirements`—checked statically by the Swift 6.4 compiler:

```swift
import Effect

public struct Cart: Sendable, Equatable {
  public let id: String
}

public enum LoadCartError: Error, Sendable, Equatable {
  case store(StoreError)
  case notFound(id: String)
}

@Service("shop/CartStore")
public protocol CartStore: Sendable {
  func find(id: String) -> Effect<Cart?, StoreError, NoRequirements>
}

@EffectFn
public func loadCart(id: String) -> Effect<Cart, LoadCartError, any ProvidesCartStore> {
  let store = #yield(CartStore.self)
  let cart = #yield(store.find(id: id).mapError(LoadCartError.store))
  guard let cart else {
    throw LoadCartError.notFound(id: id)
  }
  return cart
}
```

Bare `@EffectFn` automatically derives its span identifier from the enclosing module, type (if any), and function name (e.g., `CartFeature::loadCart`), removing redundant string literals; an explicit string override (`@EffectFn("loadCart")`) remains available when exact telemetry or TypeScript span parity is needed. Likewise, bare `@Service` derives a default service ID in the same style (`"CartFeature::CartStore"`), while `@Service("shop/CartStore")` pins an explicit cross-language ID for CoreScript interop.

Or written inline as an expression using `#effect` and `#yield`:

```swift
let loadCart: @Sendable (String) -> Effect<Cart, LoadCartError, any ProvidesCartStore> = { id in
  #effect("loadCart") {
    let store = #yield(CartStore.self)
    let cart = #yield(store.find(id: id).mapError(LoadCartError.store))
    guard let cart else {
      throw LoadCartError.notFound(id: id)
    }
    return cart
  }
}
```

Trying to run `loadCart(id: "42")` with `Effect.run` without providing a `CartStore` **does not compile**. Concrete implementations simply conform to `CartStore` and construct a `Layer` directly, yielding `Effect<Cart, LoadCartError, NoRequirements>`, which does compile and run:

```swift
public struct SQLiteCartStore: CartStore {
  public func find(id: String) -> Effect<Cart?, StoreError, NoRequirements> { ... }
}

let runnable: Effect<Cart, LoadCartError, NoRequirements> = loadCart(id: "42")
  .providing(SQLiteCartStore().asLayer())

let cart = try await Effect.run(runnable)
```

Meanwhile, when CoreScript later compiles the TypeScript version of `loadCart` to Swift, TypeScript has already checked `Failure` and `Requirements`, so the compiler targets the low-level `CoreEffect` module directly using a compiled `Generator` state machine:

```swift
import CoreEffect

func loadCart(_ id: String) -> Effect {
  Effect.fn("loadCart") {
    Effect.gen { loadCart_Generator(id: id) }
  }
}
```

Because a module almost never imports both `CoreEffect` and `Effect` together (except inside `Effect`'s own implementation and explicit interop boundaries), CoreScript-compiled code spells the erased runtime type simply as `Effect`. When both modules are imported in the same file, Swift 6.4's module selector syntax (`CoreEffect::Effect` vs. `Effect::Effect`) disambiguates them cleanly.

Both the hand-written Swift `loadCart` and the CoreScript-compiled `loadCart` run on the exact same fiber runtime, share the exact same `Context` map and `Layer` `MemoMap`, respect the exact same `Scope` finalizers and interruption masks, and compose freely across module boundaries.

---

## Package & Module Architecture

The implementation lives in `github:corescript/core-effect-swift` as a single Swift Package (`core-effect-swift`, `swift-tools-version: 6.4`), compiled in Swift 6 language mode with strict concurrency checking enabled across all targets. The repository names remain `github:corescript/core-effect-swift`, `github:corescript/core-effect-ts`, and `github:corescript/core-effect-rs`, while the Swift modules follow Apple's `Core*` (low-level compile target) vs. plain (high-level Swift API) naming convention.

### Repository & Module Layout

```text
github:corescript/core-effect-swift
├── AGENTS.md                # Repository conventions & Workbench preview contract
├── Package.swift
├── Sources/
│   ├── CoreEffect/          # Low-level erased runtime & CoreScript compiler target
│   ├── Effect/              # High-level typed Swift API (Effect<Success, Failure, Requirements>)
│   ├── EffectMacros/        # SwiftSyntax 604 compiler plugin (#effect, #yield, @Service, @Layer, etc.)
│   └── EffectTesting/       # TestClock, TestExecutor, TestRandom, TestLogger, Swift Testing helpers
├── Examples/
│   └── CartDemo/            # Runnable example program (Workbench preview for API evaluation)
├── Tests/
│   ├── CoreEffectTests/
│   ├── EffectTests/         # Ported Effect 4.1.7 oracle suite
│   ├── EffectMacrosTests/   # Macro expansion, control-flow, & negative diagnostic tests
│   └── EffectStressTests/   # TSan & concurrency stress tests
└── Benchmarks/              # Microbenchmarks (#effect CPS vs CoreEffect::Generator vs Swift async)
```

```text
                ┌─────────────────────┐
                │    EffectMacros     │  (CompilerPlugin: swift-syntax 604.0.0+)
                └──────────┬──────────┘
                           │
┌───────────────────┐      ▼      ┌───────────────────┐
│    CoreEffect     │◄────────────┤      Effect       │  (High-level typed Swift API)
└───────────────────┘             └─────────┬─────────┘
        ▲                                   │
        │                                   ▼
        │                         ┌───────────────────┐
        └─────────────────────────┤   EffectTesting   │  (TestClock, TestExecutor, etc.)
                                  └───────────────────┘
```

| Target | Kind | Audience | Responsibility |
| --- | --- | --- | --- |
| `CoreEffect` | Library | CoreScript compiler & runtime internals | Erased `Effect`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `MemoMap`, fiber execution engine on Swift Concurrency, `Generator` protocol, `FIFOExecutor`, `actor Worker`. |
| `Effect` | Library | Hand-written Swift applications | Strongly typed `Effect<Success, Failure, Requirements>`, `ScopedEffect<Success, Failure, Requirements>`, `Effectful`, `Cause<Failure>`, `Exit<Success, Failure>`, `Fiber<Success, Failure>`, `Scope`, `Context`, `ServiceKey`, `ServiceWitness`, `ReferenceKey`, `Layer<Out, Failure, In>`, `ManagedRuntime<Out, LayerFailure>`, `Schedule`, concurrency primitives (`Ref`, `Deferred`, `Queue`, `PubSub`, `Semaphore`, `Latch`, `FiberSet`/`Map`/`Handle`), and Swift interop. Re-exports macro declarations from `EffectMacros`. |
| `EffectMacros` | CompilerPlugin | Compile-time expansion | Implements `#effect`, `#scoped`, `#scopedEffect`, `#yield`, `#mergeLayers`, `#provide`, `#provideService`, `@EffectFn`, `@Service`, and `@Layer` using `swift-syntax`. |
| `EffectTesting` | Library | Unit & integration tests | `TestClock`, `TestExecutor`, `TestRandom`, `TestLogger`, and Swift Testing (`Testing`) helpers. (If CoreScript later needs a low-level compile-target testing harness, it can be introduced as `CoreEffectTesting`.) |
| `CartDemo` (`Examples/CartDemo`) | Executable | Workbench preview & human API evaluation | Runnable example program written strictly against the public `Effect` API, executed via `swift run CartDemo` as the end-of-implementation Workbench preview. |

### Two-Layer Contract & Zero Duplication

Every runtime semantic—fiber lifecycle, interruption masks, `Scope` LIFO finalizers, `Context` inheritance, `Layer` `MemoMap` sharing, `Clock` sleep scheduling, `Queue` backpressure, `Deferred` completion, `PubSub` fan-out—lives **once** in `CoreEffect`.

The `Effect` module is a zero-duplication, type-safe projection over `CoreEffect`:

* `Effect::Effect<Success, Failure, Requirements>` wraps a `CoreEffect::Effect` (`@usableFromInline let raw: CoreEffect::Effect`). `Requirements` is purely a compile-time phantom type parameter with **zero runtime storage cost**.
* `ScopedEffect<Success, Failure, Requirements>` wraps `CoreEffect::Effect`.
* `Effect::Cause<Failure>` projects `CoreEffect::Cause` with typed `.failure(Failure)` extraction.
* `Effect::Exit<Success, Failure>` projects `CoreEffect::Exit`.
* `Effect::Fiber<Success, Failure>` wraps `CoreEffect::Fiber`.
* `Effect::Layer<Out, Failure, In>` wraps `CoreEffect::Layer` (`Out` and `In` are compile-time phantom witnesses with zero runtime overhead).

#### Interop Between Layers

Hand-written Swift and CoreScript-compiled Swift compose directly using Swift 6.4 module selectors (`CoreEffect::` / `Effect::`) at explicit boundary files:

```swift
import CoreEffect
import Effect

// Typed Swift -> Erased CoreScript target
let raw: CoreEffect::Effect = typedEffect.eraseToCoreEffect()

// Erased CoreScript target -> Typed Swift (explicit boundary assertion)
let typedAny: Effect::Effect<Cart, any Error, NoRequirements> = Effect::Effect(
  erased: raw,
  as: Cart.self
)
let typedExact: Effect::Effect<Cart, CartError, any ProvidesCartStore> = Effect::Effect(
  erased: raw,
  as: Cart.self,
  failure: CartError.self,
  requiring: (any ProvidesCartStore).self
)
```

If an erased `CoreEffect::Effect` produces a value or failure whose runtime type does not match the asserted Swift type at an `Effect(erased:...)` boundary, the mismatch becomes a **`Cause.defect`** (`CoreEffect::TypeMismatchDefect`), never undefined behavior and never a silently swallowed error.

### Swift 6 Concurrency & Sendability Across the Two Layers

The two layers have different isolation guarantees that coexist cleanly under Swift 6 strict concurrency:

* **`CoreEffect` (CoreScript compile target):** Compiled TypeScript values (JS objects, arrays with reference identity, `Generator` state machines) are mutable reference types confined to a single isolation domain (the main actor or a single `CoreEffect::Worker` actor, as specified in `VISION.md`). `CoreEffect` carries values through an internal `Box` wrapper (`@unchecked Sendable` only when confined to a single-threaded `SerialExecutor` domain). Cross-domain transfer between workers requires an explicit `Sendable` / serialized boundary.
* **`Effect` (Hand-written Swift):** All public types that cross concurrency boundaries (`Effect`, `ScopedEffect`, `Effectful`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `ManagedRuntime`, `Ref`, `Deferred`, `Queue`, `PubSub`, `Semaphore`, `Latch`, `Schedule`) enforce Swift 6 `Sendable` statically. `Failure` conforms to `Error` (which inherits `Sendable` in Swift 6), and `Success` is required to be `Sendable` on concurrent/shared-state boundaries (`fork*`, `Effect.all`, `Deferred`, `Queue`, `PubSub`, `Ref`, `ManagedRuntime.run`).

---

## Execution Model on Swift Structured Concurrency

This projection builds fibers **directly on Swift Structured Concurrency** (`Task`, `TaskGroup`, `TaskLocal`, `SerialExecutor`, `TaskExecutor`) without a custom bytecode interpreter loop, while preserving 100% of Effect 4's observable semantics.

### 1. Lazy Values + Synchronous Trampoline Inside a Swift `Task`

An `Effect` is an **immutable, lazy description** of a computation. Constructing or transforming an `Effect` never starts a `Task` and performs no side effects.

When a `Runtime` runs an `Effect`, it starts a **Fiber**, backed by a Swift `Task`:

* **Synchronous fast path (zero `async` suspension overhead):** Pure and synchronous steps (`succeed`, `fail`, `die`, `sync`, `suspend`, `flatMap`, `map`, `catch`, `service`, `reference`, `#effect` CPS continuations, and `CoreEffect::Generator` state-machine steps) execute **synchronously in a stack-safe trampoline loop** inside the fiber's `Task` without allocating Swift `async` continuations or yielding to the executor.
  * The trampoline maintains an explicit continuation stack (`ContStack`: `.flatMap`, `.foldCause`, `.ensuring`, `.restoreInterruptibility`, `.restoreContext`) on the fiber's execution frame, giving `O(1)` call-stack depth even for 1,000,000 chained `flatMap`s or loop iterations.
  * A configurable `maxOpsBeforeYield` budget (`References.MaxOpsBeforeYield`, default `2048` matching Effect 4) triggers `await Task.yield()` only after sustained synchronous work so tight loops remain cooperative and interruptible.
* **Asynchronous suspension boundaries:** Operations that genuinely wait (`Effect.async`, `Effect.callback`, `Clock.sleep`, `Deferred.awaitValue`, `Queue.take`/`offer` when blocked, `Fiber.awaitExit`/`join`, `Semaphore.take`, `Latch.wait`, `Effect.yield`) suspend the fiber's Swift `Task` natively using Swift Concurrency (`withCheckedContinuation`, `Task.sleep`, `Task.yield`).

### 2. Fiber State & `@TaskLocal` Propagation

Each running fiber owns a heap-allocated `FiberState` (thread-safe via `Synchronization.Mutex` for cross-fiber status/interruption/children mutations):

```swift
final class FiberState: Sendable {
  let id: Int                               // Monotonic fiber ID (Effect 4 numeric FiberId)
  let executor: (any TaskExecutor)?         // Executor preference inherited by child fibers
  // Fiber-confined sequential state (mutated only by the fiber's own trampoline):
  //   currentContext: CoreEffect::Context
  //   interruptibleDepth: Int (0 = interruptible, >0 = uninterruptible)
  // Mutex-protected cross-fiber state:
  //   status: .running | .completed(CoreEffect::Exit)
  //   pendingInterruptors: [Int?]           // nil = external Swift Task cancellation
  //   activeSuspensionCancel: (@Sendable () -> Void)?
  //   children: [ObjectIdentifier: CoreEffect::Fiber]
  //   waiters: [CheckedContinuation<CoreEffect::Exit, Never>]
}
```

The active fiber is bound to `@TaskLocal static var current: FiberState?` for the lifetime of the fiber's Swift `Task`. Immutable `CoreEffect::Context` snapshots (including all `ReferenceKey` values and `MemoMap`) are inherited automatically when forking child fibers.

### 3. Interruption Model vs. Swift `Task.cancel()`

In Swift, `Task.cancel()` immediately marks a `Task` cancelled and causes subsequent `Task.sleep` or `URLSession` calls—even inside cleanup code—to throw `CancellationError`. In Effect, uninterruptible regions and finalizers (`ensuring`, `acquireRelease` release, `Scope.close`) **must run to completion**—including async cleanup—before the fiber exits with `Cause.interrupt`.

We bridge Swift Concurrency to Effect 4's exact interruption contract as follows:

1. **Fiber-owned interruption state, not raw `Task.isCancelled`.**
   * Calling `fiber.interrupt(by: callerFiberID)` acquires `FiberState`'s `Mutex`, appends `callerFiberID` to `pendingInterruptors`, and checks `interruptibleDepth`:
     * **If interruptible (`== 0`):** Invokes `activeSuspensionCancel?()` immediately if suspended at an interruptible async boundary; if running synchronously in the trampoline, the trampoline observes the flag on the next step and begins unwinding.
     * **If uninterruptible (`> 0`):** Records the pending interrupt without cancelling the active suspension. As soon as the fiber exits the uninterruptible region (or enters a `restore` callback inside `uninterruptibleMask`), the pending interrupt is delivered.
2. **Per-suspension cancellation for `Effect.async` and `Effect.callback`.**
   * An interruptible `Effect.async` runs its Swift `async` closure inside a scoped child `Task` whose cancellation handle is registered as `activeSuspensionCancel`.
   * Interrupting the fiber cancels **only that child `Task`**, NOT the fiber's own Swift `Task`.
   * When the fiber unwinds into uninterruptible finalizers (`ensuring`, `Scope.close`), the fiber's own Swift `Task` remains uncancelled, so async finalizers (e.g., flushing a socket or closing a database connection) run cleanly to completion.
3. **External Swift cancellation bridge (SwiftUI `.task`, parent `TaskGroup`).**
   * At the Swift interop boundary (`runtime.run(effect)`), the caller awaits the fiber inside `withTaskCancellationHandler`:
     ```swift
     try await withTaskCancellationHandler {
       await fiber.awaitExit()
     } onCancel: {
       fiber.interruptFork(by: nil) // External cancellation -> interruption(fiberID: nil)
     }
     ```
   * When SwiftUI cancels a `.task` modifier, `onCancel` sends an Effect interrupt (`fiberID: nil`) to the root fiber. The fiber honors all uninterruptible regions, interrupts its supervised children, runs all `Scope` and `ensuring` finalizers in LIFO order, and only then resumes the awaiting caller.
4. **Effect 4 `uninterruptibleMask` & `disconnect`.**
   * `Effect.uninterruptibleMask { restore in ... }` enters an uninterruptible region and passes a `restore` function that restores the *enclosing* interruptibility status (remaining uninterruptible if already inside an outer uninterruptible region, matching Effect 4).
   * `Effect.disconnect(effect)` runs `effect` in a detached fiber so interrupting the caller returns immediately with `Cause.interrupt` while the disconnected effect finishes in the background.

### 4. Structured Supervision & Concurrent Combinators

* **`Effect.forkChild`:** Spawns a child Swift `Task` (inheriting the fiber's `TaskExecutor` preference and a snapshot of `Context`), registers the child in `parent.children`, and removes it on completion. When the parent fiber exits, its exit phase switches to uninterruptible mode, interrupts all remaining children, and awaits their completion.
* **`Effect.forkScoped` / `Effect.fork(in: scope)`:** Registers a finalizer on the target `Scope` that interrupts and awaits the forked fiber when the scope closes.
* **`Effect.forkDetached`:** Spawns an unsupervised daemon fiber (`Task.detached` with explicit `TaskExecutor` preference and inherited `Context` snapshot).
* **Fork options (Effect 4):** All `fork*` operations accept `ForkOptions(startsImmediately: Bool = false, interruptibility: ForkInterruptibility = .interruptible)` (`.inherit`, `.interruptible`, `.uninterruptible`). As in Effect 4.1.7, a forked fiber is interruptible unless it asks to inherit its parent's interruptibility or to be uninterruptible.
* **`Effect.all` / `Effect.forEach` / `Effect.race`:**
  * `.sequential` (default `concurrency: 1`): runs sequentially on the current fiber without spawning tasks.
  * `.unbounded` / `.bounded(n)` / `.inherit` (reads `References.CurrentConcurrency`): runs child fibers concurrently using Swift `withTaskGroup` (with slot throttling for `.bounded(n)`), preserving input order for results and immediately interrupting remaining siblings on first failure (`all`/`forEach`) or first winner (`race`).

### 5. Executors & Scheduling Modes

Execution scheduling is controlled through `References.Scheduler` (`TaskExecutor` preference):

| Mode | Backing Swift Primitive | Use Case |
| --- | --- | --- |
| **Swift Cooperative Pool (default)** | Swift global concurrent executor (`executorPreference: nil`) | General native Swift applications (macOS, iOS, servers) wanting full multi-core parallelism via Swift Concurrency. |
| **MainActor / Single-Threaded FIFO** | `@MainActor` or custom `CoreEffect::FIFOExecutor: SerialExecutor & TaskExecutor` | CoreScript-compiled TypeScript programs (reproducing JavaScript's single-threaded run-to-completion job queue on the main thread) and UI-bound apps. |
| **Worker** | `actor Worker` (in `CoreEffect`) with a dedicated `FIFOExecutor` | CoreScript's `Worker` abstraction (isolated background thread with deterministic JS FIFO turn ordering, matching `VISION.md`). |
| **TestExecutor** | `TestExecutor: SerialExecutor & TaskExecutor` (in `EffectTesting`) | Deterministic virtual-time testing with `TestClock`; tracks active vs. suspended fibers and drains all ready jobs to quiescence before advancing virtual time. |

---

## Low-Level Runtime Layer (`CoreEffect`)

`CoreEffect` is the compile target for CoreScript's Swift backend and the shared engine beneath `Effect`. Its types use clean, unprefixed names (`Effect`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `Generator`, `FIFOExecutor`, `Worker`, `Box`, `TypeMismatchDefect`); when imported alongside `Effect`, Swift 6.4's module selector syntax (`CoreEffect::Effect` vs. `Effect::Effect`) disambiguates them without ceremony.

### Core Erased Types

```swift
// In module CoreEffect:

public struct Box: @unchecked Sendable {
  public let value: Any
  public init(_ value: Any)
}

public struct Cause: Sendable {
  public enum Reason: Sendable {
    case failure(Box)                   // Any failed value (Swift Error or JS value)
    case defect(Box)                    // Unexpected defect
    case interruption(fiberID: Int?)    // Interruption (nil for external Swift cancellation)
  }

  public let reasons: [Reason]
  public let annotations: Annotations
}

public enum Exit: Sendable {
  case success(Box)
  case failure(Cause)
}
```

* **`CoreEffect::Effect`:** Opaque `Sendable` struct wrapping an internal `EffectNode` enum covering all primitive instructions (`succeed`, `fail`, `die`, `sync`, `suspend`, `flatMap`, `foldCause`, `async`, `callback`, `gen`, `context`, `provideContext`, `interruptibility`, `fork`, `ensuring`, `yield`, `withSpan`, etc.).
* **`CoreEffect::Context`:** Copy-on-write persistent map `[String: Box]` keyed by stable service/reference string IDs (`"shop/CartStore"`, `"effect/Clock"`, etc.), plus fast-path lookup for built-in references.
* **`CoreEffect::Scope`:** `Mutex`-protected LIFO finalizer registry supporting `addFinalizer`, `close(exit:strategy:)`, and `fork(strategy:)`. Calling `addFinalizer` on an already-closed scope executes the finalizer immediately with the closing `CoreEffect::Exit` (matching Effect 4).
* **`CoreEffect::Layer` & `CoreEffect::MemoMap`:** Layer build graph with reference-identity memoization (`ObjectIdentifier`), shared across nested `provide` calls by default (Effect 4 semantics) unless `local: true` or `Layer.fresh` is used.

### `Generator` Protocol (Compiler State-Machine Target)

Matching [VISION.md](../VISION.md), CoreScript compiles TypeScript `function*` generators into final classes conforming to `CoreEffect::Generator`:

```swift
public enum GeneratorResult<Yield, Return> {
  case yielded(Yield)
  case returned(Return)
}

public protocol Generator<Yield, Return, Next>: IteratorProtocol, Sequence {
  associatedtype Yield
  associatedtype Return
  associatedtype Next

  mutating func next(_ value: Next) throws -> GeneratorResult<Yield, Return>
  mutating func `throw`(_ error: Any) throws -> GeneratorResult<Yield, Return>
  mutating func `return`(_ value: Return) throws -> GeneratorResult<Yield, Return>
}
```

`CoreEffect::Effect.gen` accepts a `() -> any Generator<CoreEffect::Effect, Any, Any>` factory and drives `next(_:)` directly inside the fiber trampoline loop with zero `async` suspension per step and full `finally` unwinding on failure or interruption.

### `actor Worker`

Matching `VISION.md`, a CoreScript `Worker` is a Swift `actor` backed by its own `FIFOExecutor`:

```swift
public actor Worker {
  private let executor: FIFOExecutor
  public nonisolated var unownedExecutor: UnownedSerialExecutor {
    executor.asUnownedSerialExecutor()
  }
  public init(label: String)
  public func run(_ effect: Effect) async -> Exit
}
```

---

## High-Level Typed Swift API (`Effect`)

### Representing `Effect<Success, Failure, Requirements>` & `Effectful` in Swift 6.4

In Swift 6.4, `Effect` explicitly carries **all three** Effect type parameters, and both `Effect` and `ScopedEffect` conform to a shared `Effectful` protocol:

```swift
public typealias NoRequirements = Any

public protocol EffectScope: Sendable {}
public enum Unscoped: EffectScope {}
public enum Scoped: EffectScope {}

/// A lazy computation producing `Success`, failing with `Failure`, and requiring `Requirements`.
///
/// Both `Effect` (`ScopeKind == Unscoped`) and `ScopedEffect` (`ScopeKind == Scoped`), as well as
/// user-defined effect types (analogous to SwiftUI `View` or Combine `Publisher`), conform to
/// `Effectful` and inherit the full combinator surface (`map`, `flatMap`, `catch`, `retry`,
/// `ensuring`, `providing`, etc.) via protocol extensions.
public protocol Effectful<Success, Failure, Requirements>: Sendable {
  associatedtype Success
  associatedtype Failure: Error
  associatedtype Requirements
  associatedtype ScopeKind: EffectScope = Unscoped

  func eraseToCoreEffect() -> CoreEffect::Effect
}

public struct Effect<Success, Failure: Error, Requirements>: Effectful {
  public typealias ScopeKind = Unscoped
  ...
}

public struct ScopedEffect<Success, Failure: Error, Requirements>: Effectful {
  public typealias ScopeKind = Scoped
  ...
}

// Ergonomic aliases for common requirement-free cases (Swift structs do not support default generic arguments):
public typealias PureEffect<Success> = Effect<Success, Never, NoRequirements>
public typealias IOEffect<Success, Failure: Error> = Effect<Success, Failure, NoRequirements>
```

#### Shared Combinators via `Effectful`

Because Swift does not have higher-kinded types, splitting `extension Effectful` on `ScopeKind` gives shared combinator implementations without duplicating logic and without ever allowing a `ScopedEffect` to silently drop its `Scope` requirement:

* `extension Effectful where ScopeKind == Unscoped` defines `map`, `flatMap`, `mapError`, `catch`, `zip`, `widen`, `retry`, `repeat`, `timeout`, `ensuring`, `providing`, etc. returning `Effect<...>`.
* `extension Effectful where ScopeKind == Scoped` defines the same combinator suite returning `ScopedEffect<...>` (chaining a `ScopedEffect` with either an `Unscoped` or `Scoped` `Effectful` preserves `ScopedEffect`).
* Generic consumers—`#yield`, `Effect.all`, `Effect.forEach`, `Effect.race`, `Effect.partition`, `ScopedEffect.all`, `ScopedEffect.forEach`—accept `some Effectful` so both built-in and custom `Effectful` types compose seamlessly.
* **Why `Exit`, `Cause`, `Layer`, and `Schedule` do NOT conform to `Effectful`:** Those types are strict values or dependency/recurrence recipes whose `.map` / `.catch` return `Exit`, `Cause`, `Layer`, or `Schedule` rather than a lazy `Effect`. Converting `Exit` into an `Effect` uses `Effect(exit)` (or `#yield(exit)` directly inside `#effect`).

#### How `Requirements` Works Statically: Contravariant Protocol Composition + Unforgeable `ServiceWitness`

TypeScript models `R` covariantly with structural union types (`CartStore | Logger`) and `never` for no requirements. Swift has no structural union types—instead, Swift has **protocol composition** (`any ProvidesCartStore & ProvidesLogger`), which is mathematically dual (contravariant) and forms a **true commutative, associative, idempotent lattice** checked natively by `swiftc`:

| Property | TypeScript Effect (`covariant R`) | Swift Projection (`contravariant R`) |
| --- | --- | --- |
| No requirements | `never` | `NoRequirements` (`Any`) |
| Single service | `CartStore` | `any ProvidesCartStore` |
| Multiple services | `CartStore \| Logger` | `any ProvidesCartStore & ProvidesLogger` |
| Commutativity | `A \| B == B \| A` | `any A & B == any B & A` |
| Idempotence | `A \| A == A` | `any A & A == any A` |
| Subsumption (widening) | `never <: A <: A \| B` | `any A & B <: any A <: Any` |

Every requirement capability protocol is backed by a **mathematically unforgeable `ServiceWitness<Tag>`**:

```swift
public protocol ServiceKey: Sendable {
  associatedtype Service: Sendable
  associatedtype Requirement
  static var id: String { get }
}

/// Only constructible internally by the `Effect` module when an actual service value
/// is bound into `CoreEffect::Context` (via `Layer.succeed`, `Layer.effect`, or `providingService`).
public struct ServiceWitness<Tag: ServiceKey>: Sendable {
  internal init() {}
}
```

#### Protocol-Based `@Service` Declarations

In Swift, services are idiomatically declared as **protocols** (so live, SQLite, mock, and in-memory implementations simply conform to the protocol without closure-property boilerplate):

```swift
@Service("shop/CartStore")
public protocol CartStore: Sendable {
  func find(id: String) -> Effect<Cart?, StoreError, NoRequirements>
}
```

When attached to a `protocol`, `@Service` synthesizes:
1. A peer requirement protocol `public protocol ProvidesCartStore: Sendable { var _witness_CartStore: ServiceWitness<CartStoreService> { get } }`.
2. A peer `ServiceKey` witness enum `public enum CartStoreService: ServiceKey` with `Service == any CartStore`, `Requirement == any ProvidesCartStore`, and `static let id = "shop/CartStore"` (or derived `"<ModuleName>::CartStore"` when `@Service` is written bare with no string argument).
3. A peer yield resolver overload `public func __resolveYield(_ type: (any CartStore).Type) -> Effect<any CartStore, Never, any ProvidesCartStore>` so `#yield(CartStore.self)` works directly across modules.
4. `extension CartStore` factory methods (`func asLayer()`, `static func layer(_ make: ...)`) so concrete conformers (`SQLiteCartStore`, `InMemoryCartStore`) construct layers directly (`SQLiteCartStore().asLayer()`, `SQLiteCartStore.layer(#scopedEffect { ... })`) without needing a non-Swifty `CartStore.liveLayer` property.

`@Service` also supports `struct` declarations for lightweight value/configuration services (conforming the struct directly to `ServiceKey`).

> **Why `#yield(CartStore.self)` resolves to `any CartStore` rather than `some CartStore`:** In Swift, an opaque type `some CartStore` must bind to a single fixed concrete type per callee, whereas a dependency-injection `Context` dynamically swaps concrete conformers (`SQLiteCartStore` in production, `InMemoryCartStore` in tests) at runtime. Returning `any CartStore` handles protocol inheritance and heterogeneous conformers with zero macro-generated forwarding boxes, and Swift's implicit existential opening (SE-0352) lets `store` pass directly to any `some CartStore` parameter without casts. In standard Swift 6.4 mode, `#yield(CartStore.self)` compiles with zero warnings; projects opting into `-enable-upcoming-feature ExistentialAny` can write `#yield((any CartStore).self)` or `#yield(CartStoreService.self)`.

Because `ServiceWitness<Tag>.init()` is `internal` to the `Effect` module, **user code in any external module can never forge a conformance to `ProvidesCartStore` without actually providing a live `CartStore` implementation through `Effect`'s runtime**.

#### Compile-Time Requirement Checking Across All 6 Core Operations

1. **Requirement widening (composition):** `Effectful` provides a zero-cost contravariant widening primitive:
   ```swift
   public func widen<NewR>(_ proof: (NewR) -> Requirements) -> Effect<Success, Failure, NewR>
   ```
   When `#effect` lowers `#yield(expr)`, it automatically emits `__resolveYield(expr).widen { $0 }`. Swift verifies that the enclosing effect's `Requirements` (e.g., `any ProvidesCartStore & ProvidesLogger`) is a subtype of every yielded effect's `Requirements` (e.g., `any ProvidesCartStore`, `any ProvidesLogger`, or `NoRequirements`). Forgetting a service protocol is an immediate Swift compiler error at the exact `#yield` line:
   `error: cannot convert value of type 'any ProvidesCartStore' to closure result type 'any ProvidesLogger'`.
2. **Scoped resources (`ScopedEffect`):** `ScopedEffect<Success, Failure, Requirements>` keeps `Scope` orthogonal to `Requirements`. Calling `Effect.scoped(openAndLoad)` (or `#scoped { ... }`) on `ScopedEffect<Cart, LoadCartError, any ProvidesCartStore & ProvidesLogger>` eliminates the `Scope` requirement and returns `Effect<Cart, LoadCartError, any ProvidesCartStore & ProvidesLogger>` directly—preserving all remaining service requirements with zero boilerplate. (`ProvidesScope` is also provided for interop with `Effect<A, E, any ProvidesScope>`.)
3. **Full provision (`effect.providing(layer)` & `effect.providingService`):**
   * Single service: `effect.providingService(CartStoreService.self, impl)` eliminates `any ProvidesCartStore` -> `Effect<Success, Failure, NoRequirements>`.
   * Full layer: `effect.providing(layer)` (supports both infallible `Layer<Requirements, Never, In>` and matching-failure `Layer<Requirements, Failure, In>`, plus subset overloads taking `{ $0 }`) returns `Effect<Success, Failure, In>`.
4. **Multi-service `Layer` composition (100% sound):**
   * **Named layer (`@Layer`):** Aligning with Effect's term of art, `@Layer` attaches to a struct declaring the composed service requirements (coexisting cleanly with `public struct Layer<Out, Failure, In>` in Swift 6.4):
     ```swift
     @Layer
     struct AppLayer: ProvidesCartStore, ProvidesLogger {}

     // Macro generates unforgeable witness fields + compile-time-verified factory:
     //   static func make<E: Error, RIn>(
     //     _ cartStore: Layer<any ProvidesCartStore, E, RIn>,
     //     _ logger: Layer<any ProvidesLogger, E, RIn>
     //   ) -> Layer<AppLayer, E, RIn>
     let appLayer = AppLayer.make(SQLiteCartStore.layer, OSLogger.layer)
     ```
     Forgetting a layer or passing the wrong service layer is a Swift compiler error.
   * **Inline composition (`#mergeLayers`):** Without declaring a named struct:
     ```swift
     let appLayer = #mergeLayers(
       as: (any ProvidesCartStore & ProvidesLogger).self,
       SQLiteCartStore.layer,
       OSLogger.layer
     )
     // Type: Layer<any ProvidesCartStore & ProvidesLogger, Never, NoRequirements>
     ```
     `#mergeLayers` synthesizes a local unforgeable struct conforming to every protocol listed in `as:` and verifies that every protocol witness comes from an actual input `Layer`.
5. **Partial provision (`#provideService` & `#provide`):**
   Eliminates one service (or layer) while keeping remaining requirements statically tracked:
   ```swift
   let needsLoggerOnly = #provideService(
     CartStore.self, SQLiteCartStore(),
     to: loadCart(id: "42"),
     remaining: (any ProvidesLogger).self
   )
   // Type: Effect<Cart, LoadCartError, any ProvidesLogger>
   ```
   Under the hood, `#provideService` calls `effect.__provideService(CartStoreService.self, SQLiteCartStore()) { witness, remaining in ... }`, where `Effect` itself supplies the unforgeable `ServiceWitness<CartStoreService>` alongside `remaining: any ProvidesLogger`. If `loadCart` also required `ProvidesAnalytics`, Swift rejects the call at compile time.
6. **Execution boundary (`Effect.run` & `ManagedRuntime`):**
   * `Effect.run(_ effect: some Effectful<A, E, NoRequirements>)` (where `ScopeKind == Unscoped`) **only compiles** when `Requirements == NoRequirements` (`Any`).
   * `ManagedRuntime<Out, LayerFailure>` only accepts effects whose `Requirements` are satisfied by `Out` (`runtime.run(effect)` for exact `Out` or `NoRequirements`, and `runtime.run(effect) { $0 }` for any subset of `Out`).

---

### Module-by-Module Specification (Pinned to Effect 4.1.7)

All semantics and edge cases follow Effect 4.1.7; API naming follows the [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/) (clarity at the point of use, omitting needless words, `init` for memory-safe synchronous construction, `*Sync` instead of `*Unsafe` for non-effectful eager operations, Swift `Optional`/`Result`/`ID` conventions, and nested types). Every intentional naming or structural adaptation is recorded in the [Deviation Ledger](#deviation-ledger-swift-vs-effect-417-typescript).

#### 1. `Cause<Failure>`

Effect 4 flattened `Cause` from a recursive tree into a flat array of `Reason` values.

```swift
public struct Cause<Failure: Error>: Sendable {
  public enum Reason: Sendable {
    case failure(Failure)
    case defect(Defect)
    case interruption(fiberID: Int?)
  }

  public struct Annotations: Sendable { ... }

  public let reasons: [Reason]
  public let annotations: Annotations
}

public struct Defect: Error, Sendable {
  public let value: Any // Wrapped via CoreEffect::Box / any Error with description & source info
}

/// Graceful completion signal used by Queue, Schedule, and future Stream/Pull.
public struct Done<Value: Sendable>: Error, Sendable {
  public let value: Value
  public init(_ value: Value) { self.value = value }
}
public extension Done where Value == Void {
  static var empty: Done<Void> { Done(()) }
}
```

**Required API:**
* Constructors: `Cause.empty`, `Cause.failure(_:)`, `Cause.defect(_:)`, `Cause.interruption(fiberID:)`, `Cause(reasons:)`, `Cause.combine(_:_:)`, `annotated(with:_:)`.
* Predicates: `hasFailures`, `hasDefects`, `hasInterrupts`, `hasInterruptsOnly`, `isEmpty`.
* Extractors: `firstError: Failure?`, `errorResult() -> Result<Failure, Cause<Failure>>`, `firstDefect: Defect?`, `defectResult() -> Result<Defect, Cause<Failure>>`, `firstInterruptor: Int?`, `failures: [Failure]`, `defects: [Defect]`, `interruptors: Set<Int>`.
* Transformations: `mapError<E2: Error>(_ transform: (Failure) -> E2) -> Cause<E2>` (maps `.failure` reasons in place while preserving `.defect` and `.interruption` reasons).
* Formatting: `formattedDescription() -> String` (structured multi-line report with failure, defect, interruptors, spans, and source locations).
* **Effect 4 recovery semantics (mandatory):**
  * Typed recovery operators (`catch`, `catchIf`, `retry`, `orElse`) recover from `failure` and `failure + interruption` causes.
  * A `failure + defect` cause bypasses typed recovery and propagates unless handled with `catchDefect` or `catchCause`.

#### 2. `Exit<Success, Failure>`

```swift
public enum Exit<Success, Failure: Error> {
  case success(Success)
  case failure(Cause<Failure>)
}
extension Exit: Sendable where Success: Sendable {}
```

**Required API:**
* Constructors: `Exit.succeed(_:)`, `Exit.fail(_:)`, `Exit.failCause(_:)`, `Exit.die(_:)`, `Exit.interrupt(fiberID:)`.
* Queries: `isSuccess`, `isFailure`, `hasDefects`, `hasInterrupts`, `cause: Cause<Failure>?`.
* Operations: `map`, `mapError`, `match(onFailure:onSuccess:)`, `asVoidAll(_ exits: [Exit<Success, Failure>]) -> Exit<Void, Failure>`.
* Swift interop: `result: Result<Success, Cause<Failure>>` (and `Result(exit)`), `value() throws -> Success` (throws `Failure` for pure `.failure`, `CancellationError` for interruption-only, or `CauseError<Failure>` preserving full `Cause`), `Effect(exit)` conversion.

#### 3. `Effect<Success, Failure, Requirements>` & `Effectful`

**Constructors (on `Effect`, returning `NoRequirements`):**
* Values & sync: `succeed`, `fail`, `failCause`, `die`, `interrupt`, `void`, `never`, `sync`, `suspend`, `try(_:)` (captures typed throws `() throws(Failure) -> Success`), `tryOrDie`, converting initializers `Effect(result: Result<Success, Failure>)`, `Effect(exit: Exit<Success, Failure>)`, `Effect(optional: Success?, orFailWith:)`.
* Async & Swift interop:
  * `Effect.async` (bridges Swift `async throws(Failure) -> Success`, with cooperative cancellation wired to the fiber's per-suspension cancel handle).
  * `Effect.callback` (callback-based async bridge with optional cancellation finalizer returning cleanup `Effect<Void, Never, NoRequirements>`).
* Time & fiber introspection: `Effect.sleep(for duration: Swift.Duration)`, `Effect.yield()`, `Effect.clock`, `Effect.fiberID`, `Effect.withSpan(_ name: String, attributes: ...)`.
* Sequential authoring: `#effect { ... }`, `#scoped { ... }`, `#scopedEffect { ... }`, `@EffectFn`, `Effect.fn(_ name: String)`.

**Transformations (shared across `Effectful`, preserving `Unscoped` vs. `Scoped`):**
* `widen<NewR>(_ proof: (NewR) -> Requirements)`
* `map`, `flatMap`, `andThen`, `as(_:)`, `asVoid`, `tap`, `tapError`, `tapCause`, `tapDefect`, `flatten`, `zip` (with `concurrent: Bool = false`), `zipLeft`, `zipRight`, `zipWith`, `when(_ condition:)`, `unless(_ condition:)`.

**Error & Cause Management (shared across `Effectful`):**
* `mapError`, `mapBoth(onFailure:onSuccess:)`, `catch(_ handler:)`, `catchIf(_ predicate:handler:)`, `catchCause(_ handler:)`, `catchDefect(_ handler:)`, `orElse(_ fallback:)`, `orElseSucceed(_ value:)`, `orDie`, `ignore`, `asResult` (returns `Effect<Result<Success, Failure>, Never, Requirements>`), `asOptional` (returns `Effect<Success?, Never, Requirements>`), `sandbox` (exposes `Cause<Failure>` in the error channel), `unsandbox`.
* Retry, Repeat & Timeout:
  * `retry(_ schedule:)` / `retry(times: Int)`
  * `repeat(_ schedule:)` / `repeat(times: Int)`
  * `timeout(after duration: Swift.Duration)` (fails with `TimeoutError`) / `timeoutOrNil(after duration: Swift.Duration)` (returns `Success?`).

**Resources & Finalization:**
* `ensuring(_ finalizer: Effect<Void, Never, Requirements>)`
* `onExit(_ cleanup: @Sendable (Exit<Success, Failure>) -> Effect<Void, Never, Requirements>)`
* `onInterrupt(_ cleanup: @Sendable (Set<Int>) -> Effect<Void, Never, Requirements>)`
* `onError(_ cleanup: @Sendable (Cause<Failure>) -> Effect<Void, Never, Requirements>)`
* `Effect.acquireUseRelease(acquire:release:use:)` (trailing closure `use:`)
* `Effect.acquireRelease(acquire:release:) -> ScopedEffect<Success, Failure, Requirements>`
* `Effect.scoped(_ scopedEffect: some Effectful<Success, Failure, Requirements>) -> Effect<Success, Failure, Requirements>` (where `ScopeKind == Scoped`)
* `Effect.addFinalizer(_:) -> ScopedEffect<Void, Never, Requirements>` / `Effect.addFinalizerExit(_:)`

**Interruption Control:**
* `uninterruptible`, `interruptible`, `uninterruptibleMask`, `disconnect`.

**Concurrency:**
* `forkChild(options:)`, `forkDetached(options:)`, `forkScoped(options:) -> ScopedEffect<Fiber<Success, Failure>, Never, Requirements>`, `fork(in scope: Scope, options:)`.
* `Effect.all(_ effects:, concurrency:, mode:)` (supports `.default`, `.result`, `.validate` modes; accepts homogeneous sequences of `some Effectful` and variadic parameter-pack tuples `(repeat Effect<each A, E, R>) -> Effect<(repeat each A), E, R>`; `ScopedEffect.all` mirrors for scoped effects).
* `Effect.forEach(_ items:, concurrency:, body:)` and `Effect.forEachDiscarding(_ items:, concurrency:, body:)` (accepting any `Sequence` and `some Effectful` body; `ScopedEffect.forEach` mirrors for scoped effects).
* `Effect.race(_ left:, _ right:)` / `Effect.raceAll(_ effects:)` / `Effect.raceFirst(_ left:, _ right:)`.
* `Effect.partition(_ items:, concurrency:, body:)`.

**Context & Layers:**
* `Effect.service<K: ServiceKey>(_ key: K.Type) -> Effect<K.Service, Never, K.Requirement>`
* `Effect.optionalService<K: ServiceKey>(_ key: K.Type) -> Effect<K.Service?, Never, NoRequirements>`
* `Effect.reference<R: ReferenceKey>(_ reference: R.Type) -> Effect<R.Value, Never, NoRequirements>`
* `Effect.context() -> Effect<Context<Requirements>, Never, Requirements>`
* `providingService<K: ServiceKey>(_ key: K.Type, _ value: K.Service)` (where `Requirements == K.Requirement`)
* `providingReference<R: ReferenceKey>(_ reference: R.Type, _ value: R.Value)`
* `locally<R: ReferenceKey>(_ reference: R.Type, _ value: R.Value)`
* `providingContext(_ context: Context<Requirements>)`
* `providing<Out, RIn>(_ layer: Layer<Out, Never, RIn>, local: Bool = false)` and `providing<Out, RIn>(_ layer: Layer<Out, Failure, RIn>, local: Bool = false)` (for exact `Out == Requirements` plus subset overloads taking `_ proof: (Out) -> Requirements`; Effect 4 shared `MemoMap` by default, `local: true` isolates memoization).
* `#provideService` / `#provide` macros for sound partial provision.

#### 4. `Fiber`, `FiberSet`, `FiberMap`, `FiberHandle`

Following Effect 4: `Fiber` is NOT an `Effectful` subtype; `fiber.id` is an `Int`; `FiberStatus` is omitted in favor of non-blocking `poll() -> Exit<Success, Failure>?` (omitting Effect TS's `*Unsafe` suffix, since Swift reserves `unsafe` strictly for memory unsafety).

```swift
public final class Fiber<Success: Sendable, Failure: Error>: Sendable {
  public var id: Int { get }
  public func poll() -> Exit<Success, Failure>?
  public var awaitExit: Effect<Exit<Success, Failure>, Never, NoRequirements> { get }
  public var join: Effect<Success, Failure, NoRequirements> { get }
  public var interrupt: Effect<Exit<Success, Failure>, Never, NoRequirements> { get }
  public func interrupt(as fiberID: Int) -> Effect<Exit<Success, Failure>, Never, NoRequirements>
  public var interruptFork: Effect<Void, Never, NoRequirements> { get }
}
```

Static helpers: `Fiber.awaitAll`, `Fiber.joinAll`, `Fiber.interruptAll`, `Fiber.interruptAll(as:)`.

Structured tracking (all scoped via `ScopedEffect`, automatically interrupting remaining fibers on scope close):
* **`FiberSet<A, E>`:** `make() -> ScopedEffect<FiberSet<A, E>, Never, NoRequirements>`, `add`, `addSync`, `run`, `count`, `clear`, `join`, `awaitEmpty`.
* **`FiberMap<K: Hashable & Sendable, A, E>`:** `make()`, `set(_:forKey:onlyIfMissing:)`, `run(forKey:onlyIfMissing:effect:)`, `fiber(forKey:)`, `contains(key:)`, `remove(forKey:)`, `clear`, `count`, `join`.
* **`FiberHandle<A, E>`:** `make()`, `set(_:onlyIfMissing:)`, `run(onlyIfMissing:effect:)`, `current`, `clear`, `join`.

#### 5. `Scope` & `CloseableScope`

```swift
public enum ExecutionStrategy: Sendable {
  case sequential
  case parallel
  case parallelN(Int)
}

public protocol Scope: Sendable {
  var strategy: ExecutionStrategy { get }
  func addFinalizer(_ finalizer: Effect<Void, Never, NoRequirements>) -> Effect<Void, Never, NoRequirements>
  func addFinalizerExit(_ finalizer: @escaping @Sendable (Exit<Any, any Error>) -> Effect<Void, Never, NoRequirements>) -> Effect<Void, Never, NoRequirements>
  func fork(strategy: ExecutionStrategy?) -> Effect<CloseableScope, Never, NoRequirements>
}

public final class CloseableScope: Scope, Sendable {
  public init(strategy: ExecutionStrategy = .sequential)
  public static func make(strategy: ExecutionStrategy = .sequential) -> Effect<CloseableScope, Never, NoRequirements>
  public func close(_ exit: Exit<Any, any Error>) -> Effect<Void, Never, NoRequirements>
}
```

Finalizers run in **reverse (LIFO)** order under `.sequential` (the default), or concurrently under `.parallel` / `.parallelN`. All finalizers run uninterruptibly; any defects or failures across multiple finalizers are combined into a single flat `Cause`.

#### 6. `Context<Services>`, `ServiceKey`, and `ReferenceKey`

Matches Effect 4's unified `Context` model (`Context.Service` + `Context.Reference`, replacing v3's `Tag` and `FiberRef`):

```swift
public protocol ServiceKey: Sendable {
  associatedtype Service: Sendable
  associatedtype Requirement
  static var id: String { get }
}

public protocol ReferenceKey: Sendable {
  associatedtype Value: Sendable
  static var id: String { get }
  static var defaultValue: Value { get }
}

public struct Context<Services>: Sendable { ... }
```

* **Protocol-based `@Service` macro** (idiomatic Swift declaration for hand-written apps):
  ```swift
  @Service("shop/CartStore")
  public protocol CartStore: Sendable {
    func find(id: String) -> Effect<Cart?, StoreError, NoRequirements>
  }
  // Synthesizes:
  //   public protocol ProvidesCartStore: Sendable { var _witness_CartStore: ServiceWitness<CartStoreService> { get } }
  //   public enum CartStoreService: ServiceKey { typealias Service = any CartStore; typealias Requirement = any ProvidesCartStore; static let id = "shop/CartStore" }
  //   public func __resolveYield(_ type: (any CartStore).Type) -> Effect<any CartStore, Never, any ProvidesCartStore>
  //   extension CartStore { func asLayer() -> ...; static func layer(...) -> ... }
  ```
  (`@Service` also attaches to `struct` declarations for lightweight value/configuration services.)
* **Value-style service tag** (mirroring CoreScript's `Context.Service<CartStore>("shop/CartStore")` for dynamic/generic cases):
  ```swift
  public struct ServiceTag<Service: Sendable, Requirement>: Sendable {
    public let id: String
    public func use<A, E: Error>(_ body: @escaping @Sendable (Service) -> Effect<A, E, NoRequirements>) -> Effect<A, E, Requirement>
    public func useSync<A>(_ body: @escaping @Sendable (Service) -> A) -> Effect<A, Never, Requirement>
  }
  ```
* **`Context` operations:** `Context.empty` (`Context<NoRequirements>`), `Context.make(_:_:)`, `service(for:)`, `optionalService(for:)`, `reference(for:)`, `addingReference(_:_:)`, `removing(_:)`.
* **Built-in `ReferenceKey`s (`References` namespace, matching Effect 4; require `NoRequirements`):**
  * `References.Clock` (default: `LiveClock`)
  * `References.Scheduler` (default: Swift cooperative pool executor)
  * `References.Random` (default: `LiveRandom` backed by `SystemRandomNumberGenerator`)
  * `References.Logger` (default: structured OSLog/stderr logger)
  * `References.MinimumLogLevel` (default: `.info`)
  * `References.CurrentLogAnnotations` (default: `[:]`)
  * `References.CurrentLogSpans` (default: `[]`)
  * `References.CurrentConcurrency` (default: `.unbounded`)
  * `References.MaxOpsBeforeYield` (default: `2048`)
  * `References.CurrentMemoMap` (default: nil; created per `ManagedRuntime` or root `providing`)
  * `References.Tracer` (default: no-op/span-recording tracer)

#### 7. `Layer<Out, Failure, In>`

Matches Effect 4's unified `Layer` semantics (scoped acquisition built into `Layer.effect`; shared `MemoMap` across nested `providing`):

```swift
public struct Layer<Out, Failure: Error, In>: Sendable { ... }
```

* **Constructors:**
  * `Layer.succeed<K: ServiceKey>(_ key: K.Type, _ value: K.Service) -> Layer<K.Requirement, Never, NoRequirements>`
  * `Layer.sync<K: ServiceKey>(_ key: K.Type, _ make: @escaping @Sendable () -> K.Service) -> Layer<K.Requirement, Never, NoRequirements>`
  * `Layer.effect<K: ServiceKey, E: Error, RIn>(_ key: K.Type, _ make: Effect<K.Service, E, RIn>) -> Layer<K.Requirement, E, RIn>`
  * `Layer.effect<K: ServiceKey, E: Error, RIn>(_ key: K.Type, _ make: ScopedEffect<K.Service, E, RIn>) -> Layer<K.Requirement, E, RIn>` (runs inside the layer's `Scope`; resources acquired during construction are released when the layer's scope closes)
  * `Layer.discarding<E: Error, RIn>(_ effect: some Effectful<Void, E, RIn>) -> Layer<NoRequirements, E, RIn>` (supports both `Unscoped` and `Scoped` effects)
  * `Layer.empty` (`Layer<NoRequirements, Never, NoRequirements>`)
  * Plus `@Service`-generated `instance.asLayer()` and `ConcreteType.layer(...)` conveniences on service protocols.
* **Composition:**
  * Vertical wiring: `layer.providing(_ dependency: Layer<DepOut, Never, DepIn>)` and `layer.providing(_ dependency: Layer<DepOut, Failure, DepIn>)` (where `DepOut == In`, plus subset overloads `_ proof: (DepOut) -> In`) -> `Layer<Out, Failure, DepIn>`.
  * Horizontal merging: `@Layer` (`AppLayer.make(l1, l2, ...)`) and `#mergeLayers(as: (any ProvidesA & ProvidesB).self, l1, l2)` -> 100% compile-time verified `Layer<Out, Failure, In>`. Every merged layer has the same `Failure` and `In`; `widenFailure()` and `widen(_:)` bring layers to them.
  * Widening: `layer.widenFailure<E: Error>(to: E.Type = E.self) -> Layer<Out, E, In>` (where `Failure == Never`) and `layer.widen<NewIn>(_ proof: (NewIn) -> In) -> Layer<Out, Failure, NewIn>` (the proof is never called; `{ $0 }` type-checks only when `NewIn` includes `In`, as in `Effect.widen`).
  * `Layer.fresh(_ layer:)` (opts out of `MemoMap` sharing so each use builds a fresh instance).
* **Error handling & observation:**
  * `catch`, `catchCause`, `orElse`, `orDie`, `retry`, `tap`, `tapCause`, `tapError`.
* **Memoization (Effect 4 semantics):**
  * Within a `MemoMap`, each layer instance is built once and shared across all dependents in the DAG, and its `Scope` stays open until the owning `ManagedRuntime` or `Effect.providing` scope closes.
  * Nested `effect.providing(layer)` forks the ambient `MemoMap` and reuses layers already built by enclosing scopes, unless `local: true` or `Layer.fresh` is specified.
* **Building:**
  * `Layer.build(_ layer:) -> ScopedEffect<Context<Out>, Failure, In>`
  * `Layer.build(_ layer:, in scope:) -> Effect<Context<Out>, Failure, In>`
  * `Layer.MemoMap.make() -> Effect<MemoMap, Never, NoRequirements>`

#### 8. `Runtime` & `ManagedRuntime<Out, LayerFailure>`

```swift
public final class ManagedRuntime<Out, LayerFailure: Error>: Sendable {
  public init(
    layer: Layer<Out, LayerFailure, NoRequirements>,
    executor: (any TaskExecutor)? = nil
  )

  /// Runs an effect whose requirements match `Out` (or `NoRequirements`), or any subset via `{ $0 }`.
  /// Throws `E` / `LayerFailure` on pure failure, `CancellationError` on interruption-only,
  /// or `CauseError` on defect / multi-reason `Cause`.
  /// Bridges Swift `Task` cancellation into Effect interruption while honoring finalizers.
  public func run<E: Effectful>(_ effect: E) async throws -> E.Success
  where E.Success: Sendable, E.Requirements == Out, E.ScopeKind == Unscoped
  public func run<E: Effectful>(_ effect: E) async throws -> E.Success
  where E.Success: Sendable, E.Requirements == NoRequirements, E.ScopeKind == Unscoped
  public func run<E: Effectful>(_ effect: E, _ proof: (Out) -> E.Requirements) async throws -> E.Success
  where E.Success: Sendable, E.ScopeKind == Unscoped

  /// Runs an effect and returns its complete `Exit` without throwing.
  public func runExit<E: Effectful>(_ effect: E, _ proof: (Out) -> E.Requirements) async -> Exit<E.Success, any Error>
  where E.Success: Sendable, E.ScopeKind == Unscoped
  public func runExit<E: Effectful>(_ effect: E) async -> Exit<E.Success, E.Failure>
  where E.Success: Sendable, E.Requirements == Out, E.ScopeKind == Unscoped, LayerFailure == Never
  public func runExit<E: Effectful>(_ effect: E) async -> Exit<E.Success, E.Failure>
  where E.Success: Sendable, E.Requirements == NoRequirements, E.ScopeKind == Unscoped, LayerFailure == Never

  /// Forks a root fiber on this runtime and returns immediately.
  public func fork<E: Effectful>(_ effect: E, _ proof: (Out) -> E.Requirements) -> Fiber<E.Success, any Error>
  where E.Success: Sendable, E.ScopeKind == Unscoped
  public func fork<E: Effectful>(_ effect: E) -> Fiber<E.Success, E.Failure>
  where E.Success: Sendable, E.Requirements == Out, E.ScopeKind == Unscoped, LayerFailure == Never

  /// Synchronously runs an effect that never suspends asynchronously (defects if it attempts async suspension).
  public func runSync<E: Effectful>(_ effect: E, _ proof: (Out) -> E.Requirements) throws -> E.Success
  where E.ScopeKind == Unscoped
  public func runSyncExit<E: Effectful>(_ effect: E, _ proof: (Out) -> E.Requirements) -> Exit<E.Success, any Error>
  where E.ScopeKind == Unscoped

  /// Closes the runtime's layer scope, running all layer finalizers in LIFO order.
  public func dispose() async
  public var disposeEffect: Effect<Void, Never, NoRequirements> { get }
}
```

`ManagedRuntime` builds its `Layer` lazily on first use (deduplicated under concurrency so concurrent `run` calls await the same single build), caches the resulting `Context` (or build failure), and disposes all layer resources when `dispose()` is called.

Top-level conveniences on `Effect` accept **only** unscoped `NoRequirements` effects:
* `Effect.run<E: Effectful>(_ effect: E) async throws -> E.Success` (where `E.Success: Sendable`, `E.Requirements == NoRequirements`, `E.ScopeKind == Unscoped`)
* `Effect.runExit<E: Effectful>(_ effect: E) async -> Exit<E.Success, E.Failure>`
* `Effect.fork<E: Effectful>(_ effect: E) -> Fiber<E.Success, E.Failure>`
* `Effect.runSync<E: Effectful>(_ effect: E) throws -> E.Success`

#### 9. `Ref` & `SynchronizedRef`

Not `Effectful` subtypes (matching Effect 4); state is backed by `Synchronization.Mutex` for `Ref` and a serialized lock for `SynchronizedRef`. Direct synchronous creation uses Swift `init`, while lazy effectful creation uses `make`. All operations return `NoRequirements` (or propagate the callback's `Requirements` for effectful overloads).

* **`Ref<Value: Sendable>`:** `init(_ initialValue: Value)`, `make(_ initialValue: Value)`, `get`, `set(_:)`, `getAndSet(_:)`, `update(_:)`, `updateAndGet(_:)`, `getAndUpdate(_:)`, `modify(_:)`, `updateSome(_:)`, `modifySome(_:)`.
* **`SynchronizedRef<Value: Sendable>`:** `init(_ initialValue: Value)`, `make(_ initialValue: Value)`, `get`, `set(_:)`, `getAndSet(_:)`, `update(_:)`, `update(effect:)`, `updateAndGet(effect:)`, `getAndUpdate(effect:)`, `modify(_:)`, `modify(effect:)`, `modifySome(effect:)` (Effect 4 signature returning `Effect<(B, Value?), E, R>`).

#### 10. `Deferred<Value, Failure>`

Single-assignment async promise/cell (not an `Effectful` subtype).

* `init()`, `Deferred.make() -> Effect<Deferred<Value, Failure>, Never, NoRequirements>`.
* `awaitValue: Effect<Value, Failure, NoRequirements>` (interruptible), `poll: Effect<Exit<Value, Failure>?, Never, NoRequirements>`, `isDone: Effect<Bool, Never, NoRequirements>`.
* `succeed(_:)`, `fail(_:)`, `failCause(_:)`, `die(_:)`, `interrupt`, `interrupt(as fiberID:)`, `complete(with exit:)`, `completeSync(with exit:) -> Bool`, `complete(running effect:)`, `completeWith(_ effect:)`.

#### 11. `Queue<Element, Failure>` (Effect 4 Unified Queue + Mailbox)

Matches Effect 4's unified `Queue` (which absorbed `Mailbox`): supports typed terminal errors and graceful completion (`Done`).

```swift
extension Queue {
  public enum Strategy: Sendable {
    case suspend    // Backpressure: `offer` suspends when full
    case dropping   // Drops incoming item when full (returns false)
    case sliding    // Drops oldest buffered item when full
  }
}
```

* Constructors: `Queue.make(capacity:strategy:)`, `Queue.bounded(capacity:)`, `Queue.unbounded()`, `Queue.dropping(capacity:)`, `Queue.sliding(capacity:)`.
* Properties & queries: `capacity: Int`, `count: Effect<Int, Never, NoRequirements>`, `isEmpty`, `isFull`.
* Enqueue (`Enqueue` protocol): `offer`, `offerSync`, `offerAll`, `end`, `endSync`, `fail`, `failCause`, `failCauseSync`, `shutdown`.
* Dequeue (`Dequeue` protocol): `take` (fails with `Failure` on failure or `Done` on normal end), `takeAll`, `take(min:max:)`, `poll`, `peek`, `clear` (drains buffered items), `awaitTermination` (waits for termination; succeeds on `Done`, fails on non-`Done` terminal cause).
* Suspension on `offer` (`.suspend`) and `take` is fully interruptible without losing items or leaking continuations.

#### 12. `PubSub<Element>`

* Constructors: `PubSub.bounded(capacity:)`, `PubSub.unbounded()`, `PubSub.dropping(capacity:)`, `PubSub.sliding(capacity:)`.
* Operations: `publish`, `publishSync`, `publishAll`, `subscribe() -> ScopedEffect<Subscription<Element>, Never, NoRequirements>` (Effect 4 `Subscription` handle supporting `take`, `takeAll`, `poll`, `count`, automatically unsubscribing when its `Scope` closes), `shutdown`, `awaitShutdown`, `count`, `capacity`.

#### 13. `Semaphore` & `Latch`

Standalone types (matching Effect 4):

* **`Semaphore`:** `init(permits: Int)`, `Semaphore.make(permits:)`, `withPermits(_ count: Int, _ effect:)` (interruptible wait, uninterruptible acquire/release; preserves `effect`'s `Requirements`), `withPermitsIfAvailable(_ count: Int, _ effect:)`, `take(_ count: Int)`, `release(_ count: Int)`, `resize(permits: Int)`.
  * **`Semaphore.Partitioned<Key: Hashable & Sendable>`:** `init(permits: Int)`, `make(permits:)`, `withPermits(_ count: Int, forKey key: Key, _ effect:)`.
* **`Latch`:** `init(isOpen: Bool = false)`, `Latch.make(isOpen: Bool = false)`, `open`, `openSync`, `close`, `closeSync`, `release`, `wait`, `whenOpen(_ effect:)`.

#### 14. `Schedule<Output, Input, Failure, Requirements>`

Matches Effect 4's streamlined relative-duration `Schedule` design:

```swift
extension Schedule {
  public struct Metadata: Sendable where Input: Sendable, Output: Sendable {
    public let input: Input
    public let output: Output
    public let attempt: Int
    public let duration: Swift.Duration
    public let elapsed: Swift.Duration
  }
}
```

* Core step representation: `Schedule.fromStep`, `Schedule.toStep`, `Schedule.toStepWithSleep` (steps yield `(Output, Swift.Duration)` and terminate via `Done`).
* Constructors: `forever`, `recurs(_ count: Int)`, `once` (`recurs(1)`), `spaced(by duration:)`, `fixed(every duration:)`, `windowed(every duration:)`, `exponential(base duration:, factor: Double = 2.0)`, `fibonacci(base duration:)`, `linear(base duration:)`, `identity`, `unfold`, `fromDelay`, `cron(_ expression: String)` (Vixie cron semantics).
* Combinators (Effect 4 semantics with Swift argument labels):
  * `map`, `map(effect:)`, `tap`, `while` (predicate over `Schedule.Metadata`), `addDelay`, `modifyDelay`.
  * `jittered()` (fixed `0.8...1.2` multiplier via `Random` reference).
  * `max` (Effect 4 replacement for `intersect`), `min` (Effect 4 replacement for `union`), `concat` / `concatResult` (Effect 4 replacement for `andThen` / `andThenEither`).
  * `upTo(times: Int? = nil, duration: Swift.Duration? = nil)`, `during(_ duration:)`, `collectOutputs`.

---

## Authoring & Requirement Macros (`EffectMacros`)

Swift lacks generators, and running every sequential step through Swift `async/await` incurs continuation allocation and executor suspension overhead. `EffectMacros` provides clean `#effect { let foo = #yield(Foo.self) }` sequential authoring—with zero `yield in` closure boilerplate and zero `async` suspension overhead—plus sound requirement composition macros built on `swift-syntax 604.0.0+`.

### 1. Freestanding `#effect`, `#scoped`, `#scopedEffect`, and `#yield`

#### How Nested Macro Expansion Works in Swift 6.4

Swift expands nested freestanding expression macros **outer-first** (SE-0382), with two-phase type checking:

1. **Macro declarations:**
   ```swift
   // `#yield` is a real freestanding expression macro so Phase 1 resolves exact types and
   // provides full IDE autocomplete inside `#effect` / `#scoped` / `@EffectFn`:
   @freestanding(expression)
   public macro yield<E: Effectful>(_ effect: E) -> E.Success
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   @freestanding(expression)
   public macro yield<A, E: Error>(_ exit: Exit<A, E>) -> A
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   @freestanding(expression)
   public macro yield<K: ServiceKey>(_ key: K.Type) -> K.Service
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   @freestanding(expression)
   public macro yield<S: Sendable, Req>(_ tag: ServiceTag<S, Req>) -> S
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   @freestanding(expression)
   public macro yield<R: ReferenceKey>(_ reference: R.Type) -> R.Value
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   // Protocol-based `@Service` metatype overload (Phase 1 infers `any CartStore` for `#yield(CartStore.self)`;
   // Phase 2 resolves the exact `Provides*` requirement via `@Service`'s generated `__resolveYield` overload):
   @_disfavoredOverload
   @freestanding(expression)
   public macro yield<Service>(_ service: Service.Type) -> Service
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   // Primary `#effect` overload: pure inline `#effect { ... }` requires zero type annotations!
   @freestanding(expression)
   public macro effect<Success>(
     _ name: String? = nil,
     fileID: StaticString = #fileID,
     line: UInt = #line,
     _ body: () throws -> Success
   ) -> Effect<Success, Never, NoRequirements>
     = #externalMacro(module: "EffectMacros", type: "EffectGenMacro")

   // Full `#effect` overload: resolves `Failure` and `Requirements` from contextual return type
   // or explicit `failing:` / `requiring:` arguments:
   @_disfavoredOverload
   @freestanding(expression)
   public macro effect<Success, Failure: Error, Requirements>(
     _ name: String? = nil,
     failing: Failure.Type = Failure.self,
     requiring: Requirements.Type = Requirements.self,
     fileID: StaticString = #fileID,
     line: UInt = #line,
     _ body: () throws -> Success
   ) -> Effect<Success, Failure, Requirements>
     = #externalMacro(module: "EffectMacros", type: "EffectGenMacro")

   // `#scopedEffect` (returns `ScopedEffect<Success, Failure, Requirements>`) and
   // `#scoped` (opens & closes a scope, returning `Effect<Success, Failure, Requirements>`)
   // mirror the exact same overload pair.
   ```

2. **Phase 1 (Pre-expansion type checking):**
   * Swift checks `#effect`'s closure against `() throws -> Success` (accepting both throwing and non-throwing multi-statement closures without Swift 6 generic `throws(Failure)` conversion friction).
   * Inside the closure, every `#yield(CartStore.self)` and `#yield(expr)` type-checks against `macro yield(...)`, giving exact local variable types (`store: any CartStore`, `cart: Cart?`) and full Xcode/SourceKit autocomplete and jump-to-definition.
   * When `#effect` appears inside a function returning `Effect<Cart, LoadCartError, any ProvidesCartStore & ProvidesLogger>` (or a typed `let`), Swift binds `Success`, `Failure`, and `Requirements` directly from context; for unannotated inline effects with no requirements, the primary overload automatically selects `Effect<Success, Never, NoRequirements>`.

3. **Phase 2 (Outer-first expansion & full 3-channel verification):**
   * Because Swift expands outer macros first, `EffectGenMacro` receives the **unexpanded** `FreestandingMacroExpansionSyntax` for every `#yield(...)` inside `{ ... }`.
   * `EffectGenMacro` lowers every `#yield(...)` into a stack-safe CPS trampoline chain—completely eliminating `#yield(...)` before `YieldMacro` ever runs!
   * For `#effect` (non-scoped), every `#yield(expr)` lowers through `__resolveYield(expr)` constrained to `ScopeKind == Unscoped` (accepting unscoped `Effectful`, `Exit`, protocol `@Service` metatypes, `ServiceKey`, `ServiceTag`, and `ReferenceKey`—rejecting `ScopedEffect` at compile time in Phase 2!). For `#scoped` and `#scopedEffect`, `#yield(expr)` lowers through `__resolveScopedYield(expr)`, which additionally accepts `ScopeKind == Scoped` effects.
   * Every lowered `#yield(expr)` emits `.widen { $0 }`, so Swift's Phase-2 type checker verifies **all three channels** (`Success`, `Failure`, and `Requirements`):
     * Missing a required service protocol -> compile error at the exact `#yield(...)` call.
     * Wrong error type from `#yield(...)` or `throw` -> compile error at the exact line.
     * Yielding a `ScopedEffect` inside non-scoped `#effect` -> compile error guiding to `#scoped` / `#scopedEffect`.
     * Passing a non-`@Service` type to `#yield(Foo.self)` -> compile error because no `__resolveYield` overload exists for `Foo.Type`.
   * If a user accidentally calls `#yield(...)` **outside** `#effect`, `#scoped`, `#scopedEffect`, or `@EffectFn`, `YieldMacro` executes and emits a compile-time error diagnostic:
     `error: '#yield' may only be used inside '#effect', '#scoped', '#scopedEffect', or '@EffectFn'`.

#### Phase-2 Syntactic CPS Lowering Rules

`EffectGenMacro` transforms the closure body into a stack-safe CPS chain over internal `__gen*` trampoline combinators (`__genSuspend`, `__genFlatMap`, `__genSucceed`, `__genFail`, `__genCatch`, `__genEnsuring`, `__genLoop`), avoiding Swift `async` suspension:

| Swift Construct in `#effect` | Lowered Expansion |
| --- | --- |
| `let x = #yield(eff)` | `__resolveYield(eff).widen { $0 }.__genFlatMap { x in <rest> }` (evaluating nested `#yield` calls in strict left-to-right order via temporary bindings `__yield_0`, `__yield_1`) |
| `let s = #yield(CartStore.self)` | `__resolveYield(CartStore.self).widen { $0 }.__genFlatMap { s in <rest> }` (matches `@Service`'s generated `__resolveYield(_: (any CartStore).Type)` or `ServiceKey` overload) |
| `let r = #yield(MyRef.self)` | `__resolveYield(MyRef.self).widen { $0 }.__genFlatMap { r in <rest> }` (matches `ReferenceKey` overload) |
| `return expr` (or implicit trailing expression) | `Effect.__genSucceed(expr)` (after lifting any `#yield(...)` inside `expr`) |
| `throw err` | `Effect.__genFail(err)` |
| `guard cond else { <exit> }; <rest>` | `guard cond else { <lowered exit> }; return <lowered rest>` (with any `#yield(...)` in `<cond>` lifted beforehand) |
| `if cond { <t> } else { <f> }; <rest>` | Direct branch returns if `<rest>` is empty; otherwise defines join continuation `let __k = { ... <lowered rest> }` invoked at branch exits. |
| `switch expr { ... }; <rest>` | Same join-continuation lowering as `if`/`else`. |
| `for x in seq { <body> }` containing `#yield` | Lowered to `Effect.__genForEach(seq) { x in <lowered body> }` with `break`/`continue`/`return` encoded via `__LoopControl`, running iteratively on the trampoline in `O(1)` stack space. |
| `while cond { <body> }` / `repeat { <body> } while cond` containing `#yield` | Lowered to `Effect.__genWhile` / `Effect.__genRepeatWhile` trampoline loops supporting `break`, `continue`, and early `return`. |
| `for`/`while` with **no** `#yield`, `return`, or `throw` | Left untouched as native Swift loops at zero overhead. |
| `do { <tryBody> } catch { <catchBody> }` | `<lowered tryBody>.__genCatch { error in <lowered catchBody> }`. |
| `defer { <cleanup> }` | Wraps remaining block in `.__genEnsuring(Effect.sync { <cleanup> })` (lowering `<cleanup>` if it contains `#yield`). |
| `var x = init` mutated across a `#yield` boundary | Lifted into a fiber-confined `let __box_x = __FiberBox(init)` (inferred type from initializer or explicit annotation) so Swift 6 strict concurrency accepts mutations across `@Sendable` CPS closures with zero race risk. |
| Optional `name` argument (`#effect("loadCart")`) | Wraps the expanded effect in `.__genWithSpan("loadCart", fileID: ..., line: ...)` for Cause stack/span annotations. |

#### Compile-Time Diagnostics for Unsupported Constructs

`EffectGenMacro` emits explicit Swift compiler diagnostics (never silent miscompilation) for constructs that cannot be lowered safely:
* `#yield(...)` outside `#effect` / `#scoped` / `#scopedEffect` / `@EffectFn` -> error diagnostic from `YieldMacro`.
* `#yield(...)` inside a nested closure passed to an unrelated function (e.g., `items.map { #yield(f($0)) }`) -> diagnostic recommending `Effect.forEach(items)` or a `for` loop.
* Mutating a `var` declared *outside* `#effect` across a `#yield` -> diagnostic recommending `Ref` or a local `var`.
* Using `await` directly inside `#effect` -> diagnostic recommending `#yield(Effect.async { ... })`.
* Labeled `break`/`continue` across nested loops (if unsupported in v1) -> explicit diagnostic with rewrite suggestion.

### 2. Attached `@EffectFn` Body Macro

Leveraging **SE-0415 (`@attached(body)`)**—stable in Swift 6.4 for functions, initializers, and computed properties—`@EffectFn` provides direct parity with Effect 4's `Effect.fn` and `Effect.fnUntraced` while eliminating redundant string identifiers:

```swift
@attached(body)
public macro EffectFn(_ name: String? = nil)
  = #externalMacro(module: "EffectMacros", type: "EffectFnMacro")

/// `@EffectFn(span: .none)`: the same authoring, with no span (`Effect.fnUntraced`).
@attached(body)
public macro EffectFn(span: EffectFnSpan)
  = #externalMacro(module: "EffectMacros", type: "EffectFnMacro")

public enum EffectFnSpan: Sendable {
  /// The function's effect runs in no span.
  case none
}
```

```swift
@EffectFn
public func loadCart(id: String) -> Effect<Cart, LoadCartError, any ProvidesCartStore & ProvidesLogger> {
  let store = #yield(CartStore.self)
  let logger = #yield(Logger.self)
  #yield(logger.info("loading \(id)"))
  let cart = #yield(store.find(id: id).mapError(LoadCartError.store))
  guard let cart else {
    throw LoadCartError.notFound(id: id)
  }
  return cart
}
```

* **Automatic identifier derivation:** When `@EffectFn` is written bare with no argument, `EffectFnMacro` derives the span identifier from the module name (extracted from `#fileID`), any enclosing nominal type names in `context.lexicalContext`, and the function name—e.g., `CartFeature::loadCart` or `CartFeature::CartController.loadCart`—so renaming a function never leaves a stale string behind.
* **Explicit override:** `@EffectFn("customSpanName")` overrides the derived identifier when matching an exact telemetry span or TypeScript `Effect.fn("loadCart")` name.
* **Span opt-out:** `@EffectFn(span: .none)` keeps the authoring syntax for hot-path helpers and emits no span, as Effect 4's `Effect.fnUntraced`: the body becomes an unnamed `#effect { … }` (or `#scopedEffect { … }`). It is spelled with a label so it stays distinct from bare `@EffectFn`, whose omitted `nil` name means "derive the span name".
* `@EffectFn` inspects the function's return type (`Effect` vs. `ScopedEffect`) and rewrites the function body directly into `#effect(<spanName>) { <original body> }` (or `#scopedEffect(<spanName>) { ... }`), where Swift's return-type annotation supplies exact `Success`, `Failure`, and `Requirements`.

### 3. `@Service`, `@Layer`, `#mergeLayers`, `#provide`, and `#provideService`

* **`@Service(_ id: String? = nil)`** (`@attached(peer, names: prefixed(Provides), suffixed(Service), named(__resolveYield))` + `@attached(extension, ...)`):
  * On a `protocol` (primary Swift idiom): generates `Provides<Name>` with unforgeable `ServiceWitness<<Name>Service>`, `<Name>Service: ServiceKey`, `__resolveYield(_: (any <Name>).Type)`, and `extension <Name>` helpers (`asLayer()`, `static func layer(...)`).
  * On a `struct` (lightweight value/config service): generates `Provides<Name>`, `extension <Name>: ServiceKey`, and `asLayer()` / `layer(...)` helpers.
  * When `id` is omitted, derives `"<ModuleName>::<TypeName>"` automatically (matching `@EffectFn`'s derived identifier style); an explicit string (`@Service("shop/CartStore")`) pins the exact service ID for cross-language CoreScript parity.
* **`@Layer`** (`@attached(member, ...)`): Applied to `struct AppLayer: ProvidesA, ProvidesB {}` (coexisting cleanly with `public struct Layer<Out, Failure, In>` in Swift 6.4), synthesizes unforgeable witness storage and a compile-time-checked static `AppLayer.make(_:_:...) -> Layer<AppLayer, E, RIn>` builder.
* **`#mergeLayers(as: (any ProvidesA & ProvidesB).self, layerA, layerB)`**: Freestanding macro synthesizing a local unforgeable struct for inline horizontal layer merging without declaring a named `@Layer` struct.
* **`#provideService(CartStore.self, impl, to: effect, remaining: (any ProvidesLogger).self)`** and **`#provide(layer, as: (any ProvidesCartStore).self, to: effect, remaining: (any ProvidesLogger).self)`**: Freestanding macros for sound partial service/layer elimination across module boundaries. `#provide` names the services the layer provides in `as:`; `#provide(layer, to: effect)` provides a layer that covers every requirement.

---

## Testing Support (`EffectTesting`)

`EffectTesting` mirrors Effect 4's `effect/testing/TestClock` module and makes concurrent, time-dependent Swift code completely deterministic and fast. (If CoreScript later requires a low-level compile-target testing harness, it can be added alongside it as `CoreEffectTesting`.)

### `TestClock` & `TestExecutor`

* **`TestExecutor`:** A deterministic single-threaded `SerialExecutor & TaskExecutor` that queues all Swift Concurrency jobs submitted by fibers running under it. It exposes `drainUntilQuiescent()`, executing queued jobs until every live fiber registered with the test runtime has either completed or suspended on an external waiter (e.g., `TestClock.sleep`, `Deferred.awaitValue`, `Queue.take`).
* **`TestClock`:**
  * `TestClock.layer(initialTime: Instant = .epoch)` replaces `References.Clock` in `Context` (while capturing the live clock for optional live escapes).
  * `Clock.currentTime`, `Clock.currentTimeMilliseconds`, and `Clock.sleep(for:)` automatically read and schedule against virtual time when `TestClock.layer()` is active.
  * `TestClock.advance(by duration: Swift.Duration) -> Effect<Void, Never, NoRequirements>`:
    1. Drains `TestExecutor` until all fibers are quiescent.
    2. Pops and wakes sleepers in chronological virtual-time order up to `currentTime + duration`, draining `TestExecutor` to quiescence between each wake-up timestamp (so chained sleeps like `Schedule.spaced(by: .seconds(1))` fire at exact virtual ticks `1s`, `2s`, `3s`).
    3. Advances `currentTime` to the target time and performs a final quiescence drain.
  * `TestClock.setTime(to instant:)`: jumps virtual time directly to `instant` with the same chronological wake-up semantics.
* **`TestRandom`:** Deterministic seeded PRNG (`TestRandom.layer(seed:)` / `feedInts` / `feedDoubles` / `feedBooleans`).
* **`TestLogger`:** Captures structured log entries (`level`, `message`, `annotations`, `spans`, `cause`) in memory for assertions.
* **Swift Testing (`import Testing`) integration:**
  ```swift
  @Test func retriesWithExponentialBackoff() async throws {
    try await runEffectTest(
      #effect(failing: TransientError.self) {
        let attempts = #yield(Ref.make(0))
        let fiber = #yield(
          #effect(failing: TransientError.self) {
            let n = #yield(attempts.updateAndGet { $0 + 1 })
            if n < 3 { throw TransientError() }
            return "ok"
          }
          .retry(.exponential(base: .seconds(1)))
          .forkChild()
        )
        #yield(TestClock.advance(by: .seconds(1)))
        #expect(#yield(attempts.get) == 2)
        #yield(TestClock.advance(by: .seconds(2)))
        let value = #yield(fiber.join)
        #expect(value == "ok")
      }
    )
  }
  ```

---

## Deviation Ledger (Swift vs. Effect 4.1.7 TypeScript)

Per Principle 8 (*Project the API, own the implementation*) and Principle 6 (*Be native on every platform*), Effect 4.1.7 semantics are the default and every intentional Swift adaptation is recorded here:

| Area | Effect 4.1.7 (TypeScript) | Swift Projection (`Effect` / `CoreEffect`) | Reason |
| --- | --- | --- | --- |
| **Module naming (`Core*` vs. high-level)** | Single JS package surface (`effect`). | Low-level erased compile target is `CoreEffect` (`CoreEffect::Effect`, `CoreEffect::Worker`, `CoreEffect::Generator`); high-level Swift API is `Effect` (`Effect::Effect`, `EffectTesting`, `EffectMacros`). Disambiguated via Swift 6.4 module selectors (`::`) when imported together. | Classic Apple framework convention (`CoreFoundation`/`Foundation`, `CoreGraphics`/`SwiftUI`) keeps user-facing Swift imports clean while giving the CoreScript compiler plain, unprefixed names inside `CoreEffect`. |
| **Swift API Design Guidelines alignment** | `*Unsafe` suffixes for synchronous non-effectful operations (`makeUnsafe`, `pollUnsafe`, `offerUnsafe`); `Option` naming (`serviceOption`, `timeoutOption`, `findErrorOption`); `get*` / `to*` / `Millis` / `Id` names (`getCause`, `toResult`, `currentTimeMillis`, `fiberId`); `Effect.async` for callbacks. | Uses Swift `init` for memory-safe synchronous allocation (`Ref(_:)`, `Deferred()`, `Semaphore(permits:)`, `Latch(isOpen:)`, `ManagedRuntime(layer:)`) and `*Sync` / `poll()` for eager operations; Swift `Optional`/`nil` naming (`optionalService`, `timeoutOrNil`, `asOptional`, `firstError`); grammatical properties and prepositional labels (`cause`, `result`, `currentTimeMilliseconds`, `fiberID`, `sleep(for:)`, `fork(in:)`, `providing(_:)`); nested types (`Queue.Strategy`, `Schedule.Metadata`, `Cause.Annotations`); `Effect.async` for Swift `async/await` and `Effect.callback` for callback APIs. | Principle 6 (*Be native on every platform*) and the [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/): in Swift, `unsafe` is reserved strictly for memory unsafety, `Optional` replaces `Option`, and call sites read like natural Swift phrases. |
| **Protocol-based services & `Effectful`** | Services are structural interfaces + `Context.Service` values (`CartStore.liveLayer` conventions); `Effect` is a single covariant interface. | `@Service` attaches primarily to Swift `protocol`s (with concrete conformers constructing layers via `SQLiteCartStore().asLayer()` / `SQLiteCartStore.layer(...)` instead of `CartStore.liveLayer`); `Effect` and `ScopedEffect` share combinators via `protocol Effectful` parameterized by `ScopeKind` (`Unscoped` / `Scoped`). | Swift protocols + conformances are idiomatic for dependency inversion and testing; `Effectful` eliminates combinator duplication across `Effect`, `ScopedEffect`, and custom user effect types while keeping scope elimination sound. |
| **Variance & encoding of `Requirements` (`R`)** | Covariant union type `CartStore \| Logger` with `never` for no requirements and `Exclude<R, ROut>` for partial provision. | Contravariant protocol composition `any ProvidesCartStore & ProvidesLogger` with `NoRequirements` (`Any`) for no requirements; unforgeable `ServiceWitness<Tag>`; `@Layer` / `#mergeLayers` / `#provideService` for multi-service merging and partial elimination; orthogonal `ScopedEffect` for `Scope`. | Swift's nominal type system has protocol composition (`any A & B`, dual to unions) instead of structural union types or `Exclude<R, ROut>`. Contravariant protocol composition preserves full static requirement checking, commutativity, and deduplication natively in `swiftc`. |
| **Multi-error union inference** | `Effect<A, E1 \| E2, R>` automatically forms a union of distinct errors. | Distinct concrete error types in the same `#effect` either map into a sum enum (`.mapError`) or widen to `any Error`. | Swift has no structural union types; a single concrete `Failure: Error` (or `any Error`) is required. |
| **Default generic arguments** | `Effect<A, E = never, R = never>` omits trailing type arguments. | `Effect<Success, Failure, Requirements>` specifies all 3 parameters, supplemented by `PureEffect<A>` and `IOEffect<A, E>` aliases. | Swift structs do not support default generic type arguments. |
| **`dual` (data-first / data-last) & `pipe`** | Functions use runtime `dual` for both `Effect.map(eff, f)` and `pipe(eff, Effect.map(f))`. | Idiomatic Swift fluent methods (`eff.map(f)`) plus static constructors (`Effect.succeed`, `Effect.all`). | Swift's method-chaining syntax replaces `pipe` natively with zero runtime dispatch overhead. |
| **Sequential authoring (`Effect.gen`)** | JavaScript `function*` generators with `yield*`. | `#effect { let x = #yield(...) }` and bare `@EffectFn` (auto-deriving `Module::funcName`) Swift macros lowered to CPS trampoline chains (plus `CoreEffect::Generator` for compiled TS). | Swift has no language-level generators; outer-first macros provide equivalent readability and zero `async` overhead. |
| **`Option` / `Result` / `Duration`** | Custom `Option`, `Result`, `Duration` modules. | Uses Swift standard library `Optional<T>`, `Swift.Result<Success, Failure>`, and `Swift.Duration` directly (with extension helpers matching Effect's vocabulary). | Principle 6 (*Be native on every platform*): native Swift standard library types interoperate seamlessly with Swift APIs and SwiftUI. |
| **Error constraint** | `E` is unconstrained (`unknown`). | `Failure: Error` in `Effect<Success, Failure, Requirements>`; unconstrained `CoreEffect::Box` in `CoreEffect`. | Integrates cleanly with Swift `Error` / `throw` in hand-written Swift while preserving arbitrary JS error values in `CoreEffect`. |
| **Default scheduler** | Single-threaded JS event loop. | Swift cooperative thread pool by default in `Effect`; single-threaded `CoreEffect::FIFOExecutor` for CoreScript domains and `TestExecutor` for tests. | Principle 6: native Swift apps expect multi-core Swift Concurrency; CoreScript domains opt into exact JS single-threaded FIFO turn order. |
| **Merging layers of different failure or input types** | `Layer.mergeAll` unions the layers' errors (`E1 \| E2`) and requirements (`R1 \| R2`). | `@Layer` / `#mergeLayers` take one `Failure` and one `In`; a layer is brought to them with `widenFailure()` (from `Never`) and `widen { $0 }` (requirements), at the call site. | Swift has no union types. Generated overloads covering every per-layer failure pattern were measured (2^N overloads) and rejected in favor of two explicit, predictable operations that mirror `Effect.widen`. |
| **Partial `#provide` names the layer's services** | `Effect.provide(layer)` removes `ROut` from `R` with `Exclude<R, ROut>`. | `#provide(layer, as: (any ProvidesCartStore).self, to: effect, remaining: …)`. | A macro sees only syntax and cannot read which services an arbitrary layer expression provides, and Swift cannot check "requirements ⊆ layer output ∪ remaining" without naming them. The Rust projection lists them the same way. |

---

## Verification & Acceptance Criteria

The implementing agent executes inside `github:corescript/core-effect-swift`, treats upstream `effect@4.1.7` (`ddc5b589c6cb1e77b9e0ea6deaf8b9279b2d7050`) as the behavioral oracle, and must satisfy all six verification gates:

### 1. Upstream Effect 4.1.7 Behavioral Test Suite & Cross-Runtime Conformance (Swift Testing)

Port and pass core behavioral test cases from Effect 4.1.7's runtime test suite across every module in scope, and execute the shared cross-runtime conformance scenarios from `github:corescript/core-effect-conformance` (shared across `core-effect-swift`, `core-effect-ts`, and `core-effect-rs`, verified against pinned `effect@4.1.7`):
* **`Cause` & `Exit`:** flat `reasons` ordering, `combine`, `mapError` preserving `.defect`/`.interruption`, recovery rules (`failure + interruption` recoverable vs. `failure + defect` bypassing typed `catch`/`retry`), `sandbox`/`unsandbox`.
* **`Effect`, `ScopedEffect`, `Effectful`, & `Fiber`:** lazy evaluation, stack safety (100,000+ chained `flatMap`s and trampoline loops without stack overflow), shared `Effectful` combinators on `Effect`, `ScopedEffect`, and custom `Effectful` types, `forkChild` parent-exit supervision, `forkScoped`/`fork(in:)`, `forkDetached`, `uninterruptible`/`interruptible`/`uninterruptibleMask` nested restoration, `disconnect`, `ensuring`/`onExit`/`onInterrupt`/`onError` ordering, `acquireUseRelease` release guarantees under failure/defect/interruption, `Effect.all` & `Effect.race` sibling interruption and bounded concurrency.
* **`Scope`:** LIFO finalizer ordering, finalizer registration on an already-closed scope running immediately, `.sequential`/`.parallel`/`.parallelN` strategies, combined causes across failing finalizers.
* **`Context`, `Requirements`, & `Layer`:**
  * Compile-time requirement enforcement tests (positive & negative compile-fail tests): missing service protocol rejected at `#yield`, running unprovided `Effect` rejected at `Effect.run`, missing service in `@Layer` / `#mergeLayers` rejected, missing service in `ManagedRuntime.run` rejected, order independence (`any A & B` <-> `any B & A`), deduplication, partial provision via `#provideService` / `#provide`, `ServiceWitness<Tag>` unforgeable from external test module, protocol-based `@Service` conformers working across module boundaries.
  * Runtime behavior: `Service` and `Reference` inheritance across forks, `locally` scoping, `Layer.effect` scoped resource release on `ManagedRuntime.dispose()`, `MemoMap` sharing across diamond dependencies and nested `providing`, `local: true` and `Layer.fresh` isolation, `Layer.catchCause` fallback, lazy deduplicated build under concurrent `ManagedRuntime.run`.
* **External Swift Concurrency bridge:** cancelling a Swift `Task` awaiting `runtime.run(effect)` triggers Effect interruption, waits for uninterruptible regions and async finalizers (`Task.sleep` inside `ensuring`) to complete cleanly without throwing premature `CancellationError` inside the finalizer.
* **`TestClock` & `Schedule`:** virtual-time sleeps, chained sleeps, `timeout(after:)`, `retry` with `exponential`/`spaced`/`fixed`/`fibonacci`/`jittered`/`upTo`/`while`/`max`/`min`/`concat`, zero wall-clock wait time for hour-long virtual schedules.
* **Concurrency Primitives:** `Ref`, `SynchronizedRef`, `Deferred`, `Queue` (all 3 strategies `.suspend`/`.dropping`/`.sliding`, backpressure wake-up, interruptible blocked `take`/`offer`, `end`/`Done` vs. `fail` termination), `PubSub`, `Semaphore` (including `Partitioned`), `Latch`.

### 2. CoreScript Compiler-Target Parity Tests (`CoreEffect`)

* Hand-crafted `CoreEffect::Generator` state-machine tests exercising `CoreEffect::Effect.gen` with `next`, `throw`, `return`, and `finally` unwinding.
* Multi-fiber workloads on `CoreEffect::FIFOExecutor` and `CoreEffect::Worker`, asserting exact single-threaded FIFO turn ordering matching JavaScript/Node job queue semantics.
* Bidirectional interop between `CoreEffect::Effect` and typed `Effect::Effect<Success, Failure, Requirements>` using Swift 6.4 module selectors (`::`), including `CoreEffect::TypeMismatchDefect` on mismatched boundary assertions.

### 3. Macro Expansion, Control-Flow & Diagnostic Tests (`EffectMacros`)

* `SwiftSyntaxMacrosTestSupport` snapshot tests for `#effect`, `#scoped`, `#scopedEffect`, `#yield`, `#mergeLayers`, `#provide`, `#provideService`, `@EffectFn` (both bare auto-derived `Module::funcName` and explicit override), `@Service` (both `protocol` and `struct`, bare and explicit ID), and `@Layer`.
* End-to-end compile-and-run tests for every lowered construct: sequential `#yield`, nested `#yield` left-to-right evaluation order, `guard`, `if`/`else` with and without join continuation, `switch`, `for`/`while`/`repeat-while` with `break`/`continue`/`return`, `do`/`catch`, `defer`, `var` mutated across `#yield`, `throw`, typed error and requirement checking, `any Error` widening, and span/location capture.
* Negative diagnostic tests confirming clear compile-time errors for: `#yield` outside `#effect`/`@EffectFn`, `#yield` inside a nested closure, external `var` mutation across `#yield`, `await` inside `#effect`, and `ScopedEffect` inside non-scoped `#effect`.

### 4. Concurrency Safety & Stress Tests

* Clean build under Swift 6.4 strict concurrency mode with **zero warnings**.
* Thread Sanitizer (`swift test --sanitize=thread`) stress tests covering cancellation storms, high-contention `Queue`/`PubSub`/`Ref`/`Semaphore`/`Deferred`/`FiberMap` workloads, and concurrent `ManagedRuntime` startup/disposal.

### 5. Performance Benchmarks

Measure and record baseline timings (in release `-O` builds) comparing:
* 1,000,000-step pure loop via `#effect` macro CPS chain vs. `CoreEffect::Generator` state machine vs. equivalent Swift `async/await` baseline.
* Fiber fork + join latency on Swift Cooperative Pool vs. `CoreEffect::FIFOExecutor`.

### 6. End-of-Implementation Workbench Preview: Runnable Example Program

As a standing Workbench rule for `github:corescript/core-effect-swift` (codified in [policies/workbench-preview.md](../policies/workbench-preview.md) and the repository's `AGENTS.md` preview contract), **every implementation ends with a runnable example program written using the newly implemented public API**. Unit tests verify correctness, whereas an example program written strictly as an outside consumer is the primary artifact for human evaluation of library ergonomics, type inference, readability, and runtime behavior.

For `CS-0001`, ship and run `Examples/CartDemo` (`swift run CartDemo`) importing only the public `Effect` module (no `@testable import` or `CoreEffect` internals), demonstrating:
* Protocol-based `@Service` declarations (e.g., `CartStore`, `InventoryClient`, `Logger`) with concrete conformers, `@Layer` / `#mergeLayers` composition, and `ManagedRuntime` startup/disposal with observable LIFO release of `Layer.effect`-scoped resources.
* Sequential authoring with `#effect`, `#yield`, bare `@EffectFn`, and `#scoped` exercising statically typed `Success`, `Failure`, and `Requirements` (including partial provision via `#provideService` or `#provide`) as well as a custom `Effectful` value using shared combinators.
* Structured concurrency (`Effect.all`, `Effect.race`, `forkChild`) alongside concurrency primitives (`Ref`, `Queue`, `Deferred`).
* Transient-failure retry and timeout handling with `Schedule`, plus structured interruption showing uninterruptible `ensuring` / `onInterrupt` cleanup running to completion.
* Clear, human-readable console output covering the happy path, typed failure + retry recovery, cancellation + finalizer cleanup, and graceful shutdown — paired with a companion `EffectTesting` test running the same domain effects deterministically under `TestClock`.

---

## Alternatives Considered

### Dropping `Requirements` (`R`) from Swift's `Effect` Type

Omitting `Requirements` (a 2-parameter `Effect<Success, Failure>` with runtime-only `Context` lookup) would avoid protocol compositions and layer-merging macros, but sacrifices one of Effect's core guarantees—Principle 4 (*Make contracts explicit*) and Principle 3 (*Make trust mechanical*)—in hand-written Swift applications. Contravariant protocol composition (`any ProvidesA & ProvidesB`) with unforgeable `ServiceWitness<Tag>` restores compile-time missing-dependency checking natively in Swift 6.4 while keeping `Requirements` zero-cost at runtime.

### Parameter-Pack `Requirements<each S>` Instead of Protocol Composition

Representing requirements as a variadic pack `Req<CartStore, Logger>` cannot deduplicate repeated services (`Req<CartStore, CartStore>`), is order-sensitive (`Req<A, B> != Req<B, A>`), and cannot compute subset checks (`Req<A>` inside `Req<A, B>`). Contravariant protocol composition (`any ProvidesA & ProvidesB`) gets commutativity, associativity, deduplication, and subset widening directly from Swift's type checker.

### Closure-Parameter `#effect { yield in ... }` Instead of `#effect { #yield(...) }`

Passing a `yield` handle parameter into `#effect { yield in ... }` adds parameter noise to every effect block and every `@EffectFn` body. Using a nested freestanding `#yield(...)` macro takes advantage of Swift's outer-first macro expansion: Phase 1 still gives full type inference and IDE autocomplete for `#yield(...)`, Phase 2 erases `#yield(...)` cleanly into CPS trampoline steps, and using `#yield(...)` outside an effect block produces a direct compile-time diagnostic.

### Conforming `Exit`, `Cause`, `Layer`, and `Schedule` to `Effectful`

Because Swift lacks higher-kinded types, conforming strict value types (`Exit`, `Cause`) or recipe/policy types (`Layer`, `Schedule`) to `Effectful` would collide on `.map` / `.catch` return types (`Exit.map` eagerly returns `Exit`, whereas `Effectful.map` returns a lazy `Effect`). Limiting `Effectful` to lazy effect computations (`Effect`, `ScopedEffect`, and custom user effect types, differentiated by `ScopeKind`) shares the full combinator surface cleanly while keeping `Exit`, `Cause`, `Layer`, and `Schedule` crisp and unambiguous.

### Custom Fiber Interpreter Loop Instead of Swift Structured Concurrency

Building a bespoke fiber scheduler and bytecode/closure interpreter in Swift would duplicate Swift's cooperative thread pool, lose native Xcode/Instruments task diagnostics, fight `@MainActor` / `TaskExecutor` integration, and require a heavier bridge for Swift `async` SDK calls. Building directly on Swift Structured Concurrency—while keeping pure steps on a synchronous stack-safe trampoline inside each fiber's `Task`—gives native Swift Concurrency integration without paying `async` suspension overhead on pure steps.

### Single Unified Type Instead of Two Layers

Having CoreScript compile directly to the high-level `Effect<Success, Failure, Requirements>` Swift API would force the CoreScript Swift printer to synthesize Swift `Error` conformances for arbitrary JS error values, synthesize requirement protocol witnesses already checked by TypeScript, and satisfy Swift `Sendable` constraints on single-threaded JS reference objects—reintroducing the double type-checking problem that `VISION.md` explicitly eliminates. Separating `CoreEffect` (erased compiler target) from `Effect` (typed Swift surface) over one shared runtime engine lets both audiences have the exact API they need.

---

## Future Directions

Follow-up proposals will build directly on `CS-0001`, alongside its companion TypeScript projection ([Proposal 0002](0002-typescript-effect-projection.md), `github:corescript/core-effect-ts`) and sibling Rust projection (`github:corescript/core-effect-rs`):

* **`Stream`, `Sink`, and `Channel`:** Effect 4 pull-based streaming (`Pull`, `Done`) and bidirectional `AsyncSequence` interop.
* **`Schema`:** Typed codecs, validation, structural equality, and Swift `Codable` / macro integration.
* **CoreScript UI (`Program`) & SwiftUI/UIKit/AppKit Integration:** Elm Architecture `Program` runtime in Swift with `@Observable` / SwiftUI bindings so hand-written SwiftUI apps can adopt CoreScript UI's architecture before compiling from TypeScript.
* **Platform Services (`HTTP`, `SQL`, `FileSystem`, `Keychain`):** Apple-native service layers over `URLSession`, SQLite, Foundation, and Security.
* **Kotlin & C# Projections:** Applying the same two-layer pattern (erased compiler runtime + idiomatic typed host surface) and shared `core-effect-conformance` suite alongside `core-effect-swift`, `core-effect-ts`, and `core-effect-rs` when Android and Windows targets begin.
