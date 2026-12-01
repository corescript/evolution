---
id: proposal.0001
title: Swift-First Effect Projection
authors: [Mark Malstrom]
status: draft
pull-request: "https://github.com/corescript/evolution/pull/5"
supersedes: []
---

# CS-0001: Swift-First Effect Projection

* **Proposal:** CS-0001 (`proposal.0001`)
* **Author(s):** Mark Malstrom
* **Status:** Draft
* **Repository:** `github:corescript/core-effect-swift`
* **Target:** Swift 6.4+ (`swift-tools-version: 6.4`; macOS, iOS, tvOS, visionOS, watchOS, Linux)
* **Pinned Upstream Specification:** `effect@4.1.7` (commit `ddc5b589c6cb1e77b9e0ea6deaf8b9279b2d7050`, `Effect-TS/effect`)
* **Companion & Sibling Projections:**
  * [Proposal 0002: TypeScript-First Effect Projection](0002-typescript-effect-projection.md) (`github:corescript/core-effect-ts`) — JS/TS runtime and CoreScript `@corescript/std` contract.
  * [Rust-First Effect Projection](https://github.com/corescript/core-effect-rs/blob/main/proposals/0001-rust-effect-projection.md) (`github:corescript/core-effect-rs`) — Rust 2024 / Tokio projection (`core_effect` facade over `effect_rt`, `effect_std`, `effect_macros`, `effect_testing`), governed independently in its own repository because CoreScript does not currently plan to target Rust.
* **Implementation:** Pending

## Introduction

This proposal specifies a **Swift-first projection of Effect 4** (`CoreEffect`, developed in `github:corescript/core-effect-swift`) that serves two roles from a single runtime implementation:

1. **A first-class Swift library** for writing native Apple applications today—before the CoreScript compiler exists—using the same Effect architecture (`Effect<Success, Failure, Requirements>`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `ManagedRuntime`, structured concurrency, and deterministic `TestClock` testing) that CoreScript applications use.
2. **The Swift runtime side of `@corescript/std`**, exposing a low-level erased runtime layer (`CoreEffectRuntime`) that CoreScript's Swift backend compiles TypeScript `Effect` code directly against.

Writing Swift applications against this projection now lets us validate the architecture on real products and makes migrating those applications to CoreScript mechanical, because the architecture, service boundaries, typed failures, statically checked requirements, resource lifetimes, and runtime semantics are already identical.

### Relationship to `VISION.md` and Sibling Projections

This proposal follows Principles 3–8 of [VISION.md](../VISION.md) and introduces two deliberate refinements to the initial sketch there:

1. **Native Swift ownership of `@corescript/std`'s Effect core.** `VISION.md` sketched `@corescript/std` as TypeScript compiled to Swift by the CoreScript compiler. Instead, this proposal owns the Swift implementation of the Effect core natively in Swift (`github:corescript/core-effect-swift`), while [Proposal 0002](0002-typescript-effect-projection.md) (`github:corescript/core-effect-ts`) owns the TypeScript/JavaScript projection and compiler intrinsic manifest (`corescript-intrinsics.json`) for web and server targets. Alongside them, `github:corescript/core-effect-rs` applies the exact same two-layer architecture (`effect_rt` + `effect_std` / `effect_macros` / `effect_testing`, distributed via `core_effect`) to Rust and Tokio; because CoreScript does not currently plan to target Rust, `core-effect-rs` is governed independently in its own repository while staying semantically aligned. All three projections pin the same upstream `effect@4.1.7` oracle (`ddc5b589c6cb1e77b9e0ea6deaf8b9279b2d7050`) and share cross-runtime behavioral parity. This simplifies the compiler, eliminates translating Effect's own runtime machinery through TypeScript, and makes the architecture consistent across Swift, TypeScript, and Rust today.
2. **Fibers built directly on Swift Structured Concurrency.** Rather than building a custom bytecode/interpreter fiber loop in Swift, fibers run directly on Swift Concurrency (`Task`, `TaskGroup`, `TaskLocal`, and custom `SerialExecutor` / `TaskExecutor`), paired with a synchronous stack-safe trampoline for pure steps and Swift macros (`#effect` / `#yield` / `@EffectFn`) that lower sequential code without Swift `async` suspension overhead. CoreScript's single-threaded JavaScript execution order is preserved by running compiled CoreScript domains on a deterministic FIFO `SerialExecutor` / `TaskExecutor`.

### Scope

This proposal covers the **Effect 4 core foundation**:

* Core execution & errors: `Effect<Success, Failure, Requirements>`, `ScopedEffect<Success, Failure, Requirements>`, `Cause`, `Exit`, `Fiber`, `Scope`, `Runtime`, `ManagedRuntime`
* Dependency injection & ambient state: `Context`, `ServiceKey`, `ServiceWitness`, `ReferenceKey`, `Layer<Out, Failure, In>`
* Time, scheduling & observability: `Clock`, `Scheduler`, `Random`, `Logger`, `Schedule`
* Concurrency primitives: `Ref`, `SynchronizedRef`, `Deferred`, `Queue`, `PubSub`, `Semaphore`, `Latch`, `FiberSet`, `FiberMap`, `FiberHandle`
* Authoring & requirement macros: `#effect`, `#scoped`, `#scopedEffect`, `#yield`, `#mergeLayers`, `#provide`, `#provideService`, `@EffectFn`, `@Service`, `@Environment`
* Testing utilities: `TestClock`, `TestExecutor`, `TestRandom`, `TestLogger`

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

With this proposal, the same feature written by hand in Swift preserves **all three channels**—`Success`, `Failure`, and `Requirements`—checked statically by the Swift 6.4 compiler:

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
public struct CartStore: Sendable {
  public var find: @Sendable (_ id: String) -> Effect<Cart?, StoreError, NoRequirements>
}

@EffectFn("loadCart")
public func loadCart(id: String) -> Effect<Cart, LoadCartError, any ProvidesCartStore> {
  let store = #yield(CartStore.self)
  let cart = #yield(store.find(id).mapError(LoadCartError.store))
  guard let cart else {
    throw LoadCartError.notFound(id: id)
  }
  return cart
}
```

Or written inline as an expression using `#effect` and `#yield`:

```swift
let loadCart: @Sendable (String) -> Effect<Cart, LoadCartError, any ProvidesCartStore> = { id in
  #effect("loadCart") {
    let store = #yield(CartStore.self)
    let cart = #yield(store.find(id).mapError(LoadCartError.store))
    guard let cart else {
      throw LoadCartError.notFound(id: id)
    }
    return cart
  }
}
```

Trying to run `loadCart(id: "42")` with `Effect.run` without providing `CartStore` **does not compile**. Providing a `CartStore` layer produces `Effect<Cart, LoadCartError, NoRequirements>`, which does compile and run:

```swift
let runnable: Effect<Cart, LoadCartError, NoRequirements> = loadCart(id: "42")
  .provide(CartStore.liveLayer)

let cart = try await Effect.run(runnable)
```

Meanwhile, when CoreScript later compiles the TypeScript version of `loadCart` to Swift, TypeScript has already checked `Failure` and `Requirements`, so the compiler targets the low-level `CoreEffectRuntime` layer directly using a compiled `CoreGenerator` state machine:

```swift
import CoreEffectRuntime

func loadCart(_ id: String) -> RawEffect {
  RawEffect.fn("loadCart") {
    RawEffect.gen { loadCart_Generator(id: id) }
  }
}
```

Both the hand-written Swift `loadCart` and the CoreScript-compiled `loadCart` run on the exact same fiber runtime, share the exact same `Context` map and `Layer` `MemoMap`, respect the exact same `Scope` finalizers and interruption masks, and compose freely across module boundaries.

---

## Package & Module Architecture

The implementation lives in `github:corescript/core-effect-swift` as a single Swift Package (`CoreEffect`, `swift-tools-version: 6.4`), compiled in Swift 6 language mode with strict concurrency checking enabled across all targets.

### Repository & Module Layout

```text
github:corescript/core-effect-swift
├── AGENTS.md                # Repository conventions & Workbench preview contract
├── Package.swift
├── Sources/
│   ├── CoreEffectRuntime/   # Low-level erased runtime & CoreScript compiler target
│   ├── Effect/              # High-level typed Swift API (Effect<Success, Failure, Requirements>)
│   ├── EffectMacros/        # SwiftSyntax 604 compiler plugin (#effect, #yield, @Service, etc.)
│   └── EffectTesting/       # TestClock, TestExecutor, TestRandom, TestLogger, Swift Testing helpers
├── Examples/
│   └── CartDemo/            # Runnable example program (Workbench preview for API evaluation)
├── Tests/
│   ├── CoreEffectRuntimeTests/
│   ├── EffectTests/         # Ported Effect 4.1.7 oracle suite
│   ├── EffectMacrosTests/   # Macro expansion, control-flow, & negative diagnostic tests
│   └── EffectStressTests/   # TSan & concurrency stress tests
└── Benchmarks/              # Microbenchmarks (#effect CPS vs CoreGenerator vs Swift async)
```

```text
                ┌─────────────────────┐
                │    EffectMacros     │  (CompilerPlugin: swift-syntax 604.0.0+)
                └──────────┬──────────┘
                           │
┌───────────────────┐      ▼      ┌───────────────────┐
│ CoreEffectRuntime │◄────────────┤      Effect       │  (High-level typed Swift API)
└───────────────────┘             └─────────┬─────────┘
        ▲                                   │
        │                                   ▼
        │                         ┌───────────────────┐
        └─────────────────────────┤   EffectTesting   │  (TestClock, TestExecutor, etc.)
                                  └───────────────────┘
```

| Target | Kind | Audience | Responsibility |
| --- | --- | --- | --- |
| `CoreEffectRuntime` | Library | CoreScript compiler & runtime internals | Erased `RawEffect`, `RawCause`, `RawExit`, `RawFiber`, `RawScope`, `RawContext`, `RawLayer`, `MemoMap`, fiber execution engine on Swift Concurrency, `CoreGenerator` protocol, FIFO `SerialExecutor` / `TaskExecutor`, `CoreWorker`. |
| `Effect` | Library | Hand-written Swift applications | Strongly typed `Effect<Success, Failure, Requirements>`, `ScopedEffect<Success, Failure, Requirements>`, `Cause<Failure>`, `Exit<Success, Failure>`, `Fiber<Success, Failure>`, `Scope`, `Context`, `ServiceKey`, `ServiceWitness`, `ReferenceKey`, `Layer<Out, Failure, In>`, `ManagedRuntime<Out, LayerFailure>`, `Schedule`, concurrency primitives (`Ref`, `Deferred`, `Queue`, `PubSub`, `Semaphore`, `Latch`, `FiberSet`/`Map`/`Handle`), and Swift interop. Re-exports macro declarations from `EffectMacros`. |
| `EffectMacros` | CompilerPlugin | Compile-time expansion | Implements `#effect`, `#scoped`, `#scopedEffect`, `#yield`, `#mergeLayers`, `#provide`, `#provideService`, `@EffectFn`, `@Service`, and `@Environment` using `swift-syntax`. |
| `EffectTesting` | Library | Unit & integration tests | `TestClock`, `TestExecutor`, `TestRandom`, `TestLogger`, and Swift Testing (`Testing`) helpers. |
| `CartDemo` (`Examples/CartDemo`) | Executable | Workbench preview & human API evaluation | Runnable example program written strictly against the public `Effect` API, executed via `swift run CartDemo` as the end-of-implementation Workbench preview. |

### Two-Layer Contract & Zero Duplication

Every runtime semantic—fiber lifecycle, interruption masks, `Scope` LIFO finalizers, `Context` inheritance, `Layer` `MemoMap` sharing, `Clock` sleep scheduling, `Queue` backpressure, `Deferred` completion, `PubSub` fan-out—lives **once** in `CoreEffectRuntime`.

The `Effect` module is a zero-duplication, type-safe projection over `CoreEffectRuntime`:

* `Effect<Success, Failure, Requirements>` wraps a `RawEffect` (`@usableFromInline let raw: RawEffect`). `Requirements` is purely a compile-time phantom type parameter with **zero runtime storage cost**.
* `ScopedEffect<Success, Failure, Requirements>` wraps `RawEffect`.
* `Cause<Failure>` projects `RawCause` with typed `.fail(Failure)` extraction.
* `Exit<Success, Failure>` projects `RawExit`.
* `Fiber<Success, Failure>` wraps `RawFiber`.
* `Layer<Out, Failure, In>` wraps `RawLayer` (`Out` and `In` are compile-time phantom witnesses with zero runtime overhead).

#### Interop Between Layers

Hand-written Swift and CoreScript-compiled Swift compose directly:

```swift
// Typed Swift -> Erased CoreScript target
let raw: RawEffect = typedEffect.erased()

// Erased CoreScript target -> Typed Swift (explicit boundary assertion)
let typedAny: Effect<Cart, any Error, NoRequirements> = Effect(erased: raw, as: Cart.self)
let typedExact: Effect<Cart, CartError, any ProvidesCartStore> = Effect(
  erased: raw,
  as: Cart.self,
  failure: CartError.self,
  requiring: (any ProvidesCartStore).self
)
```

If an erased `RawEffect` produces a value or failure whose runtime type does not match the asserted Swift type at an `Effect(erased:...)` boundary, the mismatch becomes a **`Cause.die` defect** (`CoreEffectTypeMismatchDefect`), never undefined behavior and never a silently swallowed error.

### Swift 6 Concurrency & Sendability Across the Two Layers

The two layers have different isolation guarantees that coexist cleanly under Swift 6 strict concurrency:

* **`CoreEffectRuntime` (CoreScript compile target):** Compiled TypeScript values (JS objects, arrays with reference identity, `CoreGenerator` state machines) are mutable reference types confined to a single isolation domain (the main actor or a single `CoreWorker` actor, as specified in `VISION.md`). `CoreEffectRuntime` carries values through an internal `CoreBox` wrapper (`@unchecked Sendable` only when confined to a single-threaded `SerialExecutor` domain). Cross-domain transfer between workers requires an explicit `Sendable` / serialized boundary.
* **`Effect` (Hand-written Swift):** All public types that cross concurrency boundaries (`Effect`, `ScopedEffect`, `Cause`, `Exit`, `Fiber`, `Scope`, `Context`, `Layer`, `ManagedRuntime`, `Ref`, `Deferred`, `Queue`, `PubSub`, `Semaphore`, `Latch`, `Schedule`) enforce Swift 6 `Sendable` statically. `Failure` conforms to `Error` (which inherits `Sendable` in Swift 6), and `Success` is required to be `Sendable` on concurrent/shared-state boundaries (`fork*`, `Effect.all`, `Deferred`, `Queue`, `PubSub`, `Ref`, `ManagedRuntime.run`).

---

## Execution Model on Swift Structured Concurrency

This projection builds fibers **directly on Swift Structured Concurrency** (`Task`, `TaskGroup`, `TaskLocal`, `SerialExecutor`, `TaskExecutor`) without a custom bytecode interpreter loop, while preserving 100% of Effect 4's observable semantics.

### 1. Lazy Values + Synchronous Trampoline Inside a Swift `Task`

An `Effect` is an **immutable, lazy description** of a computation. Constructing or transforming an `Effect` never starts a `Task` and performs no side effects.

When a `Runtime` runs an `Effect`, it starts a **Fiber**, backed by a Swift `Task`:

* **Synchronous fast path (zero `async` suspension overhead):** Pure and synchronous steps (`succeed`, `fail`, `die`, `sync`, `suspend`, `flatMap`, `map`, `catch`, `service`, `reference`, `#effect` CPS continuations, and `CoreGenerator` state-machine steps) execute **synchronously in a stack-safe trampoline loop** inside the fiber's `Task` without allocating Swift `async` continuations or yielding to the executor.
  * The trampoline maintains an explicit continuation stack (`ContStack`: `.flatMap`, `.foldCause`, `.ensuring`, `.restoreInterruptibility`, `.restoreContext`) on the fiber's execution frame, giving `O(1)` call-stack depth even for 1,000,000 chained `flatMap`s or loop iterations.
  * A configurable `maxOpsBeforeYield` budget (`References.MaxOpsBeforeYield`, default `2048` matching Effect 4) triggers `await Task.yield()` only after sustained synchronous work so tight loops remain cooperative and interruptible.
* **Asynchronous suspension boundaries:** Operations that genuinely wait (`Effect.async`, `Effect.fromAsync`, `Clock.sleep`, `Deferred.await`, `Queue.take`/`offer` when blocked, `Fiber.await`/`join`, `Semaphore.take`, `Latch.await`, `Effect.yieldNow`) suspend the fiber's Swift `Task` natively using Swift Concurrency (`withCheckedContinuation`, `Task.sleep`, `Task.yield`).

### 2. Fiber State & `@TaskLocal` Propagation

Each running fiber owns a heap-allocated `FiberState` (thread-safe via `Synchronization.Mutex` for cross-fiber status/interruption/children mutations):

```swift
final class FiberState: Sendable {
  let id: Int                              // Monotonic fiber ID (Effect 4 numeric FiberId)
  let executor: (any TaskExecutor)?        // Executor preference inherited by child fibers
  // Fiber-confined sequential state (mutated only by the fiber's own trampoline):
  //   currentContext: RawContext
  //   interruptibleDepth: Int (0 = interruptible, >0 = uninterruptible)
  // Mutex-protected cross-fiber state:
  //   status: .running | .completed(RawExit)
  //   pendingInterruptors: [Int?]          // nil = external Swift Task cancellation
  //   activeSuspensionCancel: (@Sendable () -> Void)?
  //   children: [ObjectIdentifier: RawFiber]
  //   waiters: [CheckedContinuation<RawExit, Never>]
}
```

The active fiber is bound to `@TaskLocal static var current: FiberState?` for the lifetime of the fiber's Swift `Task`. Immutable `RawContext` snapshots (including all `Context.Reference` values and `MemoMap`) are inherited automatically when forking child fibers.

### 3. Interruption Model vs. Swift `Task.cancel()`

In Swift, `Task.cancel()` immediately marks a `Task` cancelled and causes subsequent `Task.sleep` or `URLSession` calls—even inside cleanup code—to throw `CancellationError`. In Effect, uninterruptible regions and finalizers (`ensuring`, `acquireRelease` release, `Scope.close`) **must run to completion**—including async cleanup—before the fiber exits with `Cause.interrupt`.

We bridge Swift Concurrency to Effect 4's exact interruption contract as follows:

1. **Fiber-owned interruption state, not raw `Task.isCancelled`.**
   * Calling `fiber.interrupt(by: callerFiberId)` acquires `FiberState`'s `Mutex`, appends `callerFiberId` to `pendingInterruptors`, and checks `interruptibleDepth`:
     * **If interruptible (`== 0`):** Invokes `activeSuspensionCancel?()` immediately if suspended at an interruptible async boundary; if running synchronously in the trampoline, the trampoline observes the flag on the next step and begins unwinding.
     * **If uninterruptible (`> 0`):** Records the pending interrupt without cancelling the active suspension. As soon as the fiber exits the uninterruptible region (or enters a `restore` callback inside `uninterruptibleMask`), the pending interrupt is delivered.
2. **Per-suspension cancellation for `Effect.fromAsync` and `Effect.async`.**
   * An interruptible `Effect.fromAsync` runs its Swift `async` closure inside a scoped child `Task` whose cancellation handle is registered as `activeSuspensionCancel`.
   * Interrupting the fiber cancels **only that child `Task`**, NOT the fiber's own Swift `Task`.
   * When the fiber unwinds into uninterruptible finalizers (`ensuring`, `Scope.close`), the fiber's own Swift `Task` remains uncancelled, so async finalizers (e.g., flushing a socket or closing a database connection) run cleanly to completion.
3. **External Swift cancellation bridge (SwiftUI `.task`, parent `TaskGroup`).**
   * At the Swift interop boundary (`runtime.run(effect)`), the caller awaits the fiber inside `withTaskCancellationHandler`:
     ```swift
     try await withTaskCancellationHandler {
       await fiber.awaitRaw()
     } onCancel: {
       fiber.interruptFork(by: nil) // External cancellation -> Interrupt(fiberId: nil)
     }
     ```
   * When SwiftUI cancels a `.task` modifier, `onCancel` sends an Effect interrupt (`fiberId: nil`) to the root fiber. The fiber honors all uninterruptible regions, interrupts its supervised children, runs all `Scope` and `ensuring` finalizers in LIFO order, and only then resumes the awaiting caller.
4. **Effect 4 `uninterruptibleMask` & `disconnect`.**
   * `Effect.uninterruptibleMask { restore in ... }` enters an uninterruptible region and passes a `restore` function that restores the *enclosing* interruptibility status (remaining uninterruptible if already inside an outer uninterruptible region, matching Effect 4).
   * `Effect.disconnect(effect)` runs `effect` in a detached fiber so interrupting the caller returns immediately with `Cause.interrupt` while the disconnected effect finishes in the background.

### 4. Structured Supervision & Concurrent Combinators

* **`Effect.forkChild`:** Spawns a child Swift `Task` (inheriting the fiber's `TaskExecutor` preference and a snapshot of `Context`), registers the child in `parent.children`, and removes it on completion. When the parent fiber exits, its exit phase switches to uninterruptible mode, interrupts all remaining children, and awaits their completion.
* **`Effect.forkScoped` / `Effect.forkIn(scope)`:** Registers a finalizer on the target `Scope` that interrupts and awaits the forked fiber when the scope closes.
* **`Effect.forkDetach`:** Spawns an unsupervised daemon fiber (`Task.detached` with explicit `TaskExecutor` preference and inherited `Context` snapshot).
* **Fork options (Effect 4):** All `fork*` operations accept `ForkOptions(startImmediately: Bool = false, uninterruptible: ForkInterruptibility = .inherit)` (`.inherit`, `.interruptible`, `.uninterruptible`).
* **`Effect.all` / `Effect.forEach` / `Effect.race`:**
  * `.sequential` (default `concurrency: 1`): runs sequentially on the current fiber without spawning tasks.
  * `.unbounded` / `.bounded(n)` / `.inherit` (reads `References.CurrentConcurrency`): runs child fibers concurrently using Swift `withTaskGroup` (with slot throttling for `.bounded(n)`), preserving input order for results and immediately interrupting remaining siblings on first failure (`all`/`forEach`) or first winner (`race`).

### 5. Executors & Scheduling Modes

Execution scheduling is controlled through `References.Scheduler` (`TaskExecutor` preference):

| Mode | Backing Swift Primitive | Use Case |
| --- | --- | --- |
| **Swift Cooperative Pool (default)** | Swift global concurrent executor (`executorPreference: nil`) | General native Swift applications (macOS, iOS, servers) wanting full multi-core parallelism via Swift Concurrency. |
| **MainActor / Single-Threaded FIFO** | `@MainActor` or custom FIFO `CoreFIFOExecutor: SerialExecutor & TaskExecutor` | CoreScript-compiled TypeScript programs (reproducing JavaScript's single-threaded run-to-completion job queue on the main thread) and UI-bound apps. |
| **CoreWorker** | `actor CoreWorker` with a dedicated `CoreFIFOExecutor` | CoreScript's `Worker` abstraction (isolated background thread with deterministic JS FIFO turn ordering, matching `VISION.md`). |
| **TestExecutor** | `TestExecutor: SerialExecutor & TaskExecutor` (in `EffectTesting`) | Deterministic virtual-time testing with `TestClock`; tracks active vs. suspended fibers and drains all ready jobs to quiescence before advancing virtual time. |

---

## Low-Level Runtime Layer (`CoreEffectRuntime`)

`CoreEffectRuntime` is the compile target for CoreScript's Swift backend and the shared engine beneath `Effect`.

### Core Erased Types

```swift
public struct CoreBox: @unchecked Sendable {
  public let value: Any
  public init(_ value: Any)
}

public enum RawReason: Sendable {
  case fail(CoreBox)                  // Any failed value (Swift Error or JS value)
  case die(CoreBox)                   // Unexpected defect
  case interrupt(fiberId: Int?)       // Interruption (nil for external Swift cancellation)
}

public struct RawCause: Sendable {
  public let reasons: [RawReason]
  public let annotations: RawCauseAnnotations
}

public enum RawExit: Sendable {
  case success(CoreBox)
  case failure(RawCause)
}
```

* **`RawEffect`:** Opaque `Sendable` struct wrapping an internal `RawEffectNode` enum covering all primitive instructions (`succeed`, `fail`, `die`, `sync`, `suspend`, `flatMap`, `foldCause`, `async`, `fromAsync`, `gen`, `context`, `provideContext`, `interruptibility`, `fork`, `ensuring`, `yieldNow`, `withSpan`, etc.).
* **`RawContext`:** Copy-on-write persistent map `[String: CoreBox]` keyed by stable service/reference string IDs (`"shop/CartStore"`, `"effect/Clock"`, etc.), plus fast-path lookup for built-in references.
* **`RawScope`:** `Mutex`-protected LIFO finalizer registry supporting `addFinalizer`, `close(exit:strategy:)`, and `fork(strategy:)`. Calling `addFinalizer` on an already-closed scope executes the finalizer immediately with the closing `RawExit` (matching Effect 4).
* **`RawLayer` & `MemoMap`:** Layer build graph with reference-identity memoization (`ObjectIdentifier`), shared across nested `provide` calls by default (Effect 4 semantics) unless `local: true` or `RawLayer.fresh` is used.

### `CoreGenerator` Protocol (Compiler State-Machine Target)

Matching [VISION.md](../VISION.md), CoreScript compiles TypeScript `function*` generators into final classes conforming to `CoreGenerator`:

```swift
public enum GeneratorResult<Yield, Return> {
  case yielded(Yield)
  case returned(Return)
}

public protocol CoreGenerator<Yield, Return, Next>: IteratorProtocol, Sequence {
  associatedtype Yield
  associatedtype Return
  associatedtype Next

  mutating func next(_ value: Next) throws -> GeneratorResult<Yield, Return>
  mutating func `throw`(_ error: Any) throws -> GeneratorResult<Yield, Return>
  mutating func `return`(_ value: Return) throws -> GeneratorResult<Yield, Return>
}
```

`RawEffect.gen` accepts a `() -> any CoreGenerator<RawEffect, Any, Any>` factory and drives `next(_:)` directly inside the fiber trampoline loop with zero `async` suspension per step and full `finally` unwinding on failure or interruption.

### `CoreWorker`

Matching `VISION.md`, a CoreScript `Worker` is a Swift `actor` backed by its own `CoreFIFOExecutor`:

```swift
public actor CoreWorker {
  private let executor: CoreFIFOExecutor
  public nonisolated var unownedExecutor: UnownedSerialExecutor {
    executor.asUnownedSerialExecutor()
  }
  public init(label: String)
  public func run(_ effect: RawEffect) async -> RawExit
}
```

---

## High-Level Typed Swift API (`Effect`)

### Representing `Effect<Success, Failure, Requirements>` in Swift 6.4

In Swift 6.4, `Effect` explicitly carries **all three** Effect type parameters:

```swift
public typealias NoRequirements = Any

public struct Effect<Success, Failure: Error, Requirements>: Sendable { ... }
public struct ScopedEffect<Success, Failure: Error, Requirements>: Sendable { ... }

// Ergonomic aliases for common requirement-free cases (Swift structs do not support default generic arguments):
public typealias PureEffect<Success> = Effect<Success, Never, NoRequirements>
public typealias IOEffect<Success, Failure: Error> = Effect<Success, Failure, NoRequirements>
```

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

Every requirement capability protocol is backed by a **mathematically unforgeable `ServiceWitness<S>`**:

```swift
public protocol ServiceKey: Sendable {
  associatedtype Shape: Sendable
  associatedtype Requirement
  static var id: String { get }
}

/// Only constructible internally by the `Effect` module when an actual service value
/// is bound into `RawContext` (via `Layer.succeed`, `Layer.effect`, or `provideService`).
public struct ServiceWitness<S: ServiceKey>: Sendable {
  internal init() {}
}
```

When a user declares a service with `@Service("shop/CartStore")`:

```swift
@Service("shop/CartStore")
public struct CartStore: Sendable {
  public var find: @Sendable (_ id: String) -> Effect<Cart?, StoreError, NoRequirements>
}
```

`@Service` synthesizes:
1. A peer protocol `public protocol ProvidesCartStore: Sendable { var _witness_CartStore: ServiceWitness<CartStore> { get } }`.
2. `extension CartStore: ServiceKey` with `Shape == CartStore`, `Requirement == any ProvidesCartStore`, `static let id = "shop/CartStore"`, plus static helpers `CartStore.use(...)`, `CartStore.useSync(...)`, and `CartStore.layer(...)`.

Because `ServiceWitness<S>.init()` is `internal` to the `Effect` module, **user code in any external module can never forge a conformance to `ProvidesCartStore` without actually providing a live `CartStore` implementation through `Effect`'s runtime**.

#### Compile-Time Requirement Checking Across All 6 Core Operations

1. **Requirement widening (composition):** `Effect` provides a zero-cost contravariant widening primitive:
   ```swift
   public func widen<NewR>(_ proof: (NewR) -> Requirements) -> Effect<Success, Failure, NewR>
   ```
   When `#effect` lowers `#yield(expr)`, it automatically emits `expr.widen { $0 }`. Swift verifies that the enclosing effect's `Requirements` (e.g., `any ProvidesCartStore & ProvidesLogger`) is a subtype of every yielded effect's `Requirements` (e.g., `any ProvidesCartStore`, `any ProvidesLogger`, or `NoRequirements`). Forgetting a service protocol is an immediate Swift compiler error at the exact `#yield` line:
   `error: cannot convert value of type 'any ProvidesCartStore' to closure result type 'any ProvidesLogger'`.
2. **Scoped resources (`ScopedEffect`):** `ScopedEffect<Success, Failure, Requirements>` keeps `Scope` orthogonal to `Requirements`. Calling `Effect.scoped(openAndLoad)` (or `#scoped { ... }`) on `ScopedEffect<Cart, LoadCartError, any ProvidesCartStore & ProvidesLogger>` eliminates the `Scope` requirement and returns `Effect<Cart, LoadCartError, any ProvidesCartStore & ProvidesLogger>` directly—preserving all remaining service requirements with zero boilerplate. (`ProvidesScope` is also provided for interop with `Effect<A, E, any ProvidesScope>`.)
3. **Full provision (`effect.provide(layer)` & `effect.provideService`):**
   * Single service: `effect.provideService(CartStore.self, impl)` eliminates `any ProvidesCartStore` -> `Effect<Success, Failure, NoRequirements>`.
   * Full layer: `effect.provide(layer)` (exact `Out == Requirements`) and `effect.provide(layer) { $0 }` (any `Out` satisfying `Requirements`) return `Effect<Success, Failure, In>`.
4. **Multi-service `Layer` composition (100% sound):**
   * **Named environment (`@Environment`):** For apps and features with a stable dependency set:
     ```swift
     @Environment
     struct AppEnv: ProvidesCartStore, ProvidesLogger {}

     // Macro generates unforgeable witness fields + compile-time-verified factory:
     //   static func layer<E: Error, RIn>(
     //     _ cartStore: Layer<any ProvidesCartStore, E, RIn>,
     //     _ logger: Layer<any ProvidesLogger, E, RIn>
     //   ) -> Layer<AppEnv, E, RIn>
     let appLayer = AppEnv.layer(CartStore.liveLayer, Logger.liveLayer)
     ```
     Forgetting a layer or passing the wrong service layer is a Swift compiler error.
   * **Inline composition (`#mergeLayers`):** Without declaring a named struct:
     ```swift
     let appLayer = #mergeLayers(
       as: (any ProvidesCartStore & ProvidesLogger).self,
       CartStore.liveLayer,
       Logger.liveLayer
     )
     // Type: Layer<any ProvidesCartStore & ProvidesLogger, Never, NoRequirements>
     ```
     `#mergeLayers` synthesizes a local unforgeable struct conforming to every protocol listed in `as:` and verifies that every protocol witness comes from an actual input `Layer`.
5. **Partial provision (`#provideService` & `#provide`):**
   Eliminates one service (or layer) while keeping remaining requirements statically tracked:
   ```swift
   let needsLoggerOnly = #provideService(
     CartStore.self, liveCartStore,
     to: loadCart(id: "42"),
     remaining: (any ProvidesLogger).self
   )
   // Type: Effect<Cart, LoadCartError, any ProvidesLogger>
   ```
   Under the hood, `#provideService` calls `effect.__provideService(CartStore.self, liveCartStore) { witness, remaining in ... }`, where `Effect` itself supplies the unforgeable `ServiceWitness<CartStore>` alongside `remaining: any ProvidesLogger`. If `loadCart` also required `ProvidesAnalytics`, Swift rejects the call at compile time.
6. **Execution boundary (`Effect.run` & `ManagedRuntime`):**
   * `Effect.run(_ effect: Effect<A, E, NoRequirements>)` **only compiles** when `Requirements == NoRequirements` (`Any`).
   * `ManagedRuntime<Out, LayerFailure>` only accepts effects whose `Requirements` are satisfied by `Out` (`runtime.run(effect)` for exact `Out` or `NoRequirements`, and `runtime.run(effect) { $0 }` for any subset of `Out`).

---

### Module-by-Module Specification (Pinned to Effect 4.1.7)

All names, semantics, and edge cases follow Effect 4.1.7 unless explicitly listed in the [Deviation Ledger](#deviation-ledger-swift-vs-effect-417-typescript).

#### 1. `Cause<Failure>`

Effect 4 flattened `Cause` from a recursive tree into a flat array of `Reason` values.

```swift
public struct Cause<Failure: Error>: Sendable {
  public enum Reason: Sendable {
    case fail(Failure)
    case die(Defect)
    case interrupt(fiberId: Int?)
  }

  public let reasons: [Reason]
  public let annotations: CauseAnnotations
}

public struct Defect: Error, Sendable {
  public let value: Any // Wrapped via CoreBox / any Error with description & source info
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
* Constructors: `Cause.empty`, `Cause.fail(_:)`, `Cause.die(_:)`, `Cause.interrupt(fiberId:)`, `Cause.fromReasons(_:)`, `Cause.combine(_:_:)`, `Cause.annotate(_:_:)`.
* Predicates (Effect 4 names): `hasFails`, `hasDies`, `hasInterrupts`, `hasInterruptsOnly`, `isEmpty`.
* Extractors: `findError() -> Result<Failure, Cause<Failure>>`, `findErrorOption() -> Failure?`, `findDefect() -> Result<Defect, Cause<Failure>>`, `findInterrupt() -> Int?`, `failures: [Failure]`, `defects: [Defect]`, `interruptors: Set<Int>`.
* Transformations: `mapError<E2: Error>(_ f: (Failure) -> E2) -> Cause<E2>` (maps `Fail` reasons in place while preserving `Die` and `Interrupt` reasons).
* Formatting: `pretty() -> String` (structured multi-line report with failure, defect, interruptors, spans, and source locations).
* **Effect 4 recovery semantics (mandatory):**
  * Typed recovery operators (`Effect.catch`, `catchIf`, `retry`, `orElse`) recover from `Fail` and `Fail + Interrupt` causes.
  * A `Fail + Die` cause bypasses typed recovery and propagates unless handled with `catchDefect` or `catchCause`.

#### 2. `Exit<Success, Failure>`

```swift
public enum Exit<Success, Failure: Error> {
  case success(Success)
  case failure(Cause<Failure>)
}
extension Exit: Sendable where Success: Sendable {}
```

**Required API:**
* Constructors: `Exit.succeed(_:)`, `Exit.fail(_:)`, `Exit.failCause(_:)`, `Exit.die(_:)`, `Exit.interrupt(fiberId:)`.
* Queries: `isSuccess`, `isFailure`, `hasDies`, `hasInterrupts`, `getCause() -> Cause<Failure>?`.
* Operations: `map`, `mapError`, `match(onFailure:onSuccess:)`, `asVoidAll(_ exits: [Exit<Success, Failure>]) -> Exit<Void, Failure>`.
* Swift interop: `toResult() -> Result<Success, Cause<Failure>>`, `get() throws -> Success` (throws `Failure` for pure `Fail`, `CancellationError` for `Interrupt`-only, or `CauseError<Failure>` preserving full `Cause`).

#### 3. `Effect<Success, Failure, Requirements>`

**Constructors:**
* Values & sync (return `NoRequirements`): `succeed`, `fail`, `failCause`, `die`, `interrupt`, `void`, `never`, `sync`, `suspend`, `try(_:)` (captures typed throws `() throws(Failure) -> Success`), `tryOrDie`, `fromResult(_: Result<Success, Failure>)`, `fromOptional(_: Success?, orFailWith:)`.
* Async & Swift interop (return `NoRequirements`):
  * `Effect.async` (callback-based with optional cancellation finalizer returning cleanup `Effect<Void, Never, NoRequirements>`).
  * `Effect.fromAsync` (bridges Swift `async throws(Failure) -> Success`, with cooperative cancellation wired to the fiber's per-suspension cancel handle).
* Time & fiber introspection (return `NoRequirements`): `Effect.sleep(_ duration: Swift.Duration)`, `Effect.yieldNow`, `Effect.clock`, `Effect.fiberId`, `Effect.withSpan(_ name: String, attributes: ...)`.
* Sequential authoring: `#effect { ... }`, `#scoped { ... }`, `#scopedEffect { ... }`, `@EffectFn`, `Effect.fn(_ name: String)`.

**Transformations:**
* `widen<NewR>(_ proof: (NewR) -> Requirements) -> Effect<Success, Failure, NewR>`
* `map`, `flatMap`, `andThen`, `as`, `asVoid`, `tap`, `tapError`, `tapCause`, `tapDefect`, `flatten`, `zip` (with `concurrent: Bool = false`), `zipLeft`, `zipRight`, `zipWith`, `when(_ condition:)`, `unless(_ condition:)`.

**Error & Cause Management:**
* `mapError`, `mapBoth(onFailure:onSuccess:)`, `catch(_ handler:)`, `catchIf(_ predicate:handler:)`, `catchCause(_ handler:)`, `catchDefect(_ handler:)`, `orElse(_ fallback:)`, `orElseSucceed(_ value:)`, `orDie`, `ignore`, `result` (returns `Effect<Result<Success, Failure>, Never, Requirements>`), `option` (returns `Effect<Success?, Never, Requirements>`), `sandbox` (exposes `Cause<Failure>` in the error channel), `unsandbox`.
* Retry, Repeat & Timeout:
  * `retry(_ schedule:)` / `retry(times: Int)`
  * `repeat(_ schedule:)` / `repeat(times: Int)`
  * `timeout(_ duration: Swift.Duration)` (fails with `TimeoutError`) / `timeoutOption(_ duration:)` (returns `Effect<Success?, Failure, Requirements>`).

**Resources & Finalization:**
* `ensuring(_ finalizer: Effect<Void, Never, Requirements>)`
* `onExit(_ cleanup: @Sendable (Exit<Success, Failure>) -> Effect<Void, Never, Requirements>)`
* `onInterrupt(_ cleanup: @Sendable (Set<Int>) -> Effect<Void, Never, Requirements>)`
* `onError(_ cleanup: @Sendable (Cause<Failure>) -> Effect<Void, Never, Requirements>)`
* `acquireUseRelease(acquire:use:release:)`
* `acquireRelease(acquire:release:) -> ScopedEffect<Success, Failure, Requirements>`
* `Effect.scoped(_ scopedEffect: ScopedEffect<Success, Failure, Requirements>) -> Effect<Success, Failure, Requirements>`
* `Effect.addFinalizer(_:) -> ScopedEffect<Void, Never, Requirements>` / `Effect.addFinalizerExit(_:)`

**Interruption Control:**
* `uninterruptible`, `interruptible`, `uninterruptibleMask`, `disconnect`.

**Concurrency:**
* `forkChild(options:)`, `forkDetach(options:)`, `forkScoped(options:) -> ScopedEffect<Fiber<Success, Failure>, Never, Requirements>`, `forkIn(_ scope: Scope, options:)`.
* `Effect.all(_ effects:, concurrency:, mode:)` (supports `.default`, `.result`, `.validate` modes; both homogeneous `[Effect<A, E, R>]` and variadic parameter-pack tuples `(repeat Effect<each A, E, R>) -> Effect<(repeat each A), E, R>`).
* `Effect.forEach(_ items:, concurrency:, discard:, body:)`.
* `Effect.race(_ left:, _ right:)` / `Effect.raceAll(_ effects:)` / `Effect.raceFirst(_ left:, _ right:)`.
* `Effect.partition(_ items:, concurrency:, body:)`.

**Context & Layers:**
* `Effect.service<S: ServiceKey>(_ service: S.Type) -> Effect<S.Shape, Never, S.Requirement>`
* `Effect.serviceOption<S: ServiceKey>(_ service: S.Type) -> Effect<S.Shape?, Never, NoRequirements>`
* `Effect.reference<R: ReferenceKey>(_ ref: R.Type) -> Effect<R.Value, Never, NoRequirements>`
* `Effect.context() -> Effect<Context<Requirements>, Never, Requirements>`
* `Effect.provideService<S: ServiceKey>(_ service: S.Type, _ value: S.Shape) -> Effect<Success, Failure, NoRequirements>` (where `Requirements == S.Requirement`)
* `Effect.provideReference<R: ReferenceKey>(_ ref: R.Type, _ value: R.Value) -> Effect<Success, Failure, Requirements>`
* `Effect.locally<R: ReferenceKey>(_ ref: R.Type, _ value: R.Value) -> Effect<Success, Failure, Requirements>`
* `Effect.provideContext(_ context: Context<Requirements>) -> Effect<Success, Failure, NoRequirements>`
* `Effect.provide<Out, RIn>(_ layer: Layer<Out, Failure, RIn>, local: Bool = false) -> Effect<Success, Failure, RIn>` (where `Out == Requirements`, plus subset overload taking `_ proof: (Out) -> Requirements`; Effect 4 shared `MemoMap` by default, `local: true` isolates memoization).
* `#provideService` / `#provide` macros for sound partial provision.

#### 4. `Fiber`, `FiberSet`, `FiberMap`, `FiberHandle`

Following Effect 4: `Fiber` is NOT an `Effect` subtype; `fiber.id` is an `Int`; `FiberStatus` is omitted in favor of `pollUnsafe() -> Exit<Success, Failure>?`.

```swift
public final class Fiber<Success: Sendable, Failure: Error>: Sendable {
  public var id: Int { get }
  public func pollUnsafe() -> Exit<Success, Failure>?
  public var await: Effect<Exit<Success, Failure>, Never, NoRequirements> { get }
  public var join: Effect<Success, Failure, NoRequirements> { get }
  public var interrupt: Effect<Exit<Success, Failure>, Never, NoRequirements> { get }
  public func interruptAs(_ fiberId: Int) -> Effect<Exit<Success, Failure>, Never, NoRequirements>
  public var interruptFork: Effect<Void, Never, NoRequirements> { get }
}
```

Static helpers: `Fiber.awaitAll`, `Fiber.joinAll`, `Fiber.interruptAll`, `Fiber.interruptAllAs`.

Structured tracking (all scoped via `ScopedEffect`, automatically interrupting remaining fibers on scope close):
* **`FiberSet<A, E>`:** `make() -> ScopedEffect<FiberSet<A, E>, Never, NoRequirements>`, `add`, `addUnsafe`, `run`, `size`, `clear`, `join`, `awaitEmpty`.
* **`FiberMap<K: Hashable & Sendable, A, E>`:** `make()`, `set(key:fiber:onlyIfMissing:)`, `run(key:onlyIfMissing:effect:)`, `get(key:)`, `has(key:)`, `remove(key:)`, `clear`, `size`, `join`.
* **`FiberHandle<A, E>`:** `make()`, `set(fiber:onlyIfMissing:)`, `run(onlyIfMissing:effect:)`, `get`, `clear`, `join`.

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
  public static func make(strategy: ExecutionStrategy = .sequential) -> Effect<CloseableScope, Never, NoRequirements>
  public func close(_ exit: Exit<Any, any Error>) -> Effect<Void, Never, NoRequirements>
}
```

Finalizers run in **reverse (LIFO)** order under `.sequential` (the default), or concurrently under `.parallel` / `.parallelN`. All finalizers run uninterruptibly; any defects or failures across multiple finalizers are combined into a single flat `Cause`.

#### 6. `Context<Services>`, `ServiceKey`, and `ReferenceKey`

Matches Effect 4's unified `Context` model (`Context.Service` + `Context.Reference`, replacing v3's `Tag` and `FiberRef`):

```swift
public protocol ServiceKey: Sendable {
  associatedtype Shape: Sendable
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

* **Type-based `@Service` macro** (idiomatic Swift declaration for hand-written apps):
  ```swift
  @Service("shop/CartStore")
  public struct CartStore: Sendable {
    public var find: @Sendable (_ id: String) -> Effect<Cart?, StoreError, NoRequirements>
  }
  // Synthesizes:
  //   public protocol ProvidesCartStore: Sendable { var _witness_CartStore: ServiceWitness<CartStore> { get } }
  //   extension CartStore: ServiceKey { typealias Shape = CartStore; typealias Requirement = any ProvidesCartStore; static let id = "shop/CartStore" }
  //   plus `CartStore.use(...)`, `CartStore.useSync(...)`, and `CartStore.layer(...)`.
  ```
* **Function/value-style service tag** (mirroring CoreScript's function spelling `Context.Service<CartStore>("shop/CartStore")` for dynamic/generic cases):
  ```swift
  public struct ServiceTag<Shape: Sendable, Requirement>: Sendable {
    public let id: String
    public func use<A, E: Error>(_ f: @escaping @Sendable (Shape) -> Effect<A, E, NoRequirements>) -> Effect<A, E, Requirement>
    public func useSync<A>(_ f: @escaping @Sendable (Shape) -> A) -> Effect<A, Never, Requirement>
  }
  ```
* **`Context` operations:** `Context.empty` (`Context<NoRequirements>`), `Context.make(_:_:)`, `get(_:)`, `getOption(_:)`, `getReference(_:)`, `addReference(_:_:)`, `omit(_:)`.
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
  * `References.CurrentMemoMap` (default: nil; created per `ManagedRuntime` or root `provide`)
  * `References.Tracer` (default: no-op/span-recording tracer)

#### 7. `Layer<Out, Failure, In>`

Matches Effect 4's unified `Layer` semantics (scoped acquisition built into `Layer.effect`; shared `MemoMap` across nested `provide`):

```swift
public struct Layer<Out, Failure: Error, In>: Sendable { ... }
```

* **Constructors:**
  * `Layer.succeed<S: ServiceKey>(_ service: S.Type, _ value: S.Shape) -> Layer<S.Requirement, Never, NoRequirements>`
  * `Layer.sync<S: ServiceKey>(_ service: S.Type, _ make: @escaping @Sendable () -> S.Shape) -> Layer<S.Requirement, Never, NoRequirements>`
  * `Layer.effect<S: ServiceKey, E: Error, RIn>(_ service: S.Type, _ make: Effect<S.Shape, E, RIn>) -> Layer<S.Requirement, E, RIn>`
  * `Layer.effect<S: ServiceKey, E: Error, RIn>(_ service: S.Type, _ make: ScopedEffect<S.Shape, E, RIn>) -> Layer<S.Requirement, E, RIn>` (runs inside the layer's `Scope`; resources acquired during construction are released when the layer's scope closes)
  * `Layer.effectDiscard<E: Error, RIn>(_ effect: Effect<Void, E, RIn>) -> Layer<NoRequirements, E, RIn>` (and `ScopedEffect` overload)
  * `Layer.empty` (`Layer<NoRequirements, Never, NoRequirements>`)
* **Composition:**
  * Vertical wiring: `layer.provide(_ dependency: Layer<DepOut, Failure, DepIn>)` (where `DepOut == In`, plus subset overload `_ proof: (DepOut) -> In`) -> `Layer<Out, Failure, DepIn>`.
  * Horizontal merging: `@Environment` (`AppEnv.layer(l1, l2, ...)`) and `#mergeLayers(as: (any ProvidesA & ProvidesB).self, l1, l2)` -> 100% compile-time verified `Layer<Out, Failure, In>`.
  * `Layer.fresh(_ layer:)` (opts out of `MemoMap` sharing so each use builds a fresh instance).
* **Error handling & observation:**
  * `catch`, `catchCause`, `orElse`, `orDie`, `retry`, `tap`, `tapCause`, `tapError`.
* **Memoization (Effect 4 semantics):**
  * Within a `MemoMap`, each layer instance is built once and shared across all dependents in the DAG, and its `Scope` stays open until the owning `ManagedRuntime` or `Effect.provide` scope closes.
  * Nested `Effect.provide(layer)` forks the ambient `MemoMap` and reuses layers already built by enclosing scopes, unless `local: true` or `Layer.fresh` is specified.
* **Building:**
  * `Layer.build(_ layer:) -> ScopedEffect<Context<Out>, Failure, In>`
  * `Layer.buildWithScope(_ layer:, scope:) -> Effect<Context<Out>, Failure, In>`
  * `Layer.MemoMap.make() -> Effect<MemoMap, Never, NoRequirements>`

#### 8. `Runtime` & `ManagedRuntime<Out, LayerFailure>`

```swift
public final class ManagedRuntime<Out, LayerFailure: Error>: Sendable {
  public static func make(
    _ layer: Layer<Out, LayerFailure, NoRequirements>,
    executor: (any TaskExecutor)? = nil
  ) -> ManagedRuntime<Out, LayerFailure>

  /// Runs an effect whose requirements match `Out` (or `NoRequirements`), or any subset via `{ $0 }`.
  /// Throws `E` / `LayerFailure` on pure failure, `CancellationError` on interrupt-only,
  /// or `CauseError` on defect / multi-reason `Cause`.
  /// Bridges Swift `Task` cancellation into Effect interruption while honoring finalizers.
  public func run<A: Sendable, E: Error>(_ effect: Effect<A, E, Out>) async throws -> A
  public func run<A: Sendable, E: Error>(_ effect: Effect<A, E, NoRequirements>) async throws -> A
  public func run<A: Sendable, E: Error, R>(_ effect: Effect<A, E, R>, _ proof: (Out) -> R) async throws -> A

  /// Runs an effect and returns its complete `Exit` without throwing.
  public func runExit<A: Sendable, E: Error, R>(_ effect: Effect<A, E, R>, _ proof: (Out) -> R) async -> Exit<A, any Error>
  public func runExit<A: Sendable, E: Error>(_ effect: Effect<A, E, Out>) async -> Exit<A, E> where LayerFailure == Never
  public func runExit<A: Sendable, E: Error>(_ effect: Effect<A, E, NoRequirements>) async -> Exit<A, E> where LayerFailure == Never

  /// Forks a root fiber on this runtime and returns immediately.
  public func runFork<A: Sendable, E: Error, R>(_ effect: Effect<A, E, R>, _ proof: (Out) -> R) -> Fiber<A, any Error>
  public func runFork<A: Sendable, E: Error>(_ effect: Effect<A, E, Out>) -> Fiber<A, E> where LayerFailure == Never

  /// Synchronously runs an effect that never suspends asynchronously (defects if it attempts async suspension).
  public func runSync<A: Sendable, E: Error, R>(_ effect: Effect<A, E, R>, _ proof: (Out) -> R) throws -> A
  public func runSyncExit<A: Sendable, E: Error, R>(_ effect: Effect<A, E, R>, _ proof: (Out) -> R) -> Exit<A, any Error>

  /// Closes the runtime's layer scope, running all layer finalizers in LIFO order.
  public func dispose() async
  public var disposeEffect: Effect<Void, Never, NoRequirements> { get }
}
```

`ManagedRuntime` builds its `Layer` lazily on first use (deduplicated under concurrency so concurrent `run` calls await the same single build), caches the resulting `Context` (or build failure), and disposes all layer resources when `dispose()` is called.

Top-level conveniences on `Effect` accept **only** `NoRequirements` effects:
* `Effect.run<A: Sendable, E: Error>(_ effect: Effect<A, E, NoRequirements>) async throws -> A`
* `Effect.runExit<A: Sendable, E: Error>(_ effect: Effect<A, E, NoRequirements>) async -> Exit<A, E>`
* `Effect.runFork<A: Sendable, E: Error>(_ effect: Effect<A, E, NoRequirements>) -> Fiber<A, E>`
* `Effect.runSync<A: Sendable, E: Error>(_ effect: Effect<A, E, NoRequirements>) throws -> A`

#### 9. `Ref` & `SynchronizedRef`

Not `Effect` subtypes (matching Effect 4); state is backed by `Synchronization.Mutex` for `Ref` and a serialized lock for `SynchronizedRef`. All operations return `NoRequirements` (or propagate the callback's `Requirements` for `*Effect` methods).

* **`Ref<A: Sendable>`:** `make`, `makeUnsafe`, `get`, `set`, `getAndSet`, `update`, `updateAndGet`, `getAndUpdate`, `modify`, `updateSome`, `modifySome`.
* **`SynchronizedRef<A: Sendable>`:** `make`, `makeUnsafe`, `get`, `set`, `getAndSet`, `update`, `updateEffect`, `updateAndGetEffect`, `getAndUpdateEffect`, `modify`, `modifyEffect`, `modifySomeEffect` (Effect 4 signature returning `Effect<(B, A?), E, R>`).

#### 10. `Deferred<A, E>`

Single-assignment async promise/cell (not an `Effect` subtype).

* `Deferred.make() -> Effect<Deferred<A, E>, Never, NoRequirements>`, `Deferred.makeUnsafe() -> Deferred<A, E>`.
* `await -> Effect<A, E, NoRequirements>` (interruptible), `poll -> Effect<Exit<A, E>?, Never, NoRequirements>`, `isDone -> Effect<Bool, Never, NoRequirements>`.
* `succeed(_:)`, `fail(_:)`, `failCause(_:)`, `die(_:)`, `interrupt`, `interruptWith(_ fiberId:)`, `done(_ exit:)`, `doneUnsafe(_ exit:) -> Bool`, `complete(_ effect:)`, `completeWith(_ effect:)`.

#### 11. `Queue<A, E>` (Effect 4 Unified Queue + Mailbox)

Matches Effect 4's unified `Queue` (which absorbed `Mailbox`): supports typed terminal errors and graceful completion (`Done`).

```swift
public enum QueueStrategy: Sendable {
  case suspend    // Backpressure: `offer` suspends when full
  case dropping   // Drops incoming item when full (returns false)
  case sliding    // Drops oldest buffered item when full
}
```

* Constructors: `Queue.make(capacity:strategy:)`, `Queue.bounded(capacity:)`, `Queue.unbounded()`, `Queue.dropping(capacity:)`, `Queue.sliding(capacity:)`.
* Properties & queries: `capacity: Int`, `size: Effect<Int, Never, NoRequirements>`, `isEmpty`, `isFull`.
* Enqueue (`Enqueue` protocol): `offer`, `offerUnsafe`, `offerAll`, `end`, `endUnsafe`, `fail`, `failCause`, `failCauseUnsafe`, `shutdown`.
* Dequeue (`Dequeue` protocol): `take` (fails with `E` on failure or `Done` on normal end), `takeAll`, `takeBetween(min:max:)`, `poll`, `peek`, `clear` (drains buffered items), `await` (waits for termination; succeeds on `Done`, fails on non-`Done` terminal cause).
* Suspension on `offer` (`.suspend`) and `take` is fully interruptible without losing items or leaking continuations.

#### 12. `PubSub<A>`

* Constructors: `PubSub.bounded(capacity:)`, `PubSub.unbounded()`, `PubSub.dropping(capacity:)`, `PubSub.sliding(capacity:)`.
* Operations: `publish`, `publishUnsafe`, `publishAll`, `subscribe() -> ScopedEffect<Subscription<A>, Never, NoRequirements>` (Effect 4 `Subscription` handle supporting `take`, `takeAll`, `poll`, `size`, automatically unsubscribing when its `Scope` closes), `shutdown`, `awaitShutdown`, `size`, `capacity`.

#### 13. `Semaphore` & `Latch`

Standalone modules (matching Effect 4):

* **`Semaphore`:** `Semaphore.make(permits:)`, `Semaphore.makeUnsafe(permits:)`, `withPermits(_ n:, _ effect:)` (interruptible wait, uninterruptible acquire/release; preserves `effect`'s `Requirements`), `withPermitsIfAvailable(_ n:, _ effect:)`, `take(_ n:)`, `release(_ n:)`, `resize(permits:)`.
  * **`Semaphore.Partitioned<K: Hashable & Sendable>`:** `makePartitioned(permits:)`, `makePartitionedUnsafe(permits:)`, `withPermits(key:permits:effect:)`.
* **`Latch`:** `Latch.make(open: Bool = false)`, `Latch.makeUnsafe(open: Bool = false)`, `open`, `openUnsafe`, `close`, `closeUnsafe`, `release`, `await`, `whenOpen(_ effect:)`.

#### 14. `Schedule<Output, Input, Failure, Requirements>`

Matches Effect 4's streamlined relative-duration `Schedule` design:

```swift
public struct ScheduleMetadata<Input: Sendable, Output: Sendable>: Sendable {
  public let input: Input
  public let output: Output
  public let attempt: Int
  public let duration: Swift.Duration
  public let elapsed: Swift.Duration
}
```

* Core step representation: `Schedule.fromStep`, `Schedule.toStep`, `Schedule.toStepWithSleep` (steps yield `(Output, Swift.Duration)` and terminate via `Cause.Done`).
* Constructors: `forever`, `recurs(_ n: Int)`, `once` (`recurs(1)`), `spaced(_ duration:)`, `fixed(_ duration:)`, `windowed(_ duration:)`, `exponential(_ base:, factor: Double = 2.0)`, `fibonacci(_ one:)`, `linear(_ base:)`, `identity`, `unfold`, `fromDelay`, `cron(_ expression: String)` (Vixie cron semantics).
* Combinators (Effect 4 names):
  * `map`, `mapEffect`, `tap`, `while` (predicate over `ScheduleMetadata`), `addDelay`, `modifyDelay`.
  * `jittered` (fixed `0.8...1.2` multiplier via `Random` reference).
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
   public macro yield<A, E: Error, R>(_ effect: Effect<A, E, R>) -> A
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   @freestanding(expression)
   public macro yield<A, E: Error, R>(_ effect: ScopedEffect<A, E, R>) -> A
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   @freestanding(expression)
   public macro yield<S: ServiceKey>(_ service: S.Type) -> S.Shape
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   @freestanding(expression)
   public macro yield<S: Sendable, Req>(_ service: ServiceTag<S, Req>) -> S
     = #externalMacro(module: "EffectMacros", type: "YieldMacro")

   @freestanding(expression)
   public macro yield<R: ReferenceKey>(_ reference: R.Type) -> R.Value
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
   * Inside the closure, every `#yield(Foo.self)` and `#yield(expr)` type-checks against `macro yield(...) -> A`, giving exact local variable types (`foo: Foo`, `cart: Cart?`) and full Xcode/SourceKit autocomplete and jump-to-definition.
   * When `#effect` appears inside a function returning `Effect<Cart, LoadCartError, any ProvidesCartStore & ProvidesLogger>` (or a typed `let`), Swift binds `Success`, `Failure`, and `Requirements` directly from context; for unannotated inline effects with no requirements, the primary overload automatically selects `Effect<Success, Never, NoRequirements>`.

3. **Phase 2 (Outer-first expansion & full 3-channel verification):**
   * Because Swift expands outer macros first, `EffectGenMacro` receives the **unexpanded** `FreestandingMacroExpansionSyntax` for every `#yield(...)` inside `{ ... }`.
   * `EffectGenMacro` lowers every `#yield(...)` into a stack-safe CPS trampoline chain—completely eliminating `#yield(...)` before `YieldMacro` ever runs!
   * For `#effect` (non-scoped), every `#yield(expr)` lowers via `.__genEffect` (which **only** accepts `Effect`, `ServiceKey`, `ServiceTag`, or `ReferenceKey`—rejecting `ScopedEffect` at compile time in Phase 2!). For `#scoped` and `#scopedEffect`, `#yield(expr)` lowers via `.__genScopedEffect`, which additionally accepts `ScopedEffect`.
   * Every lowered `#yield(expr)` emits `.widen { $0 }`, so Swift's Phase-2 type checker verifies **all three channels** (`Success`, `Failure`, and `Requirements`):
     * Missing a required service protocol -> compile error at the exact `#yield(...)` call.
     * Wrong error type from `#yield(...)` or `throw` -> compile error at the exact line.
     * Yielding a `ScopedEffect` inside non-scoped `#effect` -> compile error guiding to `#scoped` / `#scopedEffect`.
   * If a user accidentally calls `#yield(...)` **outside** `#effect`, `#scoped`, `#scopedEffect`, or `@EffectFn`, `YieldMacro` executes and emits a compile-time error diagnostic:
     `error: '#yield' may only be used inside '#effect', '#scoped', '#scopedEffect', or '@EffectFn'`.

#### Phase-2 Syntactic CPS Lowering Rules

`EffectGenMacro` transforms the closure body into a stack-safe CPS chain over internal `__gen*` trampoline combinators (`__genSuspend`, `__genFlatMap`, `__genSucceed`, `__genFail`, `__genCatch`, `__genEnsuring`, `__genLoop`), avoiding Swift `async` suspension:

| Swift Construct in `#effect` | Lowered Expansion |
| --- | --- |
| `let x = #yield(eff)` | `Effect.__genStep(eff).widen { $0 }.__genFlatMap { x in <rest> }` (evaluating nested `#yield` calls in strict left-to-right order via temporary bindings `__yield_0`, `__yield_1`) |
| `let s = #yield(MyService.self)` | `Effect.service(MyService.self).widen { $0 }.__genFlatMap { s in <rest> }` |
| `let r = #yield(MyRef.self)` | `Effect.reference(MyRef.self).widen { $0 }.__genFlatMap { r in <rest> }` |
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
* Using `await` directly inside `#effect` -> diagnostic recommending `#yield(Effect.fromAsync { ... })`.
* Labeled `break`/`continue` across nested loops (if unsupported in v1) -> explicit diagnostic with rewrite suggestion.

### 2. Attached `@EffectFn` Body Macro

Leveraging **SE-0415 (`@attached(body)`)**—stable in Swift 6.4 for functions, initializers, and computed properties—`@EffectFn` provides direct parity with Effect 4's `Effect.fn`:

```swift
@attached(body)
public macro EffectFn(_ name: String? = nil)
  = #externalMacro(module: "EffectMacros", type: "EffectFnMacro")
```

```swift
@EffectFn("loadCart")
public func loadCart(id: String) -> Effect<Cart, LoadCartError, any ProvidesCartStore & ProvidesLogger> {
  let store = #yield(CartStore.self)
  #yield(Logger.info("loading \(id)"))
  let cart = #yield(store.find(id).mapError(LoadCartError.store))
  guard let cart else {
    throw LoadCartError.notFound(id: id)
  }
  return cart
}
```

`@EffectFn` inspects the function's return type (`Effect` vs `ScopedEffect`) and rewrites the function body directly into `#effect("loadCart") { <original body> }` (or `#scopedEffect("loadCart") { ... }`), where Swift's return-type annotation supplies exact `Success`, `Failure`, and `Requirements`.

### 3. `@Service`, `@Environment`, `#mergeLayers`, `#provide`, and `#provideService`

* **`@Service("shop/CartStore")`** (`@attached(peer, names: prefixed(Provides))` + `@attached(extension, conformances: ServiceKey, ...)`): Generates `ProvidesCartStore` with unforgeable `ServiceWitness<CartStore>`, `ServiceKey` conformance, `.use`, `.useSync`, and `.layer`.
* **`@Environment`** (`@attached(member, ...)`): Applied to `struct AppEnv: ProvidesA, ProvidesB {}`, synthesizes `internal`/non-forgeable witness storage and a compile-time-checked static `AppEnv.layer(_:_:...) -> Layer<AppEnv, E, RIn>` builder.
* **`#mergeLayers(as: (any ProvidesA & ProvidesB).self, layerA, layerB)`**: Freestanding macro synthesizing a local unforgeable environment struct for inline horizontal layer merging without declaring a named `@Environment` struct.
* **`#provideService(S.self, impl, to: effect, remaining: (any ProvidesB).self)`** and **`#provide(layer, to: effect, remaining: (any ProvidesB).self)`**: Freestanding macros for sound partial service/layer elimination across module boundaries.

---

## Testing Support (`EffectTesting`)

`EffectTesting` mirrors Effect 4's `effect/testing/TestClock` module and makes concurrent, time-dependent Swift code completely deterministic and fast.

### `TestClock` & `TestExecutor`

* **`TestExecutor`:** A deterministic single-threaded `SerialExecutor & TaskExecutor` that queues all Swift Concurrency jobs submitted by fibers running under it. It exposes `drainUntilQuiescent()`, executing queued jobs until every live fiber registered with the test runtime has either completed or suspended on an external waiter (e.g., `TestClock.sleep`, `Deferred.await`, `Queue.take`).
* **`TestClock`:**
  * `TestClock.layer(initialTime: Instant = .epoch)` replaces `References.Clock` in `Context` (while capturing the live clock for optional live escapes).
  * `Clock.currentTimeMillis` and `Clock.sleep(_:)` automatically read and schedule against virtual time when `TestClock.layer()` is active.
  * `TestClock.adjust(by duration: Swift.Duration) -> Effect<Void, Never, NoRequirements>`:
    1. Drains `TestExecutor` until all fibers are quiescent.
    2. Pops and wakes sleepers in chronological virtual-time order up to `currentTime + duration`, draining `TestExecutor` to quiescence between each wake-up timestamp (so chained sleeps like `Schedule.spaced(.seconds(1))` fire at exact virtual ticks `1s`, `2s`, `3s`).
    3. Advances `currentTime` to the target time and performs a final quiescence drain.
  * `TestClock.setTime(_ instant:)`: jumps virtual time directly to `instant` with the same chronological wake-up semantics.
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
          .retry(.exponential(.seconds(1)))
          .forkChild()
        )
        #yield(TestClock.adjust(by: .seconds(1)))
        #expect(#yield(attempts.get) == 2)
        #yield(TestClock.adjust(by: .seconds(2)))
        let value = #yield(fiber.join)
        #expect(value == "ok")
      }
    )
  }
  ```

---

## Deviation Ledger (Swift vs. Effect 4.1.7 TypeScript)

Per Principle 8 (*Project the API, own the implementation*), compatibility with Effect 4.1.7 is the default and every intentional departure is recorded here:

| Area | Effect 4.1.7 (TypeScript) | Swift Projection (`CoreEffect`) | Reason |
| --- | --- | --- | --- |
| **Variance & encoding of `Requirements` (`R`)** | Covariant union type `CartStore \| Logger` with `never` for no requirements and `Exclude<R, ROut>` for partial provision. | Contravariant protocol composition `any ProvidesCartStore & ProvidesLogger` with `NoRequirements` (`Any`) for no requirements; unforgeable `ServiceWitness<S>`; `@Environment` / `#mergeLayers` / `#provideService` for multi-service merging and partial elimination; orthogonal `ScopedEffect` for `Scope`. | Swift's nominal type system has protocol composition (`any A & B`, dual to unions) instead of structural union types or `Exclude<R, ROut>`. Contravariant protocol composition preserves full static requirement checking, commutativity, and deduplication natively in `swiftc`. |
| **Multi-error union inference** | `Effect<A, E1 \| E2, R>` automatically forms a union of distinct errors. | Distinct concrete error types in the same `#effect` either map into a sum enum (`.mapError`) or widen to `any Error`. | Swift has no structural union types; a single concrete `Failure: Error` (or `any Error`) is required. |
| **Default generic arguments** | `Effect<A, E = never, R = never>` omits trailing type arguments. | `Effect<Success, Failure, Requirements>` specifies all 3 parameters, supplemented by `PureEffect<A>` and `IOEffect<A, E>` aliases. | Swift structs do not support default generic type arguments. |
| **`dual` (data-first / data-last) & `pipe`** | Functions use runtime `dual` for both `Effect.map(eff, f)` and `pipe(eff, Effect.map(f))`. | Idiomatic Swift fluent methods (`eff.map(f)`) plus static constructors (`Effect.succeed`, `Effect.all`). | Swift's method-chaining syntax replaces `pipe` natively with zero runtime dispatch overhead. |
| **Sequential authoring (`Effect.gen`)** | JavaScript `function*` generators with `yield*`. | `#effect { let x = #yield(...) }` and `@EffectFn` Swift macros lowered to CPS trampoline chains (plus `CoreGenerator` in `CoreEffectRuntime` for compiled TS). | Swift has no language-level generators; outer-first macros provide equivalent readability and zero `async` overhead. |
| **`Option` / `Result` / `Duration`** | Custom `Option`, `Result`, `Duration` modules. | Uses Swift standard library `Optional<T>`, `Swift.Result<Success, Failure>`, and `Swift.Duration` directly (with extension helpers matching Effect's vocabulary). | Principle 6 (*Be native on every platform*): native Swift standard library types interoperate seamlessly with Swift APIs and SwiftUI. |
| **Error constraint** | `E` is unconstrained (`unknown`). | `Failure: Error` in `Effect<Success, Failure, Requirements>`; unconstrained `CoreBox` in `CoreEffectRuntime`. | Integrates cleanly with Swift `Error` / `throw` in hand-written Swift while preserving arbitrary JS error values in `CoreEffectRuntime`. |
| **Default scheduler** | Single-threaded JS event loop. | Swift cooperative thread pool by default in `Effect`; single-threaded FIFO `CoreFIFOExecutor` for CoreScript domains and `TestExecutor` for tests. | Principle 6: native Swift apps expect multi-core Swift Concurrency; CoreScript domains opt into exact JS single-threaded FIFO turn order. |

---

## Verification & Acceptance Criteria

The implementing agent executes inside `github:corescript/core-effect-swift`, treats upstream `effect@4.1.7` (`ddc5b589c6cb1e77b9e0ea6deaf8b9279b2d7050`) as the behavioral oracle, and must satisfy all six verification gates:

### 1. Upstream Effect 4.1.7 Behavioral Test Suite & Cross-Runtime Conformance (Swift Testing)

Port and pass core behavioral test cases from Effect 4.1.7's runtime test suite across every module in scope, and execute the shared cross-runtime conformance scenarios from `github:corescript/core-effect-conformance` (shared across `core-effect-swift`, `core-effect-ts`, and `core-effect-rs`, verified against pinned `effect@4.1.7`):
* **`Cause` & `Exit`:** flat `reasons` ordering, `combine`, `mapError` preserving `Die`/`Interrupt`, recovery rules (`Fail + Interrupt` recoverable vs. `Fail + Die` bypassing typed `catch`/`retry`), `sandbox`/`unsandbox`.
* **`Effect` & `Fiber`:** lazy evaluation, stack safety (100,000+ chained `flatMap`s and trampoline loops without stack overflow), `forkChild` parent-exit supervision, `forkScoped`/`forkIn`, `forkDetach`, `uninterruptible`/`interruptible`/`uninterruptibleMask` nested restoration, `disconnect`, `ensuring`/`onExit`/`onInterrupt`/`onError` ordering, `acquireUseRelease` release guarantees under failure/defect/interruption, `Effect.all` & `Effect.race` sibling interruption and bounded concurrency.
* **`Scope`:** LIFO finalizer ordering, finalizer registration on an already-closed scope running immediately, `.sequential`/`.parallel`/`.parallelN` strategies, combined causes across failing finalizers.
* **`Context`, `Requirements`, & `Layer`:**
  * Compile-time requirement enforcement tests (positive & negative compile-fail tests): missing service protocol rejected at `#yield`, running unprovided `Effect` rejected at `Effect.run`, missing service in `@Environment` / `#mergeLayers` rejected, missing service in `ManagedRuntime.run` rejected, order independence (`any A & B` <-> `any B & A`), deduplication, partial provision via `#provideService` / `#provide`, `ServiceWitness<S>` unforgeable from external test module.
  * Runtime behavior: `Service` and `Reference` inheritance across forks, `locally` scoping, `Layer.effect` scoped resource release on `ManagedRuntime.dispose()`, `MemoMap` sharing across diamond dependencies and nested `Effect.provide`, `local: true` and `Layer.fresh` isolation, `Layer.catchCause` fallback, lazy deduplicated build under concurrent `ManagedRuntime.run`.
* **External Swift Concurrency bridge:** cancelling a Swift `Task` awaiting `runtime.run(effect)` triggers Effect interruption, waits for uninterruptible regions and async finalizers (`Task.sleep` inside `ensuring`) to complete cleanly without throwing premature `CancellationError` inside the finalizer.
* **`TestClock` & `Schedule`:** virtual-time sleeps, chained sleeps, `timeout`, `retry` with `exponential`/`spaced`/`fixed`/`fibonacci`/`jittered`/`upTo`/`while`/`max`/`min`/`concat`, zero wall-clock wait time for hour-long virtual schedules.
* **Concurrency Primitives:** `Ref`, `SynchronizedRef`, `Deferred`, `Queue` (all 3 strategies `.suspend`/`.dropping`/`.sliding`, backpressure wake-up, interruptible blocked `take`/`offer`, `end`/`Done` vs. `fail` termination), `PubSub`, `Semaphore` (including `Partitioned`), `Latch`.

### 2. CoreScript Compiler-Target Parity Tests (`CoreEffectRuntime`)

* Hand-crafted `CoreGenerator` state-machine tests exercising `RawEffect.gen` with `next`, `throw`, `return`, and `finally` unwinding.
* Multi-fiber workloads on `CoreFIFOExecutor` and `CoreWorker`, asserting exact single-threaded FIFO turn ordering matching JavaScript/Node job queue semantics.
* Bidirectional interop between `RawEffect` and typed `Effect<Success, Failure, Requirements>`, including `CoreEffectTypeMismatchDefect` on mismatched boundary assertions.

### 3. Macro Expansion, Control-Flow & Diagnostic Tests (`EffectMacros`)

* `SwiftSyntaxMacrosTestSupport` snapshot tests for `#effect`, `#scoped`, `#scopedEffect`, `#yield`, `#mergeLayers`, `#provide`, `#provideService`, `@EffectFn`, `@Service`, and `@Environment`.
* End-to-end compile-and-run tests for every lowered construct: sequential `#yield`, nested `#yield` left-to-right evaluation order, `guard`, `if`/`else` with and without join continuation, `switch`, `for`/`while`/`repeat-while` with `break`/`continue`/`return`, `do`/`catch`, `defer`, `var` mutated across `#yield`, `throw`, typed error and requirement checking, `any Error` widening, and span/location capture.
* Negative diagnostic tests confirming clear compile-time errors for: `#yield` outside `#effect`/`@EffectFn`, `#yield` inside a nested closure, external `var` mutation across `#yield`, `await` inside `#effect`, and `ScopedEffect` inside non-scoped `#effect`.

### 4. Concurrency Safety & Stress Tests

* Clean build under Swift 6.4 strict concurrency mode with **zero warnings**.
* Thread Sanitizer (`swift test --sanitize=thread`) stress tests covering cancellation storms, high-contention `Queue`/`PubSub`/`Ref`/`Semaphore`/`Deferred`/`FiberMap` workloads, and concurrent `ManagedRuntime` startup/disposal.

### 5. Performance Benchmarks

Measure and record baseline timings (in release `-O` builds) comparing:
* 1,000,000-step pure loop via `#effect` macro CPS chain vs. `CoreGenerator` state machine vs. equivalent Swift `async/await` baseline.
* Fiber fork + join latency on Swift Cooperative Pool vs. `CoreFIFOExecutor`.

### 6. End-of-Implementation Workbench Preview: Runnable Example Program

As a standing Workbench rule for `github:corescript/core-effect-swift` (and codified in the repository's `AGENTS.md` preview contract), **every implementation ends with a runnable example program written using the newly implemented public API**. Unit tests verify correctness, whereas an example program written strictly as an outside consumer is the primary artifact for human evaluation of library ergonomics, type inference, readability, and runtime behavior.

For `CS-0001`, ship and run `Examples/CartDemo` (`swift run CartDemo`) importing only the public `Effect` module (no `@testable import` or `CoreEffectRuntime` internals), demonstrating:
* `@Service` declarations (e.g., `CartStore`, `InventoryClient`, `Logger`), `@Environment` / `#mergeLayers` composition, and `ManagedRuntime` startup/disposal with observable LIFO release of `Layer.effect`-scoped resources.
* Sequential authoring with `#effect`, `#yield`, `@EffectFn`, and `#scoped` exercising statically typed `Success`, `Failure`, and `Requirements` (including partial provision via `#provideService` or `#provide`).
* Structured concurrency (`Effect.all`, `Effect.race`, `forkChild`) alongside concurrency primitives (`Ref`, `Queue`, `Deferred`).
* Transient-failure retry and timeout handling with `Schedule`, plus structured interruption showing uninterruptible `ensuring` / `onInterrupt` cleanup running to completion.
* Clear, human-readable console output covering the happy path, typed failure + retry recovery, cancellation + finalizer cleanup, and graceful shutdown — paired with a companion `EffectTesting` test running the same domain effects deterministically under `TestClock`.

---

## Alternatives Considered

### Dropping `Requirements` (`R`) from Swift's `Effect` Type

Omitting `Requirements` (a 2-parameter `Effect<Success, Failure>` with runtime-only `Context` lookup) would avoid protocol compositions and layer-merging macros, but sacrifices one of Effect's core guarantees—Principle 4 (*Make contracts explicit*) and Principle 3 (*Make trust mechanical*)—in hand-written Swift applications. Contravariant protocol composition (`any ProvidesA & ProvidesB`) with unforgeable `ServiceWitness<S>` restores compile-time missing-dependency checking natively in Swift 6.4 while keeping `Requirements` zero-cost at runtime.

### Parameter-Pack `Requirements<each S>` Instead of Protocol Composition

Representing requirements as a variadic pack `Req<CartStore, Logger>` cannot deduplicate repeated services (`Req<CartStore, CartStore>`), is order-sensitive (`Req<A, B> != Req<B, A>`), and cannot compute subset checks (`Req<A>` inside `Req<A, B>`). Contravariant protocol composition (`any ProvidesA & ProvidesB`) gets commutativity, associativity, deduplication, and subset widening directly from Swift's type checker.

### Closure-Parameter `#effect { yield in ... }` Instead of `#effect { #yield(...) }`

Passing a `yield` handle parameter into `#effect { yield in ... }` adds parameter noise to every effect block and every `@EffectFn` body. Using a nested freestanding `#yield(...)` macro takes advantage of Swift's outer-first macro expansion: Phase 1 still gives full type inference and IDE autocomplete for `#yield(...)`, Phase 2 erases `#yield(...)` cleanly into CPS trampoline steps, and using `#yield(...)` outside an effect block produces a direct compile-time diagnostic.

### Custom Fiber Interpreter Loop Instead of Swift Structured Concurrency

Building a bespoke fiber scheduler and bytecode/closure interpreter in Swift would duplicate Swift's cooperative thread pool, lose native Xcode/Instruments task diagnostics, fight `@MainActor` / `TaskExecutor` integration, and require a heavier bridge for Swift `async` SDK calls. Building directly on Swift Structured Concurrency—while keeping pure steps on a synchronous stack-safe trampoline inside each fiber's `Task`—gives native Swift Concurrency integration without paying `async` suspension overhead on pure steps.

### Single Unified Type Instead of Two Layers

Having CoreScript compile directly to the high-level `Effect<Success, Failure, Requirements>` Swift API would force the CoreScript Swift printer to synthesize Swift `Error` conformances for arbitrary JS error values, synthesize requirement protocol witnesses already checked by TypeScript, and satisfy Swift `Sendable` constraints on single-threaded JS reference objects—reintroducing the double type-checking problem that `VISION.md` explicitly eliminates. Separating `CoreEffectRuntime` (erased compiler target) from `Effect` (typed Swift surface) over one shared runtime engine lets both audiences have the exact API they need.

---

## Future Directions

Follow-up proposals will build directly on `CS-0001`, alongside its companion TypeScript projection ([Proposal 0002](0002-typescript-effect-projection.md), `github:corescript/core-effect-ts`) and sibling Rust projection (`github:corescript/core-effect-rs`):

* **`Stream`, `Sink`, and `Channel`:** Effect 4 pull-based streaming (`Pull`, `Cause.Done`) and bidirectional `AsyncSequence` interop.
* **`Schema`:** Typed codecs, validation, structural equality, and Swift `Codable` / macro integration.
* **CoreScript UI (`Program`) & SwiftUI/UIKit/AppKit Integration:** Elm Architecture `Program` runtime in Swift with `@Observable` / SwiftUI bindings so hand-written SwiftUI apps can adopt CoreScript UI's architecture before compiling from TypeScript.
* **Platform Services (`HTTP`, `SQL`, `FileSystem`, `Keychain`):** Apple-native service layers over `URLSession`, SQLite, Foundation, and Security.
* **Kotlin & C# Projections:** Applying the same two-layer pattern (erased compiler runtime + idiomatic typed host surface) and shared `core-effect-conformance` suite alongside `core-effect-swift`, `core-effect-ts`, and `core-effect-rs` when Android and Windows targets begin.
