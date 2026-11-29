# 0001: Work and outcomes in the standard library

Status: Draft. The payload rule for enums is approved; the standard-library and keyword changes below are proposed.

A todo importer needs to keep every invalid row so the user can correct it. A save operation needs to stop on the first invalid row. Both can use the same validator: it returns a `Result`, and only the save operation asks for the value with `try result.get()`. The same distinction applies to asynchronous work: obtaining a value that *can* fail is different from asking for its success.

| Type | What a caller holds | Where failure becomes observable |
| --- | --- | --- |
| `Result<Success, Failure>` | A completed application outcome | Match either case, or call `.get()` |
| `Promise<Success, Failure>` | One pending or settled execution | `await` observes its settlement |
| `Effect<Success, Failure, Services>` | A reusable description of one computation | `yield` executes it in the current run |
| `Stream<Success, Failure, Services>` | A reusable description of zero or more elements | `for await` pulls elements; `yield` drains the stream |
| `Exit<Success, Failure>` | The terminal outcome of one run, after cleanup | Match success or inspect its cause |
| `Cause<Failure>` | The reason a run ended unsuccessfully | Distinguish expected failure, defect, and interruption |

`Success` is the value an operation produces, or the element type of a stream. `Failure` is the type of an expected failure. `Services` names the services the caller must supply. `never` denotes an empty set of possible failures or required services. This proposal uses CoreScript's existing `try`, `throw`, `catch`, `await`, and `yield` vocabulary. It adds no `effect` block.

## Result and the payload rule

```ts
enum Result<Success, Failure> {
  Success(value: Success),
  Failure(error: Failure),
}
```

`Result` is an ordinary generic payload enum. `Failure` can be any data, including a list of invalid fields. Constructing, returning, or matching a `Failure` has no `throws` effect. When `Failure` is a checked throwable type, `result.get(): Success throws(Failure)` returns the success payload or throws the failure payload. For `Result<Success, never>`, `.get()` needs no `try`. There is no implicit extraction by `try result`, `await`, or `yield`.

For every payload enum, derive value equality, hashing, transfer between actors, and serialization **independently**. A concrete enum type has each guarantee only when the payload types of every possible case have that guarantee. Check after substituting generic arguments, recursively; an uninhabited case imposes no requirement. Equality compares the case and its payloads, and hashing uses the same fields. Generic code needs evidence for the operation it uses. It cannot compare two `Result<Success, Failure>` values by content merely because their outer type is `Result`.

For example, `Result<int, string>` admits value equality and can cross actors. `Result<FileHandle, string>` can be matched locally, but a mutable handle prevents that type from crossing actors, even if one particular instance is a `Failure`. An actor reference may cross actors but prevents serialization. Wrapping a mutable object in a user-defined enum also cannot make it admissible in a deeply immutable record or tuple. These rules apply equally to `Exit` and `Cause`.

## Checked failure at the point of use

| Operation | `Failure` provably `never` | `Failure` possibly inhabited |
| --- | --- | --- |
| Synchronous call declared `throws(Failure)` | `parseTitle(raw)` | `try parseTitle(raw)` |
| Observe a promise | `await pending` | `try await pending` |
| Run an effect, including a stream as an effect | `yield work` | `try yield work` |
| Consume a stream element by element | `for await (const element of source)` | `for try await (const element of source)` |

A generic `Failure` counts as possibly inhabited unless the checker can prove otherwise. The marker is required even inside a `try` statement. It covers the indicated operation: a factory that can throw *before* producing its promise, effect, or stream still needs its own call-site marker. The existing expression forms `try?` and `try!` convert an expected failure to `undefined` or a trap, respectively. A loop has no result to unwrap; handle a fallible loop with `for try await` and a surrounding handler or propagate its failures.

CoreScript's [rule for `throw`](../DESIGN.md#one-dialect-one-rule) also bounds the checked failure channel of authored promises, effects, and streams: `Failure` must be an `Error` subtype, a union of such types, or `never`. A nonthrowable failure payload can still travel as data in `Result`. The examples use nominal application errors derived from `ExpectedError`, an `Error` subclass. An explicit checked `throw` contributes its operand's type to the escaping failures. A trap, runtime interruption, or unmapped foreign exception has a distinct origin; it cannot enter the checked channel just because its object matches an error class. `Failure = never` rules out only expected failure.

```ts
function submitDraft(title: string): Effect<SubmitResult, StoreError, Todos> {
  return new Effect(function* () {
    try {
      const todo = try yield addTodo(title)
      return SubmitResult.Added(todo)
    } catch (error: EmptyTitle) {
      return SubmitResult.NeedsTitle
    } catch (error: DuplicateTitle) {
      return SubmitResult.AlreadyExists
    }
  })
}
```

Here `addTodo` can fail with `EmptyTitle | DuplicateTitle | StoreError`. Typed `catch` clauses test the failure in source order. A filter must be runtime-testable, such as a nominal error class; an erased interface or free type parameter is invalid. A clause wholly covered by an earlier clause is unreachable and rejected. A final untyped `catch (error)` binds the remaining type, here `StoreError`. Without that clause, the same error propagates unchanged. A throw inside a handler goes to an enclosing handler, never to its siblings. `finally` runs on every exit, including defect and interruption; an ordinary handler cannot recover either. This chooses `try { … } catch` over the `do { … } catch` alternative in [DESIGN.md](../DESIGN.md#open-questions).

## Promise: one settlement

Calling an `async` function starts its body immediately. `new Promise(executor)` calls the executor immediately. Awaiting the same promise twice observes one settlement. On JavaScript the value is a native `Promise`; `Failure` adds a checked contract without introducing a wrapper class or changing microtask ordering.

```ts
export async function loadTitle(reader: TodoReader, id: TodoId): Promise<string, StoreError | TodoNotFound> isolated(caller) {
  const todo = try await reader.find(id)
  if (todo === undefined) throw new TodoNotFound(id)
  return todo.title
}
```

The checker infers `Failure` from escaping checked throws, `try await`, and adoption of other promises. An async `return reader.find(id)` carries the returned promise's possible rejection even without an `await`; a lexical catch around that `return` cannot intercept a later rejection. `return try await reader.find(id)` observes it inside the handler region. For construction, include typed `reject(error)`, checked throws escaping the executor, and rejections adopted by `resolve(otherPromise)`. A promise chain likewise carries unhandled rejection and failures introduced by its callbacks.

An authored async export spells both type arguments, including `Promise<Success, never>` for a promise with no expected failures. It has no separate `throws(Failure)`: even a throw before the first `await` rejects the promise. A synchronous factory may still declare `openRequest(): Promise<Response, NetworkError> throws(InvalidConfig)`. `const pending = try openRequest()` and `const response = try await pending` mark two different failure sites.

An imported TypeScript `Promise<Success>` has an `unknown` rejection reason. A checked adapter or API note must classify expected rejections before the promise is used with a narrower failure contract; an unclassified rejection remains a foreign defect. Never infer `never` from the missing parameter. Native JS `.catch()` still sees *any* rejection and its argument is `unknown` at that boundary.

## Effect: one result per run

`new Effect(function* () { … })` stores a generator factory. Arguments and captures are evaluated normally, but construction neither calls the factory nor looks up a service. Each run calls the factory for a fresh iterator. Reusing the description repeats its work; an already-started promise captured from outside still represents one execution.

```ts
function addTodo(raw: string): Effect<Todo, EmptyTitle | DuplicateTitle | StoreError, Todos> {
  return new Effect(function* () {
    const title = try validateTitle(raw).get()
    const store = yield Todos
    return try yield store.insert(title)
  })
}
```

In this example, `validateTitle` returns `Result<string, EmptyTitle>`. `Todos` denotes an infallible service lookup whose result is the store and whose requirement is `Todos`. `insert` can fail with `DuplicateTitle | StoreError`. The caller can build `addTodo(raw)` before supplying the store.

The checker recognizes the resolved standard constructor, including through an import alias. Only its generator body gets the driver contract. At each `yield child`, the driver executes that child in the current execution, sharing services, isolation, interruption, and cleanup ownership. On success, the expression produces a value of the child's `Success` type. Expected failure takes the exceptional edge *at that yield*, so a surrounding typed `catch` works. The checker infers each yield separately, unions child requirements and unhandled failures, and checks the resulting contract against any enclosing return annotation. An annotation cannot hide a new requirement. `return value` supplies the success result as written; returning a child effect does not execute or flatten it.

Ordinary and nested generators retain ordinary `yield` and `yield*` delegation. A cold effect has no implicit iterator for `yield*`, no `then`, and no implicit run on `await`. Discarding a cold effect as an expression statement is a diagnostic: no work was performed. An explicit host runner bridges to a promise, for example `Effect.runPromise(work): Promise<Success, Failure>` when `Services` is `never`. Sequencing a child never starts another root run.

Providing a service removes that requirement from `Services`. The compiler still records capabilities used by the implementation when the work runs: supplying a live store can close `Todos` while leaving database access visible in review. Capturing actor-isolated state also restricts where the work can run. `Services = never` proves neither purity nor permission to move the closure to another actor.

## Stream: elements during iteration, `void` on completion

The proposed subtype relation is `Stream<Success, Failure, Services> <: Effect<void, Failure, Services>`. Each pull that yields an element produces a value of type `Success`. The single effect result means that consumption completed normally. This works for an empty stream and needs constant consumer memory even for an unbounded source. Taking the first element implicitly would skip later work and failures; collecting every element implicitly could exhaust memory.

```ts
function consume(updates: Stream<Todo, StoreError, Todos>): Effect<void, StoreError, Todos> {
  return new Effect(function* () {
    for try await (const todo of updates) {
      if (todo.completed) break
    }
  })
}

function drain(updates: Stream<Todo, StoreError, Todos>): Effect<void, StoreError, Todos> {
  return new Effect(function* () {
    const finished: void = try yield updates
    return finished
  })
}
```

`drain` pulls to normal end, propagating failures and discarding each element. A stream that never ends keeps the yield suspended until failure or interruption. Upcasting `updates` to `Effect<void, StoreError, Todos>` changes none of this behavior.

Every [native `extension`](../DESIGN.md#extensions) on `Effect` is available on `Stream` under the same constraints, with `Success = void`. On a stream of todos, `.map(reportCompletion)` calls `reportCompletion` once on successful completion. `.mapElements(formatTitle)` instead calls `formatTitle` for each todo. `.take(count)` returns a stream that ends after at most `count` elements and closes upstream. Building any of these descriptions leaves the source unopened.

```ts
extension Effect {
  replacingSuccess<Replacement>(value: Replacement): Effect<Replacement, Failure, Services> {
    return this.map(() => value)
  }
}

const firstThree: Effect<string, StoreError, Todos> =
  updates.take(3).replacingSuccess("finished")
```

`take` resolves on `Stream`; `replacingSuccess` resolves on its `Effect` supertype. The result is one `"finished"` even if the stream ends empty, and a `StoreError` still propagates. Dot calls compose the two extensions without a pipe operator or an implicit conversion.

A stream describes a source; each consumption opens a fresh cursor. A JS `AsyncIterator` is that *cursor*. On JS a closed stream (`Services = never`) exposes `[Symbol.asyncIterator]()` and can be consumed by ordinary JS `for await...of`. A factory of async iterables can back a stream; it must be able to open a cursor per consumption. A single already-open iterator does not promise replay, and opening a fresh cursor does not promise identical elements from a live store.

`for await` and `for try await` use the same pull protocol. The extra `try` declares checked failure when acquiring, pulling, or closing the stream. In an Effect generator the loop is a contextual suspension point: the enclosing effect inherits the stream's `Services` and drives pulls in its current execution, without making the generator `async`. In an ordinary async function, or before exposing the stream to JS, all services must already be supplied. A synchronous function with no such driver cannot suspend to consume a stream.

For either spelling the lowering follows [`for await...of`](https://tc39.es/ecma262/multipage/ecmascript-language-statements-and-declarations.html#sec-runtime-semantics-forin-div-ofbodyevaluation-lhs-stmt-iteratorrecord-iterationkind-lhskind-labelset):

1. Evaluate the source expression once and acquire one async iterator, binding this consumption's services and lifetime. JS uses `[Symbol.asyncIterator]()`; a native target may use an equivalent cursor.
2. Await one `next()` result. If `done` is true, exit normally. Otherwise bind `value` (including `undefined`) and run the body. Request the next element only after the body finishes or continues this loop.
3. On `break`, an outward `return`, or a body throw, perform async iterator close: call `return()` if present and await it before control leaves the loop. Preserve the JS close precedence: a body throw wins over a close rejection; a close rejection on an otherwise successful `break` or `return` propagates.
4. Natural end and a rejected `next()` are producer terminal paths. The loop does not call `return()` on either path. A CoreScript producer must finish its own cleanup before reporting either outcome. Interruption also closes the owned cursor exactly once and waits for cleanup; a foreign operation can only be stopped cooperatively.

Thus a loop may process several elements before an expected failure reaches its handler. No element represents end or failure. JavaScript code using the iterator directly sees a rejected pull; checked CoreScript code observes the same failure at the loop header.

## Exit and Cause: observing termination

```ts
enum Exit<Success, Failure> {
  Success(value: Success),
  Failure(cause: Cause<Failure>),
}

enum Cause<Failure> {
  Fail(error: Failure),
  Die(defect: unknown),
  Interrupted,
}
```

An `Exit` describes a run whose cleanup has finished. `Cause.Fail(error)` carries the same expected error a `try yield` would propagate. `Die` records a trap or foreign defect; `Interrupted` records that the owner stopped the work. Neither case widens `Failure`. A supervisor can therefore observe `Exit.Failure(Cause.Interrupted)` even for `Effect<void, never, never>`. Reading an exit does not rerun the work.

Two operations expose the difference to callers:

| Operation | Signature | Observation |
| --- | --- | --- |
| `Effect.result` | `Effect<Success, Failure, Services> → Effect<Result<Success, Failure>, never, Services>` | Converts only expected failure to data; defect and interruption still terminate the run. |
| `Effect.runPromiseExit` | `Effect<Success, Failure, never> → Promise<Exit<Success, Failure>, never>` | Starts one owned run and reports its terminal outcome, including defect or interruption, to the observer. |

`yield Effect.result(addTodo(title))` needs `Todos` but no `try`. Interrupting the save cannot turn it into a `Result.Failure` for the form. A test observing the same cancellation at the runner receives an `Exit.Failure` instead. The three `Cause` cases describe a single terminal reason; aggregating failures across concurrent runs is outside this proposal.

## Implementation and conformance

On JavaScript, erase the promise's second type parameter and lower Effect generators to a driver that can resume each yield with a value or deliver a classified failure there. A single native `catch` plus an `instanceof` test on an arbitrary rejection cannot implement the failure boundary. Backends must preserve its origin across suspension and run `finally` during unwinding. Lowering Stream consumption in an Effect generator must also allow suspension while awaiting close. Async iteration, typed catch dispatch, and conditional enum guarantees need the same observable behavior on native targets. Programs that use the driver pay for its runtime; ordinary calculations do not need it. This qualifies the [web target's runtime budget](../VISION.md#multi-target-compilation).

Conformance examples for the checker and each runtime:

| Given | Required observation |
| --- | --- |
| Await one promise twice; run one cold effect twice | One executor call; zero factory calls at construction and two across the runs. |
| Change a child's `Failure` from `never` to `StoreError` | Bare `await`, `yield`, or `for await` at the corresponding use is rejected, even inside a handler. |
| Yield an effect producing a `Todo`, then one producing an `int` | Each expression has its own success type. A missing service diagnostic names the yield that introduced it. |
| Catch `EmptyTitle` before a final untyped handler | The latter binds only the remaining errors. A defect bypasses both; `finally` still runs. |
| Iterate a stream that emits `undefined`, then ends | The body runs once. Yielding that stream as an Effect completes with `void`, as does yielding an empty stream. |
| Break after one emission while `return()` is suspended | No second pull. The enclosing computation cannot resume until close finishes. |
| A stream emits once and then fails with `StoreError` | Iteration processes one element before failure. Both direct yield and yield after upcast propagate `StoreError`. |
| Try to send a custom enum containing a mutable handle across actors | The checker rejects it by the same payload rule as `Result<FileHandle, string>`. |

Service declaration and provisioning APIs, public fiber and scope types, scheduling, retries, layers, and the wider stream operator library belong in later proposals. This one specifies what a consumer can observe with six types, including which failures an application handler can recover from and when a stream reader releases its source.
