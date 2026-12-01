# Workbench Preview Policy: Runnable Example Programs

Every implementation in the CoreScript Workbench project ends with a **runnable example program written using the newly implemented public API** as its Workbench preview.

## Rationale

Unit tests, macro snapshots, and conformance suites verify behavioral correctness, but they are a poor substitute for reading and running real consumer code. When building libraries and frameworks, an example program written against the newly implemented API is the best way to evaluate ergonomics, type inference, readability, composition, and runtime behavior.

## Requirements

An end-of-implementation preview program must satisfy all of the following:

1. **Public API only.** Import and use the library or framework strictly through its public surface—no internal visibility escapes, test-only backdoors, or `@testable` imports.
2. **Exercises the newly implemented surface.** Demonstrate the core capabilities introduced or changed by the implementation: realistic happy paths, typed failure and recovery paths, resource acquisition and cleanup, and concurrency or cancellation behavior where applicable.
3. **Runnable with a single standard command.** Build and run cleanly using the target ecosystem's native tooling (for example, `swift run <Example>`, `cargo run --example <name>`, or `pnpm exec tsx <example>`), producing clear, human-readable output that shows what happened at runtime.
4. **Checked into the repository.** Place the example in the repository's examples directory (such as `Examples/` or `examples/`) so it continues to compile and stay current as the API evolves.
5. **Honest consumer ergonomics.** Write the example the way an application developer would write it. Do not obscure awkward APIs behind throwaway wrappers whose only purpose is to hide call-site friction.

## How This Policy Applies

- **Evolution proposals:** Every proposal for a library, runtime, or framework must include an acceptance criterion specifying the preview example program (its location, run command, and the scenarios it exercises).
- **Implementation repositories:** Each repository's `AGENTS.md` (and Workbench preview configuration) should state this rule so every implementing agent delivers and runs an example program at the end of its work.
- **Incremental work:** When adding a new feature or module to an existing repository, either add a focused example for the new API or extend an existing example so the new surface is directly demonstrated in the preview.
