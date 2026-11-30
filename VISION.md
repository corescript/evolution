# A Vision for CoreScript

> This is a prospective vision document. Nothing described here is implemented yet. It records the goals of CoreScript and the basic approach to reaching them, in enough detail to argue with. Concrete designs will be proposed and reviewed one at a time through the CoreScript evolution process, and that review may reject or revise what is sketched here. All code, package names, and generated output shown are illustrative.

## Introduction

A product that ships as a server, a web app, an iOS app, and an Android app has four implementations of much of its logic and four sets of tests, written in three or four languages, and all of them must agree. Making the server authoritative removes some of the duplication, and generating types removes a little more. Validation, state machines, formatting, navigation, caching, and offline behavior are still written once per platform, and the copies drift.

Agents write most of that code now. Writing it has become cheap, and knowing that it is right has not. A reviewer facing four implementations has two questions tangled together: whether the code meets the requirements, and whether the implementations agree with one another. The second question is mechanical. One shared implementation answers it once and leaves human and agent judgment for the first.

Some duplication is the price of a good product. An interface should be built with the toolkit native to its platform: the DOM on the web; SwiftUI, UIKit, and AppKit on Apple platforms; Jetpack Compose and Android's views on Android; WinUI on Windows. Each has its own conventions and capabilities, and an interface that ignores them feels foreign. So views are written once per platform. Business rules, the state behind each screen, service contracts, navigation, validation, and formatting have no reason to differ.

CoreScript is a way to write that whole product in TypeScript. It has five parts:

- A strict subset of TypeScript. A CoreScript program is an ordinary TypeScript program, accepted by every tool that accepts TypeScript, written without the features that only a JavaScript engine can run.
- A compiler from that subset to native platforms. Its first back end prints Swift source, with Kotlin and C# to follow, and the app that ships contains no JavaScript engine. On the web and on servers the same source runs as JavaScript, and no compiler of ours is needed.
- TypeScript declarations generated from each platform's SDK, which describe its APIs exactly as they exist there, so that code written against UIKit or SwiftUI compiles call for call.
- Node's built-in modules on every native target, as many as each platform allows, each implemented over the platform's own APIs, so that packages written for Node can be compiled as well.
- The Effect programming model as the standard library. First-party packages under `@corescript/*` provide Effect's API from an implementation of our own. One of them, CoreScript UI, builds on Effect UI so that a feature's behavior is written once and its view once per toolkit.

The language is TypeScript, unchanged. A language of our own, or a dialect of TypeScript, could add clauses for failure and capabilities, value types, pattern matching, and actors, and it would need a compiler and tools to hold them. [Effect](https://effect.website) makes the clauses unnecessary: it states how a function can fail and what it needs in an ordinary type, `Effect<Success, Failure, Requirements>`, which the stock type checker already enforces. [nativescript-compiler](https://github.com/nstudio/nativescript-compiler), published in November 2026, shows that a compiler can start without generating machine code: it compiles whole TypeScript applications to Swift and Kotlin source with no engine in the release build, and it checks its output against Node.

CoreScript's bet is that an agent writing strict TypeScript in the Effect style, with each platform's SDK visible as types, can build a product whose shared code has one implementation and whose every screen is native, using the tools that exist today plus one compiler.

## Principles

Eight principles govern the design. Later sections refer to them by number.

1. Agents are the primary users. The language, documentation, and tools should be designed for agents to discover operations, make changes, observe behavior, and verify results. Humans set intent and judge outcomes through running software and evidence. A feature is incomplete until an agent can exercise and inspect it.
2. Stay inside TypeScript. Every CoreScript program is a TypeScript program and means what TypeScript says it means. The subset only removes. We add no syntax and change no semantics, and nothing we ship changes what TypeScript's checker decides. Whatever CoreScript has to express, it expresses in types and libraries that existing tools already understand.
3. Make trust mechanical. Move every obligation the system can reliably check into the compiler or verification tooling. Distinguish static guarantees from test evidence and human judgment. Every guarantee has an explicit boundary, and every verification result belongs to exact inputs. Human attention should concentrate on intent and the obligations that remain.
4. Make contracts explicit. Failure, suspension, and execution context belong in declarations. Inputs that affect application behavior enter through declared state or capabilities. An agent should be able to use an abstraction correctly from its contract. APIs should be self-documenting. Any and all conveniences must preserve the ability to reason locally.
5. Specify once. Express schemas, state transitions, service contracts, and other mechanically checkable specifications as authoritative declarations. Derive the artifacts that platforms need from them. Give portable code one defined meaning, and hold every backend to it. Whenever two representations must agree, make their agreement the system's responsibility.
6. Be native on every platform. Use the host's controls, libraries, and runtime primitives. Preserve shared behavioral contracts while allowing platform-specific presentation and interaction. Prefer an explicit platform implementation when a universal abstraction would sacrifice fidelity. On the web, that includes respecting download size and using JavaScript's existing primitives.
7. Grow through libraries. Keep the language's semantic core small. Build domain vocabularies through ordinary types and userland composition before introducing compiler features. Provide extensive, canonical, well-documented libraries so agents have a consistent target. Specialized abstractions must remain subject to the same verification rules as ordinary code.
8. Project the API, own the implementation. Where a well-specified public API and its tests already exist, treat them as the specification and write the implementation our targets need. Stay compatible wherever we can, and record every place we cannot.

Principle 5 asks for one meaning everywhere, and principle 6 asks for the host's own primitives on each platform. That tension is the project. We resolve it by giving shared code the meaning it has on a JavaScript engine, on every target, and by writing each platform's presentation separately against that platform's own toolkit.

Principle 2 fixes the size of the core that principle 7 keeps small: it is TypeScript's, and CoreScript adds nothing to it. Every addition is a library, a set of generated declarations, a diagnostic, or a compiler that reads ordinary TypeScript.

## A strict subset of TypeScript

The subset has a short definition. A CoreScript program type-checks under the stock TypeScript compiler with a fixed strict configuration, and it uses nothing on a list of refused constructs. No file extension, directive, or preprocessing step marks it as CoreScript.

One rule decides what goes on that list:

> A program in the subset does on every target what it does on a JavaScript engine. Where the compiler cannot keep that promise, it refuses the program at the construct, with the file, the line, and a suggested rewrite. It never ships code that behaves differently.

The reason is the agent's loop. A refusal is cheap: the agent reads it and changes the code. A silent difference between the browser build and the iOS build is the expensive kind of mistake, and it is the kind that four hand-written implementations produce today. The rule also gives shared code an oracle outside our own implementation, because the same source runs under Node unmodified. [Verification](#verification) builds on that.

nativescript-compiler follows the same rule and sorts its refusals into three classes, which we adopt. Limits are things only an engine can do. Exclusions are things a compiler could support and that we choose to leave out. Gaps are compiler bugs, reported as such and then fixed. Its limits and exclusions are our starting list:

- Code that needs an engine at run time: `eval`, `new Function`, `with`, and `import()` or `require()` of a computed specifier.
- Interception and reflection: `Proxy`, `Reflect`, and `__proto__`. To these we add changes to a prototype after its class is declared.
- Shared memory: `SharedArrayBuffer` and `Atomics`.
- Finalization: `FinalizationRegistry`, whose timing a reference-counted host and a garbage-collected host cannot make agree.

CoreScript refuses one more group, which that compiler has to accept: ways for a type to be wrong at run time. The applications and plugins it compiles already contain such code, so it trusts a type only where TypeScript proves it and holds everything else as a dynamic value. Its own fuzzing shows what a wrong type costs. When a value the types rule out is pushed through `any` into a typed slot, the compiled program fails to match Node in 63.5% of 85,193 variants on Swift and 69.0% of 75,815 on Kotlin. CoreScript has no existing code to accept, so the subset closes each of those ways where it is written. `any` is refused outright, and so is a comment directive that silences the checker. A non-null assertion and an index read that TypeScript leaves unchecked are allowed, and the compiled code checks each one when it runs. Data the checker cannot vouch for, such as parsed JSON or a stored record, enters through a schema that checks it once at the boundary and yields a typed value or a typed failure.

Those run-time checks are the rule's one exception. A check that fails is a defect in the program, and the compiled code throws a `TypeError` at that line. A JavaScript engine performs no such check and would carry `undefined` onward, so the two builds can differ there. They differ only in a program whose types were already wrong, and the native build is the one that reports it. A type assertion that narrows gets the same treatment. `value as Dog`, where `value` is an `Animal`, claims more than the checker knows, and TypeScript takes the claim on trust. The compiled code checks the claim wherever the runtime library can test for the target, which covers a class, a primitive, and a tagged member of a union. Where it cannot, the compiler refuses the assertion, and a schema does the job. An assertion that widens a type claims nothing and is always allowed.

The subset binds the code that a native target compiles, and nothing else. The compiler follows imports from each target's entry point. A module reached only from the web entry or the server entry is ordinary TypeScript and may use any package on npm. Shared code has to be in the subset because every target reaches it. A DOM view does not, because only a browser runs it.

A dependency of shared code is compiled as shared code is. It has to ship TypeScript source and stay inside the subset, and a declaration file alone is never taken on trust for a native target, because a declaration can claim a type that the JavaScript behind it does not return. Importing Node's built-in modules does not put a package outside the subset, because [those modules exist on native targets](#nodes-apis-on-native-platforms). A package that fails either test is still usable from modules that only the web or a server reaches. Where shared code needs one, the part a product uses is ported, with the package's own tests as the oracle. Holding dependencies to the rules for authored code keeps some packages out, and a count of how many widely used ones it excludes is what would reopen the decision.

Refusals are reported where an agent is already looking: as diagnostics in the editor and from the project's check command, each with a stable code and a rewrite. The check covers the import graph of every native entry point, so a violation is reported there, before any native build starts.

Delivering them takes no change to what TypeScript decides, and there are two ways to do it. TypeScript 7 does not load the language-service plugins that earlier versions did. In their place, TypeScript 7.1 publishes an API through which a separate process reads a checked program, and its language server opens the same API onto the projects an editor has open, unsaved files included. A rule can be written against that API today with nothing patched. We wrote one as a plugin for stock Oxlint, and it found every Effect that was built and never used in a hundred generated files. The other way is a build of the checker with the rules compiled in, which is Effect's answer: [`@effect/tsgo`](https://github.com/Effect-TS/tsgo) applies 33 patches to tsrs, adds 39 Rust crates of its own, and runs in place of the stock compiler. We lean toward the second. `@corescript/tsrs` would be CoreScript's own build of tsrs, with the subset's refusals, our lint rules, and Effect's diagnostics compiled in, and `@corescript/language-service` would be its side in the editor. A program is then checked once, in one process, and the compiler's front end reads types from that same process. The cost is a set of patches carried against a compiler that changes every few days, and how small that set can be is an [open question](#open-questions).

Everything else is the TypeScript toolchain as it stands: formatters and linters, Vite and the other bundlers, Vitest, and Git. We build none of them. A CoreScript program also still type-checks under the stock compiler, which is what keeps it TypeScript. A package from npm works wherever it stays inside the subset, and whether npm can also carry everything a CoreScript package needs is an [open question](#open-questions).

Staying inside TypeScript has a price. `===` on two objects compares identity, so value equality is a library call. There is no `match` expression, no marker at a call that can fail, and no keyword for isolation. Each has a library counterpart described below: schemas with structural equality, `Match`, the failure channel of an Effect, and fibers. We judge the trade worth making, because an agent has seen TypeScript and Effect in volume and has never seen a new dialect.

## Compiling to Swift

One source compiles for every platform a product ships on.

| Target | What ships | Built by | Stage |
| --- | --- | --- | --- |
| Web | The source itself, as JavaScript | Vite or any other bundler | First release |
| Server | The same, on Node, Bun, or Cloudflare Workers | The same tools | First release |
| Apple platforms | Swift source generated by CoreScript | Xcode and Swift Package Manager | First release |
| Android | Kotlin source | Gradle | Later |
| Windows | C# source | The .NET toolchain | Later |

The compiler is written in Rust. It ends in back ends that plug into one lowered form, which [One checker decides](#one-checker-decides) describes, and nothing before that form depends on what a back end produces. The first back ends print source in a host's own language, because a printer is the easiest back end to build and the best one if it can be made to work. A back end that produces something lower stays possible for a host where printing source proves too hard, and it is a [future direction](#future-directions).

The objection to emitting source is that every construct then has to type-check and mean the same thing in three host languages, which makes the smallest of the three the real language. We weigh that cost against what source output buys:

- The host compiler owns contracts we would otherwise reimplement. In the macOS 27.2 SDK, `@export(implementation)` appears 856 times in SwiftUI's module interface and 435 times in SwiftUICore's, `ViewBuilder.buildBlock` included. A declaration marked that way exports no symbol, and every client compiles its body. Jetpack Compose has the same shape on Android, where a compiler plugin rewrites each composable function. Emitting Swift and Kotlin hands that work to the compilers it was written for.
- Platform calls are direct. Generated Swift calls UIKit the way hand-written Swift does, with no bridge, C ABI, or marshalling layer in between.
- The platform's toolchain does the rest: optimization, code signing, store builds, and crash symbolication. nativescript-compiler writes a `#sourceLocation` directive before each translated statement, so a crash report from a release build resolves to a `.ts` file and line.
- The output can be read. An agent or a person can open the generated Swift, step through it in Xcode, and see what a line of TypeScript became.

A runtime library answers the half of that objection that concerns meaning. Each host has one, written by hand in the host's own language, and generated code calls into it. Where a host language lacks something JavaScript has, the runtime library supplies it: an `undefined` distinct from `null`, arrays with reference identity, maps that keep insertion order, promise jobs in specification order, and generators. The runtime library comes first when the work is divided. A behavior that can be written once in Swift, where it can be read and tested on its own, is written there, and the compiler emits a call to it in place of a translation of its own. That keeps the compiler small and its output plain. nativescript-compiler shows the approach working and shows its size. Its runtime library for Apple platforms is 39 hand-written Swift files and about 21,000 lines, with a regular-expression engine of its own. The half that concerns type checking is the subject of [One checker decides](#one-checker-decides), below.

The runtime library aims to carry all of ECMAScript's built-ins, with `Date`, `Intl`, and regular expressions included, because CoreScript has to serve code that does not use Effect for everything. The first release carries as many of them as it can, and test262 measures what is there.

nativescript-compiler has already faced most of the decisions a compiler like this one has to make. Its answer is our default: we take it unless we have a reason to differ, and where this document differs it gives the reason. Values are the first case. That compiler holds a value natively wherever the program shows what the value can be, and CoreScript starts from the same mapping.

| TypeScript | Swift |
| --- | --- |
| `number`, `string`, `boolean` | `Double`, `String`, `Bool`, optional where the program can leave the slot empty |
| An interface or object literal type | A generated final class with stored fields |
| A class | A class |
| An array | An array type from the runtime library that keeps reference identity |
| A function | A closure, or a function object where identity matters |
| `null` and `undefined` | Two distinct empty states |
| A closed union of tagged structs | An enum with associated values, as a candidate |

The first six rows are its mapping today, and each needs testing against the rule above. TypeScript's interfaces are structural and its objects have identity, so one object can be used as two unrelated interfaces and compared with `===`. That compiler generates a class per shape, falls back to access by name, and refuses a conversion that would have to copy, and we start from all three. The last row is a candidate of ours and a departure from it. Effect models a closed set of alternatives as a union of tagged structs, and a library written for the compiler can declare such a union so that the compiler knows it is closed. An enum value has no identity, so the mapping holds only where identity cannot be observed, and we would adopt it only with a measurement that shows what the departure buys.

Numbers and strings follow that compiler as well. A `number` is converted at each platform call that takes an `Int` or a `CGFloat`, and a string is held as a Swift `String`, with a literal that contains a lone surrogate refused. Where the compiler can prove that a `number` only ever holds an integer, as a loop counter does, it holds an `Int` and skips the conversion.

nativescript-compiler also keeps a dynamic path. A value typed `any`, or one the checker cannot type, is held as `Any?` and read and written by name through its runtime library, which is how it compiles code that was never written for it. The subset's rule about honest types exists to close that path in authored code, so that shared code can compile to typed Swift throughout.

A CoreScript program keeps JavaScript's execution model on every host: one thread of execution, each job run to completion, and a queue between turns. Fibers interleave on that thread. On Apple platforms it is the main actor's thread, where UIKit, AppKit, and SwiftUI require their callers to be. One thread is not enough for a native app, so work that has to leave it gets an abstraction of its own, modeled on Effect's [workers](https://effect.website/docs/v4/api/effect/workers/Worker): a worker is a typed channel to code that runs on a thread of execution of its own, shares nothing with its caller, and exchanges messages with it. Browsers and Node back that interface with their own workers. On Apple platforms each worker is a Swift actor whose executor the runtime library supplies. Behind that executor is another instance of the runtime library's own job queue, the one that gives the main thread JavaScript's order of jobs, so a worker keeps that order too. A prototype of the arrangement, with a thread behind each executor, ran each worker's jobs in order on a thread of its own.

Generators show how the work is divided between the compiler and the runtime library. Swift has no generators, and `Effect.gen` with `yield*` is how nearly all shared code is written, so whatever stands in for one sits under every line. The runtime library says what a generator is: a protocol that extends Swift's own `IteratorProtocol` and `Sequence` and carries JavaScript's `next`, `throw`, and `return`, with a second protocol over their `async` counterparts. The compiler prints each generator function as a class that conforms to it, with the body turned into a state machine.

```ts
function* computation(): Generator<number, number, number> {
  const a = yield 10;
  const b = yield a * 2;
  return a + b;
}
```

```swift
func computation() -> some Generator<Double, Double, Double> {
  final class computation_Generator: Generator {
    private var state = 0
    private var a = 0.0
    private var b = 0.0

    // The body as a state machine, with one case for each stretch between two yields.
  }
  return computation_Generator()
}
```

The body's transformation is the one TypeScript's own compiler performs when it targets ES5, where this function becomes a `switch` over three numbered states with `a` and `b` hoisted out of it. nativescript-compiler lowers a body to continuations that its runtime library resumes, and we depart from it here on cost. In a first measurement of a counting loop, on one machine, a class of the shape above cost under 2 ns per step, a generator that resumes continuations about 42 ns, and one whose body is an ordinary `async` function, resumed in place by an executor of the runtime library's, about 177 ns. A generator is also an ordinary Swift sequence, so a `for...of` over one is printed as Swift's own `for` loop wherever the generator cannot throw and the loop cannot leave early.

Swift also counts references, and JavaScript programs form cycles freely. nativescript-compiler breaks selected cycles with weak back references and weak captures that its runtime library configures by hand, and it has no cycle collector. A weak reference can free a parent that a live child could still reach in JavaScript, so CoreScript's runtime library collects cycles, which is a second departure. The compiler prints, for every class it generates, how to list its references and how to drop them, and the runtime library finds the objects that only their own cycles keep alive, the way CPython's collector works beside its reference counts. Swift supplies neither of the two things such a collector needs. The working assumption is that reference counts come from two functions that were not made for the purpose, the Swift runtime's `swift_retainCount`, which is not public API, and Core Foundation's `CFGetRetainCount`, which Apple documents as a debugging aid, backed by a count the runtime library keeps for itself. The assumption for tracing is that the compiler prints each closure as an object with its captures as fields, because a reference held in Swift's own closure storage cannot be read. A prototype on those terms freed a cycle that ran through a closure and left a reachable one alone, and a spike has to confirm both assumptions on a real program. Kotlin and C# run on tracing collectors, so the problem is Swift's alone.

On the web and on servers our compiler is not needed. A project builds with Vite and runs under Node as any TypeScript project does, and that is what makes the JavaScript build a reference for the native one. A back end that prints optimized JavaScript is a [future direction](#future-directions), and no program will need it to be correct.

Hand-written Swift and compiled CoreScript call each other. An exported effect gets an `async throws` entry point, and the declaration generator reads an app's own Swift modules as it reads an SDK, so a product with existing Swift code can adopt CoreScript one module at a time.

### One checker decides

Emitting source puts a second type checker behind the first. TypeScript accepts a program, the compiler prints Swift, and Swift judges the print by rules of its own. The two systems differ in kind: TypeScript's types are structural and Swift's are nominal, TypeScript has union types and Swift has none, and Swift reads the literal `1` as an integer where TypeScript has only `number`. Source translated construct for construct is therefore source the second checker can refuse.

```ts
const a = 1;
const b = a + 2.5;
```

Printed as `let a = 1` and `let b = a + 2.5`, those two lines fail in Swift with "binary operator '+' cannot be applied to operands of type 'Int' and 'Double'". nativescript-compiler's own report shows the problem at scale. Of the 14,289 test262 tests it counts on Swift, 1,936 end as compile errors, a category in which its compiler accepted the test and `swiftc` then rejected the output or the translator threw.

That compiler prevents much of the category already. It spells the types of the declarations it emits, plans each conversion before printing it, and refuses an SDK call it cannot bind to a Swift member. What gets past is caught by its test suites, which compile every case with the host compiler, or by a product's build. On iOS the author then reads `xcodebuild`'s own output, and on Android the tooling rewrites Kotlin's errors to TypeScript files and lines. CoreScript makes a promise against the whole category:

> A program that CoreScript's check accepts produces host source that compiles. An error from a host compiler in generated code is a defect in CoreScript and never a diagnostic for the program's author.

The promise is kept by letting one checker decide. Between TypeScript and every host sits a lowered form: a small, explicitly typed language whose types are ones that Swift, Kotlin, and C# can all state, such as classes, enums with payloads, optionals, and function types. The front end lowers a program into that form using the types TypeScript's checker computed, and the lowered form has a checker of its own. This step is what makes the subset precise. The list of refused constructs describes the subset, and lowering decides it: a program is in the subset when it lowers, and one that does not is refused in TypeScript's terms, at the construct, with a rewrite. The check command and the compiler share that front end, so checking a project is compiling it as far as the lowered form, and the two cannot disagree. The check stops at that form and runs no host compiler, so it works wherever TypeScript is checked, with or without a native toolchain installed.

TypeScript's types decide what is legal, and the lowered form's types decide how a value is held. Most of what TypeScript knows never reaches a host. A union of string literals is held as a string, a conditional type is held as whatever it resolved to, and a type parameter that exists only for the checker is dropped. An Effect's failure and requirement types are dropped the same way, because they are unions that TypeScript has already checked, and its success type is kept. Where TypeScript relies on one type being assignable to another, the lowered form has an explicit conversion, chosen from a table by the two representations involved. Either the table has an entry or the program is refused, so the lowered form needs no subtyping rule that a host could read differently. nativescript-compiler plans its conversions the same way, and its architecture notes list a backend-neutral lowered representation that each backend only prints among the work it has left.

Generic code of our own does not reach a host as generic code, at least at first. A constraint on a type parameter is structural in TypeScript and has to be a named protocol in Swift, so a host's generics are where a second checker is most likely to disagree. Each use is specialized or erased to one representation before it is printed, and a host's generics are used only to call that host's APIs.

A printer then leaves its host nothing to decide. Every binding, parameter, closure, and generic argument is printed with its type. Every literal is spelled in its type. Generated names never overload one another, and no implicit conversion is relied on. From the lowered form, the two lines above print as:

```swift
let a: Double = 1.0
let b: Double = a + 2.5
```

A host has rules beyond its types, and they get the same treatment. Swift rejects a constructor that calls a method before every field is set, and it reports that in a pass that runs after type checking. Each such rule on each host, from initialization order to an API that is newer than the deployment target, is either made impossible to break by the way the printer writes code or enforced by the lowered form's checker. Generated code is compiled as a module of its own, with a pinned language mode and one isolation domain, so that a project's settings and a toolchain's new defaults cannot change what the host accepts.

A call into a platform API is the exception. Everywhere else the types are ours to choose, and at such a call the callee is written in the host's type system, whose rules only the host's checker fully knows. There the declaration generator carries the promise. Each TypeScript signature is bound to exactly one host declaration, a call is printed with every label and type needed to select it, and each declaration is compiled once against the SDK, as a call, when its package is built. A declaration that cannot be bound that precisely is left out until it can be. For an API made of classes, methods, and properties, which describes UIKit and AppKit, that is enough. For SwiftUI it is not, and [what a declaration cannot carry](#what-a-declaration-cannot-carry) takes up why and what follows from it.

Swift's rules have no formal specification to prove any of this against, so the promise is kept by construction where the printer's style allows and by test everywhere else. The host compiler is the oracle. Every test case is compiled by its host through the last mandatory diagnostic, and programs generated at random in the lowered form are printed and compiled by each host, so that a printer's mistake is found before a user finds it. A host error that does reach a user is reported as a CoreScript defect, with the TypeScript location that produced it.

## Platform APIs as they are

NativeScript exposes platform SDKs to TypeScript as generated declarations, and its [9.1 announcement](https://blog.nativescript.org/nativescript-9-1-announcement/) states the idea in two sentences: "NativeScript's model has never had a bridge to author. iOS and Android APIs are exposed to TypeScript directly, through declarations generated from the platform SDKs, and the runtime marshals the call." CoreScript keeps the declarations and removes the runtime. The compiler writes the call.

```ts
import { UIButton, UIControl } from "@corescript/sdk-ios/UIKit";

const button = new UIButton();
button.setTitle("Save", { for: UIControl.State.normal });
button.isEnabled = false;
```

```swift
let button = UIButton()
button.setTitle("Save", for: .normal)
button.isEnabled = false
```

The names are Swift's. A declaration is spelled as Swift spells it, an argument label is a key in an object literal that follows the unlabeled arguments, and each framework is a module imported by name. NativeScript's declarations are ambient and take their names from Objective-C selectors, as in `setTitleForState`. The generator has to read Swift's description of the SDK to reach SwiftUI at all, so Swift's names are the ones it has for every API. The requirement behind the spelling is fixed: each declaration corresponds to exactly one platform declaration, so a use in TypeScript becomes one expression in the host language, and nothing is wrapped, renamed by hand, or reduced to what several platforms share.

The module in that import holds UIKit's own declarations and nothing more. It sits one layer beneath CoreScript UI. `@corescript/ui-uikit`, the package a feature's view imports, is a library written against these declarations, as the Apple implementation of a service is.

Declarations come in one package for each platform's SDK, which is how Apple ships them: `@corescript/sdk-ios/UIKit`, `@corescript/sdk-tvos/UIKit`, `@corescript/sdk-macos/AppKit`. A framework with one name is not one API. UIKit has 11,895 public symbols in the iOS 27.2 SDK, and 3,594 of them, 30.2%, do not exist in the tvOS SDK. With a package per platform, an API that a platform lacks is absent from the types, and the stock type checker refuses the call. Code written for several Apple platforms imports a framework through a `package.json` condition and is checked once for each of them.

The declarations are generated from what each platform publishes about itself: Swift's symbol graphs and module interfaces together with Clang's reading of C and Objective-C headers on Apple platforms, class files and Kotlin metadata on Android, and Windows metadata files for WinRT. A Swift package or a Gradle dependency goes through the same generator, so a third-party SDK is used the same way as the platform's own.

NativeScript's own declarations cannot serve. Its generator reads the SDK as Objective-C, because its runtime calls through the Objective-C runtime, and an API that exists only in Swift never appears. None of the 197 framework files in `@nativescript/types-ios` describes SwiftUI, and NativeScript's [SwiftUI plugin](https://docs.nativescript.org/plugins/swift-ui) reaches a view through a provider written by hand in Swift, registered under a string, and fed an untyped dictionary. Emitting Swift removes the cause: any API that Swift code can call can be declared and compiled against.

Emitting Swift also checks the declarations. One that misstates a type or names a member that does not exist produces Swift that fails to compile against the real SDK. The generator runs that check itself, compiling a call to every declaration when a declaration package is built, so the error is found there and not in a product's build. What the host compiler cannot see, such as whether a type copies on assignment or which OS version introduced an API, is left to the generator's own tests.

A declaration file cannot say everything the compiler needs. Whether a type is a value or a reference, what a parameter's argument label is, whether a call throws or suspends, which actor it is isolated to, and which OS version introduced it are facts the generator writes beside the declarations, in a form the compiler reads. Apple's API notes are the precedent for keeping such facts in a sidecar.

A platform value type such as `CGRect` is declared read-only. Swift copies such a value on assignment where JavaScript would share it, and platform code has no JavaScript build to act as an oracle. With no way to change one in place, the difference cannot be observed.

The surface is large. NativeScript's UIKit declarations run to 44,940 lines, and its merged declarations for Android API levels 21 through 37 run to 211,161. Within a platform's package, declarations are therefore split by framework, each one a module of its own, so a project pays checking time only for the frameworks it imports. Each module also ships a stand-in for Node to load, so that a view can be tested there against a test host.

Only platform code imports them: a UIKit view, the adapter for a native control, the Apple implementation of a service. Shared code reaches the platform through services and through Node's modules, described in the next two sections. For an agent the arrangement is cheap to learn. The same NativeScript announcement reports a study by Agent Tokenomics in which an agent with typed access to platform APIs spent 52.8K output tokens on its first native feature and 15.4K on its second, because the pattern carried over.

### What a declaration cannot carry

A TypeScript declaration gives a platform API's names and the shapes of its values. It cannot give the rules by which the host checks a call, and how much that matters depends on how much of the host's type system an API uses. Counted over the public Swift symbols of the macOS 27.2 and iOS 27.2 SDKs, Apple's toolkits fall into two kinds:

| | UIKit | AppKit | SwiftUI |
| --- | --- | --- | --- |
| Functions, methods, initializers, subscripts, and operators | 4,456 | 5,359 | 3,624 |
| Share with generic parameters in scope | 4.9% | 1.8% | 46.5% |
| Share with an opaque `some` type in the signature | 0.4% | 0.2% | 16.9% |
| Share that take a closure | 4.4% | 2.3% | 24.0% |
| Protocols with associated types | 4 of 210 | 1 of 153 | 70 of 105 |
| Property wrappers | 2 | 3 | 22 |
| Result builders | 0 | 0 | 17 |

The SwiftUI column counts the `SwiftUI` and `SwiftUICore` modules together. A call into UIKit or AppKit names a class, a method, and its argument labels, and a declaration bound to one host declaration settles all three. A call into SwiftUI also asks Swift's checker for work that no TypeScript declaration describes, of three kinds.

- Conformance is declared by name. TypeScript accepts any object with an `id` field where `{ id: number }` is expected. Swift compiles `ForEach(items) { … }` only when the element type has been declared `Identifiable`, and otherwise reports "referencing initializer 'init(_:content:)' on 'ForEach' requires that 'Item' conform to 'Identifiable'".
- Overloads are chosen by distinctions TypeScript does not make. `Text("Cart")` with a literal selects the initializer that takes a localization key, and `Text(title)`, where `title` is a `String` holding the same characters, selects the one that shows them verbatim. In TypeScript both arguments are a `string`.
- Types are computed by the host. Swift gives a view four lines long the type `ModifiedContent<VStack<TupleContent<Pack{Text, _ConditionalContent<Text, Image>}>>, _PaddingLayout>`, which it infers through a result builder and which a view's `body` hides behind `some View`. A function that returns `Text` on one path and `Image` on another is rejected with "function declares an opaque return type 'some View', but the return statements in its body do not have matching underlying types".

Jetpack Compose has a rule of the same kind. The [reference for `@Composable`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable) says that the annotation "changes the type of that function or expression", and that such functions "can only ever be called from within another Composable function".

Each kind changes what the generator and the compiler have to do.

The sidecar holds rules as well as facts. For each generic parameter it records the protocols an argument must be declared to conform to, and for each TypeScript signature the one host overload it selects. The front end checks those conformances by name, and the compiler declares the ones that CoreScript's own types can honor, such as `Identifiable` for a record with an `id`.

A call that reads the same in both languages can select different declarations. `Text("Cart")` in TypeScript passes a `string`, and whether that means the localization key or the verbatim text is a choice the generator makes for every overload set of this kind. Where the choice would surprise someone who knows the platform, the two meanings take different parameter types, so that the call says which one it wants.

A type the host computes is never printed. Shared code keeps the rule that a printer leaves its host nothing to decide, and generated code does not build SwiftUI views at all. A [runtime written in Swift](#corescript-ui) builds them, in code where Swift infers their types and checks the result itself, and generated code reaches that runtime through declarations of the first kind. Where the runtime has to hold views of different types in one place, it erases them. Erasure works today: both rejected functions above compile under Swift 6, with warnings as errors, once every node is wrapped in `AnyView` and every generic argument and key path is written out. Apple's [documentation](https://developer.apple.com/documentation/swiftui/anyview) gives the price: "Whenever the type of view used with an `AnyView` changes, the old hierarchy is destroyed and a new hierarchy is created for the new type."

Each Swift feature with no TypeScript counterpart gets one mapping, fixed in the generator and proven by compiling every declaration it produces: protocols with associated types, opaque types, result builders, property wrappers, key paths, macros, and actors. SwiftUI uses every one of them. Where a mapping would need a type the host computes, the declaration erases it. The mappings themselves are still to be designed, one proposal at a time.

Swift written by hand covers whatever is left, and here it is cheap. A view that no declaration can express is written in Swift, in the app or in a package, and the declaration generator reads that module like any other, so the boundary is typed.

The promise of [one checker](#one-checker-decides) therefore reaches platform code in two steps. For the first kind of API, binding each declaration and compiling it once against the SDK is enough. For the second, the promise covers what the generator has bound and the front end can check, and SwiftUI itself stays behind Swift written by hand. A rule that nothing catches is found when the native build compiles the module, reported at the TypeScript line, and counted as a gap in the declarations.

## Node's APIs on native platforms

A module that imports `node:fs`, `node:path`, or `node:crypto` compiles for a native target like any other. CoreScript provides Node's built-in modules there, as many of them as each platform allows, and it implements each one over the platform's own APIs, as principle 6 asks: files over Foundation's `FileManager`, hashes and ciphers over CryptoKit, sockets over the Network framework, compression over the Compression framework, and `node:sqlite` over the SQLite library that Apple ships. The globals Node defines belong to the same effort, from `Buffer` and `process` to the ones it shares with browsers, such as `fetch`, `URL`, and the timers.

They are there for dependencies. A package that parses, formats, or speaks a protocol usually imports a few of these modules, and without them each such package has to be ported. With them, a package that otherwise stays inside the subset compiles as it is. Which modules come first follows from that purpose: a survey of the packages a CoreScript product is most likely to depend on, and of the Node modules each of them imports, sets the order.

Node 26 has 46 built-in modules. Some are self-contained, such as `node:path`, `node:url`, `node:events`, and `node:util`. Those are written in TypeScript, or taken from an existing TypeScript implementation, and compiled for every host like any other shared code. Most reach the operating system, and each of those is written by hand in the host language, as part of that host's runtime library, directly over the platform's APIs. A few cannot exist in a compiled app. `node:vm` and `node:repl` evaluate source text and are refused as limits, and `node:child_process` has nothing beneath it on iOS, where an app cannot start a process. Browsers provide none of them, so shared code that imports one runs on servers and in native apps and stays out of the web build unless a bundler supplies a substitute. Availability differs from target to target, and meaning does not.

Node's documented behavior is the specification, and Node's own test suite is the oracle, as it is for [Bun](https://bun.com/docs/runtime/nodejs-compat) and [Deno](https://docs.deno.com/runtime/fundamentals/node/), which each publish how much of that suite they pass. Types come from `@types/node`, as in any Node project, and the compiler knows which members each target implements. A member that a target lacks is refused at build time, with the module and the member named. It is never a function that exists and throws when called, which is also the rule NativeScript's runtime follows for its own built-in modules.

These modules are for compatibility. A product's own shared code uses the services of the next section, which state what they need in a type and can be replaced in a test. A platform package implements each service directly over the platform's own frameworks, Foundation among them, with no Node module in between.

## The Effect programming model

Shared code in CoreScript is written in the style of [Effect](https://github.com/Effect-TS/effect). A function that does work returns a description of that work, typed `Effect<Success, Failure, Requirements>`: what it produces, how it can fail, and which services it needs. Nothing runs until a runtime is asked to run the description.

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

TypeScript infers that `loadCart` returns `Effect<Cart, CartNotFound | StoreError, CartStore>`. A dialect would need a `throws` clause, a `uses` clause, and a checker of its own to say and enforce that. Here the stock checker does both. The two failures appear in the type of everything that calls `loadCart` until something handles them, and a program that runs it without providing a `CartStore` does not compile. Every declaration in the sample is one that Effect 4 documents, with the import path changed. The service is written in the function style, which Effect offers beside a class to extend.

Beyond the type, the model supplies what a shared application needs and TypeScript alone leaves to convention:

- Failure is classified. An expected failure, a defect, and an interruption are different outcomes, and a handler for the first cannot swallow the other two.
- Concurrency is structured. Work runs in fibers that belong to a parent, interruption waits for cleanup to finish, and a scope releases what it acquired in reverse order.
- Dependencies are values. A service is a typed key, a layer builds its implementation, and a test or a platform swaps the layer without touching the code that uses the service.
- Data is described once. A schema is a type, a validator, and a codec, so one definition of a model serves a server, a browser, and a phone.

Effect is the style CoreScript's own libraries are written in, and nothing requires it of a product. Plain TypeScript compiles as well: classes, `async` functions and promises, and ECMAScript's built-in library. Dependencies are written that way, and a team may not want Effect for everything. The subset admits promises on those grounds, and every runtime library reproduces the order of promise jobs, as nativescript-compiler's does. A promise starts when it is created and cannot be interrupted, which is what an Effect is for, so a product's own shared code is better written as Effects.

The model has one gap. `Requirements` lists the services a function asks for, and nothing stops the same function from calling `fetch`, reading `Date.now()`, or opening a file through `node:fs`. Those calls are allowed everywhere, on the same grounds: they exist on native targets as they do on a server, and code written without Effect depends on them. In a product's own shared code the services are the idiom. They appear in the type, a test swaps them, and each platform package implements them natively, with an HTTP client over `URLSession` on Apple platforms and over `fetch` in a browser. For a codebase written with Effect throughout, a lint rule reports direct input and output. CoreScript's lint rules are [Oxlint](https://oxc.rs/docs/guide/usage/linter) rules, switched on and off like any of its others, and the ones that need types run in its type-aware linter on tsrs.

Agents arrive knowing most of this. Effect publishes a guide written for them, generated from type-checked examples, and it prescribes one way to write a function, an error, and a service. CoreScript's packages ship the same kind of guide for the exact version installed. It differs from upstream's in one habit. Effect documents two spellings for a service, a key made by calling `Context.Service` with a name and a class that extends the result of such a call, and its guide calls the class "the default way". CoreScript's packages and guide use the function spelling wherever Effect documents one, as it also does for a schema. A tagged error has only the class. The compiler recognizes every form Effect documents, because code written against upstream uses them all, and it refuses a class whose base is any other computed expression.

### A projection of Effect

CoreScript does not depend on the `effect` package. It provides Effect's API from an implementation of its own, published under `@corescript/*`. Tanner Linsley's [Projecting React](https://tannerlinsley.com/posts/projecting-react) gives the practice its name: a public API and the tests behind it are the thing of record, and an implementation is one projection of them, cut to what its consumer needs. His projection of React took a day of directing an agent and came to 9.4 kB gzipped against 60.3 kB for React's client runtime. Effect's API is as well specified. Its core package has 436 runtime test files, 143 files of type-level tests, and runnable examples in the documentation of 242 source files. What justifies a projection is what upstream's implementation cannot give us.

It has to compile to Swift. Effect's implementation uses JavaScript in ways a static compiler cannot follow. A helper named `dual`, used in 125 of its source files, gives a function two calling conventions by inspecting `arguments` at run time. Values are assembled by assigning prototypes, classes are returned from factory functions, and `Proxy` appears at five sites. nativescript-compiler's adapter for Effect UI shows what compiling that code anyway takes: a 769-line transform that rewrites the text of ten Effect modules and eight Effect UI modules with regular expressions as they are read, and nothing in it reports a pattern that has stopped matching. A projection written in the subset needs no patches and stays compilable by construction, because the subset's own checker runs on it. One of those techniques is also the public idiom, since a service or a tagged error is declared as a class that extends the result of a call. The projection keeps the idiom and defines it so that the compiler can read each such class statically, as the declaration of a nominal type.

It has to be small on the web, where principle 6 counts download size as part of being native. We measured Effect 4.1.7 on a set of small consumers, each bundled, minified, and run. A program that maps a generator and runs it synchronously came to 8.3 kB gzipped, near the 7.1 kB that upstream reports for a minimal program. Decoding one value with a schema came to 21.7 kB, and that bundle still held 19.5 kB of minified fiber runtime it never started. A typed client for one HTTP endpoint came to 59.1 kB, and a counter built with Effect UI to 60.1 kB. The cost is in what each module drags in, and a projection can draw its dependency boundaries where its consumers need them.

It should be faster wherever the cost is implementation and the contract allows a cheaper one. In the same study, collapsing 32 generator steps of pure work into one step ran 9.1 times faster on Node, and decoding with a schema compiled ahead of time ran 11.5 times faster on valid input than interpreting the schema. These are operation-level measurements on one machine, taken by rewriting each benchmark by hand. They show where the cost is, and no application speedup has been measured.

Compatibility is the default, and deviation is recorded. For every module the projection covers, names, signatures, and observable behavior match upstream at a pinned version, and upstream's own tests, run against the projection, are the judge. A place where the projection differs on purpose is an entry in a published list, with its reason. We expect the list to be short and of three kinds: an API that exists only to serve a dynamic pattern the subset refuses, a type the host languages cannot express, and a capability that one application's build leaves out to save size, such as tracing in a production web bundle. The third kind never shrinks the libraries, which remain the whole first-party surface, and it has a hard rule. A capability that a build omits is absent from its types or refused at build time. Cancellation, a finalizer, or a validation never becomes a call that silently does nothing.

Each release of the projection pins one version of Effect 4, and continuous integration compares the two APIs. Effect UI is younger. Its repository dates from November 2026, its packages are not yet on npm, and every declaration in it is marked experimental, so its projection follows a moving target for now. Code written against upstream `effect` should run on the projection as well. A bundler alias from each upstream package to its projection does that for every module the projection covers, upstream's tests are the proof, and two Effect runtimes never run in one program.

Compatibility with the host languages shapes the implementation and leaves the API alone. Where `dual` inspects `arguments`, the projection declares the same two signatures, and the compiler picks one of two functions at each direct call. A `dual` function passed as a value is the harder case. The compiler resolves every use it can see and refuses the rest, and upstream's tests will show how often the rest occurs. A struct declared with a schema has known fields, so it can compile to a Swift type with stored properties.

### The libraries

The projection covers Effect's packages and goes past them. Package boundaries follow Effect's own, so that an alias from an upstream package to its projection is one line. `@corescript/std` mirrors `effect`, with the module families that ship inside it at the same subpaths, and each `@effect/*` package has a `@corescript/*` package of the same name.

| Family | Examples | Relation to Effect |
| --- | --- | --- |
| Standard library | `@corescript/std`: `Effect`, `Context`, `Layer`, `Scope`, `Stream`, `Schedule`, `Schema`, `Option`, `Result`, `Data`, `Match`, `DateTime`, `Config`, `Logger` | Projects the root of the `effect` package |
| Application infrastructure | `@corescript/std/http`, and likewise `http-api`, `rpc`, `sql`, `cluster`, `workflow`, `workers`, `ai`, `cli` | Projects the module families that ship inside `effect`, at the same subpaths |
| Platform services | `platform-browser`, `platform-node`, `platform-bun`, `platform-cloudflare`, `platform-apple`, `platform-android`, `platform-windows` | Projects four of Effect's platform packages and adds the native ones |
| Drivers and providers | `sql-pg`, `sql-d1`, `sql-sqlite-apple`, `ai-anthropic`, `ai-openai`, `chat-slack` | Projects Effect's and adds SQLite drivers for native platforms |
| User interfaces | `ui`, `ui-kit`, `ui-devtools`, and one host per toolkit | Projects Effect UI, with native hosts that are new |
| Beyond Effect | Data and sync (`orm`, `sync`, `crdt`), identity (`auth`, `authz`, `session`), application services (`email`, `payment`, `i18n`), device capabilities (`camera`, `location`, `keychain`, `haptics`), domain modeling (`machine`, `money`, `units`), and agents (`agent`, `retrieval`, `eval`) | New |

The map is a destination. The first release needs the core of the standard library, schemas, an HTTP client, SQLite, the platform services for browsers, Node, and Apple platforms, and CoreScript UI with its first hosts. Beyond that, a package is built when a product being built with CoreScript first needs it.

## CoreScript UI

The README of [Effect UI](https://github.com/Effect-TS/ui) states its premise in a sentence: "Each component is an Elm Architecture program of its own, and you build an app by composing components." A component owns a model declared with a schema, handles messages with a pure `update`, and renders the model with a `view`. Side effects are commands and subscriptions that the runtime runs and turns back into messages, and services arrive through layers. Its core knows nothing about the DOM, and hosts exist for browsers, for server rendering, for terminals, and for React Native.

CoreScript UI is a projection of Effect UI with one structural change. Effect UI's component joins behavior to a view, and CoreScript separates them:

```text
Program     = Definition + Behavior
Component   = Program + Presentation
Application = Components + Host + Layers
```

A Program holds the model, the messages, the state transitions, the commands, queries, and subscriptions, and the services they need. It has no view, and it does not know which platforms will present it.

```ts
import { Program } from "@corescript/machine";
import { Schema } from "@corescript/std";
import { UiSchema } from "@corescript/ui";

export const Model = Schema.Struct({
  count: Schema.Number,
});

export const Message = UiSchema.TaggedEnum({
  RequestedIncrement: {},
  RequestedReset: {},
});

export const Counter = Program.define({
  name: "Counter",
  model: Model,
  message: Message,
}).make({
  init: () => ({ count: 0 }),
  update: ($, message) =>
    Message.match(message, {
      RequestedIncrement: () => $.set({ count: $.model.count + 1 }),
      RequestedReset: () => $.set({ count: 0 }),
    }),
});
```

A presentation binds a Program to one toolkit. This one is for UIKit:

```ts
import * as UI from "@corescript/ui-uikit";
import { Counter, Message } from "../shared/Counter";

export const CounterView = UI.createView(Counter, (model) =>
  UI.StackView()
    .axis("vertical")
    .spacing(24)
    .children(
      UI.Label().text(String(model.count)).font(UI.Font.system(48, "light")),
      UI.Button().title("+").on("primaryAction", Message.RequestedIncrement()),
      UI.Button().title("Reset").on("primaryAction", Message.RequestedReset()),
    ),
);
```

And this one is for the web:

```ts
import { button, createView, h1, section } from "@corescript/ui-dom";
import { Counter, Message } from "../shared/Counter";

export const CounterView = createView(Counter, (model) =>
  section().children(
    h1().children(String(model.count)),
    button().on("click", Message.RequestedIncrement()).children("+"),
    button().on("click", Message.RequestedReset()).children("Reset"),
  ),
);
```

The two views share the Program and nothing else. They use different controls and different events, and no rule says a UIKit screen and a web page must have the same structure. A message is named for what the user asked for, as in `RequestedIncrement`, and never for the gesture that asked, because a click on the web is a primary action in UIKit and a stepper in AppKit.

A build picks the view for its target through the conditions that `package.json` imports and exports already support, which the type checker and every bundler resolve today. File suffixes such as `.ios.ts`, `.android.ts`, and `.web.ts` are a convenience on top of that mechanism. TypeScript resolves them through its `moduleSuffixes` option, and each bundler needs a matching setting.

These design choices make per-toolkit views workable at the scale of an SDK:

- An element is a value. Building one creates no native object and needs no mounted component, so an ordinary function can return a reusable piece of interface. We expect a UIKit view to be checkable against a test host under Node, with no simulator.
- The set of elements is open. Each control is imported from the package that wraps it, whether that is UIKit, MapKit, or a third-party SDK, and no central list of tags has to grow.
- Message types accumulate upward. A button with a handler has the type of the message it sends, a container has the union of its children's, and `createView` checks that union against the Program's messages. A view cannot emit a message its Program does not handle.
- Native controls enter through one adapter protocol. An element definition names the native object to create, how each property is applied and reset, how each event is observed and released, how children attach, and what is cleaned up when the element goes away. It is where platform declarations enter a view layer. The example below is the kind of code that `@corescript/ui-uikit` is made of, and it shows creation, two properties, and one event. A feature's view imports the element and reaches UIKit's declarations only to define an element of its own.

```ts
import { UIButton, UIControl } from "@corescript/sdk-ios/UIKit";
import { Element } from "@corescript/ui";
import { Control } from "@corescript/ui-uikit";

export const Button = Element.define({
  name: "UIKit.UIButton",
  create: () => new UIButton(),
  properties: {
    title: (button, value: string | undefined) => {
      button.setTitle(value, { for: UIControl.State.normal });
    },
    enabled: (button, value: boolean | undefined) => {
      button.isEnabled = value ?? true;
    },
  },
  events: {
    primaryAction: (button, emit) =>
      Control.observe(button, UIControl.Event.primaryActionTriggered, () => emit(undefined)),
  },
});
```

Adapters reach a host through layers, so an application composes the controls it uses and a test replaces them. Each toolkit gets a host package.

| Host | Toolkit | Priority |
| --- | --- | --- |
| `ui-dom`, `ui-ssr` | The DOM, and HTML rendered on a server | First-class |
| `ui-uikit` | UIKit on iOS, iPadOS, tvOS, and visionOS | First-class |
| `ui-appkit` | AppKit on macOS | First-class |
| `ui-swiftui` | SwiftUI on every Apple platform | First-class |
| `ui-android`, `ui-compose` | Android views and Jetpack Compose | Future direction |
| `ui-winui` | WinUI 3 on Windows | Future direction |
| `ui-tty` | Terminals | Future direction |

UIKit, AppKit, and the DOM are trees of objects that a program creates and then mutates, and a host's adapters do exactly that. SwiftUI and Compose are declarative already, each with its own state, identity, and diffing, and neither has an object to create and mutate. Their APIs are also the kind [a declaration describes least well](#what-a-declaration-cannot-carry). So the host for each is a compatibility runtime written by hand in the host language, Swift for SwiftUI and Kotlin for Compose, and compiled code calls into it. A view function produces the same element values it produces for every other host and hands them to that runtime, which owns the SwiftUI views, maps each element to one of them, and keeps their identity and state. No view function is translated into SwiftUI source. What the runtime costs against SwiftUI written by hand, on a long list above all, has not been measured.

Routing follows the same split between what is shared and what a platform owns. Routes are defined once and typed, as [TanStack Router](https://tanstack.com/router)'s are, and each platform has a router of its own, because a browser's history, a `UINavigationController`, and a `NavigationStack` do not behave alike. Remix's [route-pattern](https://github.com/remix-run/remix/tree/main/packages/route-pattern) separates the two in the same way, with patterns that match and print URLs and no router attached. Effect UI already has this shape: a route union declared once with typed parameters, the current route held in the root model, and a `Router` service that one layer provides over `window.history` and another over a history in memory, with Android's Back button and deep links. CoreScript UI keeps that shape and adds a router layer for each native toolkit. When the platform performs a navigation first, as it does on a back swipe, the native router reports the change to the Program as a message, so the route in the model stays true.

A Program is also what an agent can verify without a screen. Its `update` is a pure function that a test calls directly, and a running app's messages and model can be read and driven from outside. Effect UI's developer tools already expose that over MCP, with tools that list instances, read and diff state, and, when enabled, dispatch messages. CoreScript UI keeps them.

## Building it

### What we build

- The subset's definition and its diagnostics, delivered by a build of the tsrs checker and language server with our rules compiled in.
- The compiler, written in Rust, which lowers TypeScript to a checked intermediate form that back ends plug into. The first back end prints Swift source, and printers for Kotlin and C# follow.
- A runtime library per host language, written by hand in that language.
- A declaration generator per platform SDK.
- Node's built-in modules for each native host, with the ones that reach the operating system written in the host language over the platform's APIs.
- The `@corescript/*` libraries, CoreScript UI among them.

We write no parser, type checker, or language server of our own, because the ones we ship are tsrs's with our rules added. We build no formatter, bundler, test runner, or source control. A language of our own would need most of them.

### The first proof

Before any of this is built broadly, one slice goes end to end as a prototype. A feature is written once as a Program with a service behind it. It runs and is tested under Node and in a browser with stock tools. Then it is compiled to Swift and presented by a native screen on an iPhone, through a view that calls at least one platform API by way of a generated declaration. Swapping the service, cancelling work in flight, and releasing a resource have to behave identically on both sides, judged by the same test. A feature that loads a list, fails, retries, and cancels is large enough. The prototype builds only as much compiler, runtime library, and standard library as that feature needs, and all of it may be thrown away. Its job is to test this vision's central claim before the rest is built.

## Verification

### Oracles

Every claim of correctness needs something outside the implementation to compare against. Each part of CoreScript has one.

| Claim | Oracle |
| --- | --- |
| Compiled Swift behaves as the JavaScript build does | The same program under Node, in differential cases, with every refusal declared |
| Generated source compiles | The host compiler, through its last mandatory diagnostic, on every test case and on random programs in the lowered form |
| The runtime library's built-ins match ECMAScript | test262, for exactly what the subset admits |
| The standard library behaves as Effect does | Upstream's runtime tests, type tests, and documentation examples, run against the projection |
| CoreScript UI behaves as Effect UI does where it claims to | Upstream's suites for `update`, views, and whole components |
| A generated declaration matches the SDK | The host compiler for names and types, and the generator's own tests for what a compiler cannot see |
| A Node module behaves as it does on Node | Node's own test suite, run against the module on each host |
| The projection is smaller and faster | Fixed consumers measured against upstream at a pinned version |

nativescript-compiler shows why the oracle has to be broad. On its own 993 differential cases, written as typed TypeScript, 935 of the 939 Swift runs that are not declared refusals match Node. On test262, adapted mechanically, 58.2% of the tests its compiler accepts behave on Swift as JavaScript does, and 1,114 produce wrong output. Both numbers are honest and they measure different things. CoreScript reports both kinds for every component: how much of the surface exists, and how much of real use behaves correctly.

An oracle is only useful while nobody quietly redefines it. Tests are never weakened and baselines never raised to make a change pass, and a known failure is a named entry with an owner and a cause, as it is in that compiler's suite.

### Size and speed

Smaller and faster are claims with a test. Each release of the projection is measured against upstream on fixed consumers: bytes under gzip and Brotli on the web, binary size and launch time on a phone, and time per operation on both. A projection that is neither smaller nor faster than upstream on those consumers has only compilability to show for its cost, and we would rather learn that early.

### Agents

A new language would have to show that agents can write it with no training corpus behind it. We expect CoreScript to avoid most of that risk, because agents have been trained on TypeScript and Effect, and the expectation is cheap to test. Two more claims need measuring with agents: that a refusal is cheap to recover from, counted in turns from the refusal to a passing build, and that a feature's second view on a second toolkit costs less than its first.

One baseline needs no CoreScript at all: a precise specification plus an oracle, with agents regenerating native code for each platform. If that turns out to be as reliable as one shared implementation, CoreScript is solving a problem that has gone away.

## Non-goals

- CoreScript adds no syntax and changes no semantics. Its build of the checker adds diagnostics and changes nothing the checker decides.
- It does not compile arbitrary TypeScript. An application or a package compiles for a native target only if it stays inside the subset, whichever APIs it calls.
- There is no shared view layer and no universal set of components.
- A native app built with it contains no JavaScript engine.
- NativeScript's runtime, its `@nativescript/core` view layer, and its declarations are not dependencies.
- Neither is the `effect` package at run time.
- Code stays in files under Git. We build no code store and no source control system.

## Future directions

Neither of these is part of the first release. The compiler's design leaves room for both.

### Back ends below source

Printers come first because they are the easiest back ends to build and the best ones if they can be made to work. If printing source proves too hard for a host, because some corner of its checker cannot be satisfied or because a construct has no spelling in its language, a back end can produce something lower in its place: native code through LLVM that follows Swift's ABI, or class files with Kotlin's metadata. That removes the host compiler from the build, and the second type checker with it. It also means reimplementing whatever the host compiler does for its frameworks, including the bodies SwiftUI leaves for clients to compile and the rewrite Compose's plugin performs, and tracking each as its owner changes it. The lowered form is the same for either kind of back end, so the choice can be made per host and changed later.

### A JavaScript back end

A back end that prints JavaScript, built on [Oxc](https://oxc.rs), would let the compiler optimize the web and server builds as well, by compiling schemas to codecs, fusing pure steps, and compiling views ahead of time. Our measurements of Effect say the headroom is there. The stock toolchain's output stays the reference, and no program needs the back end to be correct.

## Open questions

Each question ends with the answer we currently lean toward, where we have one.

The compiler:

- How far does CoreScript's build of the checker depart from tsrs? tsrs publishes its crates as prereleases with no stated promise of stability, and much of what a deep integration needs is private in them. Effect's build shows the size of the job: 33 patches against one pinned commit of tsrs, which open private methods and add hooks to the checker and the language service, beneath 39 crates of Effect's own. tsrs takes no pull requests, so a patch is carried for as long as it is needed, and tsrs has published a new beta every few days. The candidates are the published crates unpatched, a patch set that starts from Effect's, and a fork. We lean toward the smallest patch set that serves the compiler and the diagnostics, and toward adapting Effect's crates, which look for the `effect` package by name, to the projection. A spike measures reading types in process against TypeScript 7.1's API before the compiler commits to either.

Tooling:

- Where do lint rules that need types run? In our build of tsrs, standing in as Oxlint's type-aware backend, they run in the process that already checked the program. Oxlint then has to be told the rules exist, which Effect does by patching Oxlint's binding. In a plugin for stock Oxlint that asks TypeScript 7.1's API for types, they run today with nothing patched, at the price of a second check and a request for each question: in our measurement 40,000 requests added about 0.6 seconds to a lint run. Contributing them upstream is closed for now, since tsgolint accepts no rules beyond those of typescript-eslint and tsrs accepts no pull requests. A rule that needs only syntax needs none of this, and can ship as a plugin or as a preset over rules Oxlint already has. We lean toward our build for a project that adopts CoreScript's tools, and toward the plugin for one that keeps stock tools.

Packaging:

- Can npm carry everything a CoreScript package needs? A package on npm that stays inside the subset has to work as it is, and that much is fixed. A CoreScript package can also have parts that `package.json` has no field for: a dependency that comes from Swift Package Manager or Maven, generated declarations tied to one SDK version with the sidecar beside them, hand-written Swift or Kotlin that the app has to compile, and a capability or privacy declaration that the app has to carry. There are three candidates: npm with a manifest of our own inside each package; a registry of our own that speaks npm's protocol and adds what CoreScript needs; and a registry on the [AT Protocol](https://atproto.com), where a package would be a record in its publisher's own signed repository and a publisher would be named by a domain they control. We have no leaning yet.

## Alternatives considered

### A dialect of TypeScript

CoreScript could be a dialect: TypeScript's syntax with clauses for failure and capabilities, value types, enums with payloads, nominal protocols, checked casts, and actors. The case for one is that a strict subset has no way to state failure or capabilities except by convention. Effect is that convention with a type checker behind it, and most of what a dialect would add has a library counterpart.

| A dialect would add | CoreScript uses |
| --- | --- |
| `throws` and `uses` clauses | The type parameters of an Effect |
| Records, structs, and enums with payloads | Schemas and tagged unions |
| An exhaustive `match` expression | `Match`, with exhaustiveness checked by the type system |
| Actors and isolation clauses | Fibers on one thread, and workers |
| Markup syntax for views | Element builders in plain TypeScript |

A dialect's costs have nothing to offset them: a checker with typing rules of its own to keep current with npm's typings, a parser and a printer for each addition, no training corpus, and TypeScript's compiler, language server, and editor support replaced by our own.

### A codebase and tools of our own

Code could be stored as content-addressed definitions in place of files, with source control built for many agents working at once, as [Unison](https://www.unison-lang.org/) stores its own language. The benefits are real: a rename edits no code, a change knows exactly what it reaches, and formatting cannot conflict. Each of them requires leaving files and Git, which are what every existing TypeScript tool reads, and staying with those tools is the point of principle 2. These ideas do not depend on a language, so setting them aside costs CoreScript nothing it needs.

### NativeScript and its compiler as they are

nativescript-compiler ships today, in alpha, with two apps in the App Store and on Google Play. We take its architecture as the reference: one shared semantic front, a back end per host language, refusals in a catalog, platform differences in a ledger, and Node as the oracle. We do not adopt it, because its goals differ from ours in ways its design follows from. It compiles NativeScript's own view layer, one set of components drawn with native controls, and we want each platform's views written against that platform's toolkit, SwiftUI and Compose included. It accepts existing applications, so its runtime library and its dynamic path carry the dynamic half of JavaScript, which a subset written for the purpose leaves out. And it reaches Effect by patching Effect's source text.

### Depending on Effect itself

Using the `effect` package directly would give compatibility for free and keep CoreScript inside Effect's community. It leaves the three needs behind the projection unmet. The implementation would have to be patched at every release to compile, its size on the web would be whatever upstream ships, and its types would stay shaped for JavaScript alone. We keep the API, the tests, and the idioms, and write the implementation.

### An embedded JavaScript engine

Running shared code in JavaScriptCore, Hermes, or QuickJS works on the first day and makes every npm package available. It ships a second runtime and a second heap in every app. By nativescript-compiler's own measurements, dropping the engine took its benchmark app from 94.5 MB to 2.5 MB on Android and from 55.9 MB to 29.9 MB on iOS. Node's modules on native platforms recover part of the engine's reach, for every package that stays inside the subset.

### Kotlin Multiplatform

Kotlin Multiplatform shares code across the platforms we care about and has years of production use. The code it generates for JavaScript and Wasm is less than optimal, and in our judgment Kotlin's defaults hide meaning that an agent has to carry in its head and a reviewer cannot see. Its views are either one Compose interface drawn the same way everywhere or a second language per platform.

### One interface that runs everywhere

Flutter and Compose Multiplatform draw one interface on every platform, and React Native maps one set of components onto native views. Effect UI's own native package takes the second route, with four elements over React Native's renderer. A single interface is the cheapest thing to build. It gives up each platform's conventions and capabilities, which principle 6 exists to keep.

### Views written in Swift and Kotlin

Shared code could end at an exported API, with each platform's views written by hand in its own language. That keeps three languages and three sets of idioms in every product, and an agent building one feature changes context once per platform. Emitting source keeps the option open for a single screen that needs it, because compiled CoreScript is an ordinary Swift module.

### Regenerating each platform from a specification

With agents, a precise specification and an oracle might be enough: regenerate the native code for each platform whenever the specification changes, and share nothing. This needs no language, subset, or compiler. It leaves the agreement between implementations to tests, which is the question a shared implementation answers by construction. CoreScript has to beat it, and [Verification](#agents) keeps it as the baseline.

## Prior art

CoreScript borrows more than it invents.

- [nativescript-compiler](https://github.com/nstudio/nativescript-compiler) for compiling typed TypeScript to Swift and Kotlin source, the hand-written runtime library, the refusal catalog, the ledger of platform differences, and differential testing against Node.
- [NativeScript](https://github.com/NativeScript/NativeScript) for platform SDKs exposed to TypeScript as generated declarations.
- [Node.js](https://nodejs.org/api/) for the built-in modules that existing code is written against, and its test suite for what they mean.
- [Bun](https://bun.com/docs/runtime/nodejs-compat) and [Deno](https://docs.deno.com/runtime/fundamentals/node/) for Node's modules reimplemented on another runtime and measured against Node's own tests.
- [Effect](https://github.com/Effect-TS/effect) for the programming model, the API, the tests that specify it, and the practice of shipping a guide for agents with each package.
- [`@effect/tsgo`](https://github.com/Effect-TS/tsgo) for a build of tsrs with a project's own diagnostics compiled in, and for the Rust crates that carry Effect's.
- [Effect UI](https://github.com/Effect-TS/ui) for components as Elm Architecture programs, the host contract, its test harnesses, and developer tools an agent can drive.
- [The Elm Architecture](https://guide.elm-lang.org/architecture/) for the shape of an application.
- [TanStack Router](https://tanstack.com/router) and Remix's [route-pattern](https://github.com/remix-run/remix/tree/main/packages/route-pattern) for typed routes defined apart from the router that runs them.
- Tanner Linsley's [Projecting React](https://tannerlinsley.com/posts/projecting-react) and Cloudflare's [vinext](https://blog.cloudflare.com/vinext/) for projection as a practice: a public API and its tests as the specification, and an implementation cut to its consumer.
- [Static Hermes](https://github.com/facebook/hermes), [scriptc](https://github.com/vercel-labs/scriptc), and [Porffor](https://porffor.dev/) for compiling JavaScript and TypeScript ahead of time, and for testing each program against an engine.
- Swift for symbol graphs and module interfaces that describe an SDK to tools, and Apple's API notes for facts about an API kept beside its declaration.
- GHC's Core and its [lint pass](https://downloads.haskell.org/ghc/latest/docs/users_guide/debugging.html) for a typed intermediate language with a checker of its own that runs between compiler passes.
- [ivi](https://github.com/localvoid/ivi) for compiling static view structure ahead of time, which a later optimizer for the web can borrow.
- [Oxc](https://oxc.rs) for a JavaScript toolchain written in Rust, whose linter runs our lint rules and whose code generator a JavaScript back end could print through.
- React Native and SwiftUI for the promise that one way of building interfaces can be learned once and applied to each platform natively.
