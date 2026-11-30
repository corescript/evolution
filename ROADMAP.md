# Roadmap

This is the order in which we propose to build what [VISION.md](VISION.md) describes. Nothing here has started, and the order will change as proposals are reviewed and as the spikes report.

## Order of work

1. The first proof that the vision describes, as a prototype that may be thrown away.
2. The subset's rules and diagnostics, and the differential harness against Node that every later step is measured with.
3. The lowered form and its checker, the Swift printer, and the Swift runtime library, grown in the order the standard library needs them.
4. The core of the standard library, held to upstream's tests on JavaScript and on Swift.
5. The Apple declaration generator, the Apple platform services, and the first of Node's modules.
6. CoreScript UI: Programs, the DOM and server hosts, then UIKit and AppKit, then SwiftUI.
7. The wider library map, Kotlin with Android, and C# with Windows.

## Spikes

These run beside the early steps, because they carry the most risk.

- Generators: the runtime library's protocols and the compiler's state machines, tested against Node on `throw`, `return`, `finally`, and delegation through `yield*`.
- The cycle collector on Swift, on the two assumptions the vision states: reference counts from `swift_retainCount` and `CFGetRetainCount`, and closures printed as objects with their captures as fields.
- The runtime that hosts SwiftUI, measured against SwiftUI written by hand on a long list.
- CoreScript's build of tsrs: the smallest patch set that serves the compiler and the diagnostics, starting from Effect's, with reading types in process measured against TypeScript 7.1's API on a real project.

## Surveys

- The packages a CoreScript product is most likely to depend on, and the Node modules each of them imports. The result sets the order of Node's modules.
- How many widely used packages the subset's rules for dependencies keep out.
