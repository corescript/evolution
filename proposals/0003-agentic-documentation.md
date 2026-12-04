---
id: proposal.0003
title: Agentic Documentation Pattern for CoreScript Libraries
authors: [Mark Malstrom]
status: draft
pull-request: "https://github.com/corescript/evolution/pull/8"
supersedes: []
---

# CS-0003: Agentic Documentation Pattern for CoreScript Libraries

* **Proposal:** CS-0003 (`proposal.0003`)
* **Author(s):** Mark Malstrom
* **Status:** Draft
* **Repositories:**
  * Unified documentation platform & site: `github:corescript/docs` (new repository)
  * Initial library adopters: `github:corescript/core-effect-ts`, `github:corescript/core-effect-swift`, `github:corescript/core-effect-rs`
  * Scope: Every library published under `github:corescript/*`
* **Prior Art & Reference Architecture:**
  * [Pitlane Proposal 0004: Documentation Rebuild](https://github.com/pitlane-tools/pitlane/blob/main/proposals/0004-documentation-rebuild.md)
  * [Pitlane Decision 0001: Static Documentation Delivery](https://github.com/pitlane-tools/pitlane/blob/main/decisions/0001-static-documentation-delivery.md)
  * Pitlane installed agent documentation export (`docs/build/installed.ts`, shipped in `pitlane`)
  * `@corescript/std` runnable doc examples and `LLMS.md` pipeline ([CS-0002](0002-typescript-effect-projection.md))
* **Policies Checked:**
  * [Workbench Preview Policy: Runnable Example Programs](../policies/workbench-preview.md)

## Summary

This proposal establishes a single **agentic documentation pattern** for every library created in the CoreScript organization—starting with `core-effect-ts`, `core-effect-swift`, and `core-effect-rs`, and applying by default to all future `@corescript/*` and host-native libraries.

Every library maintains **one authoritative set of documentation sources** (topical guides, a declarative manifest, and verified native documentation comments) that drives **two synchronized delivery surfaces**:

1. **One unified, fully static organization documentation site (`github:corescript/docs`)** built with Remix and Pitlane on Cloudflare Workers static assets, adopting [Pitlane Proposal 0004](https://github.com/pitlane-tools/pitlane/blob/main/proposals/0004-documentation-rebuild.md) and [Pitlane Decision 0001](https://github.com/pitlane-tools/pitlane/blob/main/decisions/0001-static-documentation-delivery.md). It publishes topical guides alongside a **unified symbol-per-page API reference** rendered from language-native extractors (TypeDoc for TypeScript, Swift symbol graphs for Swift, `rustdoc` JSON for Rust, extensible to Kotlin and C#), Expressive Code highlighting, lazy Pagefind search, per-page Markdown counterparts (`.md` / `index.md`) advertised via `Link: rel="alternate"; type="text/markdown"`, copy/download Markdown controls, and both organization-wide and per-library `llms.txt` and `llms-full.txt` indexes.
2. **Version-pinned offline documentation installed inside every distributed library**, adapting Pitlane's installed-guides pattern (`INDEX.md`, rebased `guides/`, and package READMEs) together with `core-effect-ts`'s single-file `LLMS.md`. Coding agents inspect the exact documentation for the version installed in `node_modules/`, `$CARGO_HOME/registry/src/`, or SwiftPM's `.build/checkouts/` without network access, HTML scraping, or version skew.

Every code example in API documentation comments, authored guides, and `LLMS.md` is mechanically compiled/type-checked and executed against the library's public surface in CI.

## Motivation

[VISION.md](../VISION.md) opens with Principle 1: **Agents are the primary users.** Documentation is not an afterthought written solely for humans browsing a website; it is the primary interface through which coding agents discover idioms, verify signatures, learn portability constraints, and avoid hallucinating APIs from stale training data.

In an organization shipping parallel libraries across TypeScript, Swift, and Rust (with Kotlin and C# to follow), conventional documentation breaks down for agents in four concrete ways:

1. **Web-only and JS-dependent docs fail offline and waste context.** Agents working in local checkouts or sandboxed environments often lack web access, or must fetch heavy HTML shells whose navigation chrome drowns out the actual contract. Worse, web documentation typically tracks `main` or `latest`, drifting from the exact version pinned in a project's lockfile.
2. **Fragmented per-language doc hosts force agents to learn three worlds.** TypeDoc HTML, Swift-DocC archives, and `docs.rs` each use different URL conventions, search models, and markup structures, and none of them natively ship synchronized Markdown counterparts, `llms.txt` / `llms-full.txt`, or cross-language navigation.
3. **Unchecked prose examples silently rot.** Guide snippets that are not compiled and executed against the public API quickly diverge from real signatures, macro spellings, and error types, teaching agents code that does not build.
4. **Hand-maintained parallel docs drift.** Maintaining separate human guides, web pages, and `LLMS.md` agent summaries violates Principle 5 (**Specify once**). Whenever two representations must agree, their agreement must be the build system's responsibility.

### Alignment with `VISION.md` and Pitlane Precedent

This design directly operationalizes four CoreScript principles and two proven Pitlane decisions:

* **Principle 1 (Agents are the primary users):** Every web page has a clean Markdown counterpart linked via HTTP headers, every library has scoped `llms.txt` and `llms-full.txt` feeds, and every installed artifact carries offline `INDEX.md`, `LLMS.md`, and `guides/` matched to its exact version.
* **Principle 3 (Make trust mechanical):** All doc-comment examples, guide snippets, `LLMS.md` examples, relative links, manifest schemas, and reference IR exports are verified automatically by `mise run docs:test` and `mise run docs:check`.
* **Principle 5 (Specify once):** Authored guides, native doc comments, and `docs.manifest.json` are the sole authoring inputs. HTML, `.md` counterparts, `llms.txt`, `llms-full.txt`, Pagefind indexes, `sitemap.xml`, and installed offline Markdown derive from them automatically.
* **Principle 6 (Be native on every platform):** Libraries continue to emit first-class native documentation for their ecosystems (TSDoc + `.d.ts` on npm, DocC archives for Xcode/SwiftPM, rustdoc for `docs.rs`) while projecting a unified, agent-ready representation into `github:corescript/docs` and their installed packages.
* **Pitlane 0004 & Decision 0001 (Static Documentation Delivery):** Pitlane measured request-time documentation rendering on Cloudflare Workers Free (10 ms CPU ceiling) and proved that dense API reference pages (~2–3 MB HTML, thousands of outline headings and highlighted blocks) and even modest authored guides (9–25 ms CPU) cannot dependably SSR inside that budget. Prerendering every complete document at build time through one Remix + Pitlane application, serving static assets directly with zero Worker CPU, applying browser preferences via native `<details>` plus a narrow early-restoration script, and deriving `.md`, `llms.txt`, `llms-full.txt`, `_headers`, `_redirects`, and Pagefind from the exact same rendered HTML solved delivery, reliability, and agent parity in one stroke.

## Existing Baseline

Across the three libraries currently in the organization, documentation practices are strong individually but inconsistent in layout, tooling, and agent consumption:

| Repository | Ecosystem & Published Units | Native Reference Tooling | Authored Guides | Verified Examples | Offline Agent Docs | Web Docs / `llms.txt` |
| --- | --- | --- | --- | --- | --- | --- |
| `core-effect-ts` | npm: `@corescript/std`, `@corescript/vitest` | TSDoc in `.d.ts` (no TypeDoc site yet) | `guides/` has only `README.md`; topic docs live in `packages/std/ai-docs/src/` | `tooling/docgen/` type-checks (`tsrs`) and runs (`vitest`) all JSDoc `import.meta.vitest` examples and `ai-docs/src/` topics (`mise run docs:test`) | Generated, version-pinned `packages/std/LLMS.md` (`mise run docs:llms` / `docs:check`); no `INDEX.md`, no installed `guides/` | None |
| `core-effect-swift` | SwiftPM: `CoreEffect` (with `Effect`, `EffectMacros`, `EffectTesting` per CS-0001) | DocC comments built via `mise run docs` (`xcodebuild docbuild ... OTHER_DOCC_FLAGS=--warnings-as-errors`) | `guides/` has `getting-started.md`, `services-and-layers.md`, `testing-effects.md` | None for `guides/` code blocks; unit/macro tests cover API separately | None (`guides/` exists in git, but no `INDEX.md`, no `LLMS.md`, no link-check contract) | None |
| `core-effect-rs` | Cargo workspace: `core_effect` facade + `effect_rt`, `effect_std`, `effect_macros`, `effect_testing` | Rustdoc built via `mise run doc` (`cargo doc --workspace --locked --no-deps`, `RUSTDOCFLAGS="-D warnings"`); workspace lints enforce `missing_docs`, `missing_crate_level_docs`, `missing_errors_doc`, `missing_panics_doc` | `guides/` has `getting-started.md`, `services-and-layers.md`, `testing-effects.md` | Rustdoc doctests run under `cargo test`; `guides/*.md` code blocks are not yet compiled/tested | None (`guides/` is not yet packaged inside published `.crate` tarballs; no `INDEX.md` or `LLMS.md`) | None (aside from future `docs.rs` rustdoc) |

The gap is structural: `core-effect-ts` has verified examples and `LLMS.md` but no `guides/` or web docs; `core-effect-swift` and `core-effect-rs` have `guides/` and zero-warning native doc builds but no verified guide examples, no `INDEX.md`, no `LLMS.md`, and no packaged offline docs contract; and none of the three share a unified web documentation platform, symbol-per-page reference, `.md` counterparts, or `llms.txt` / `llms-full.txt` feeds.

## Proposed Architecture: Single Source, Two Surfaces

Every CoreScript library owns its documentation content and metadata inside its own repository. A single organization-wide documentation repository (`github:corescript/docs`) aggregates versioned documentation bundles from all registered libraries and builds the static website, Markdown twins, LLM indexes, and search index in one pass.

```text
┌────────────────────────────────────────────────────────────────────────────┐
│  Each Library Repository (core-effect-ts, core-effect-swift,               │
│  core-effect-rs, and every future github:corescript/* library)             │
│                                                                            │
│  Authoritative Inputs:                                                     │
│   • docs.manifest.json        (library metadata, packages, guide order)    │
│   • guides/*.md(x)            (topical guides + frontmatter)               │
│   • Source doc comments       (TSDoc / Swift DocC / Rustdoc)               │
│                                                                            │
│  Standardized Library Tasks (mise):                                        │
│   1. docs:test      → compile/typecheck & run all doc + guide examples     │
│   2. docs:extract   → native extractor → reference.ir.json + doc bundle    │
│   3. docs:installed → render offline INDEX.md, LLMS.md, rebased guides/    │
│   4. docs:check     → zero-warning native docs + schema + anti-drift gate  │
│                                                                            │
│  Outputs:                                                                  │
│   ├──► Surface A: Installed Offline Agent Docs (shipped in npm / .crate /  │
│   │               SwiftPM checkout: INDEX.md, LLMS.md, guides/, README.md) │
│   └──► Release Doc Bundle (manifest + guides + reference.ir.json)          │
└────────────────────────────────────┬───────────────────────────────────────┘
                                     │ pinned in libraries.json
                                     ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  Unified Org Documentation Site (github:corescript/docs)                   │
│  Single Remix + Pitlane app (@pitlane/vite-plugin-remix, @pitlane/content, │
│  @pitlane/theme, @pitlane/assets, Expressive Code, Pagefind)               │
│                                                                            │
│  One Build-Time Prerender Pass (docs-publish) → Cloudflare Static Assets:  │
│   • Complete static HTML (org home, CoreScript guides, per-library guides, │
│     unified multi-language symbol-per-page API reference, static 404.html) │
│   • Per-page .md / index.md counterparts + _headers (Link: rel="alternate")│
│   • Org /llms.txt & /llms-full.txt + per-library /<lib>/llms(-full).txt    │
│   • _redirects, sitemap.xml, documents.json, lazy Pagefind search index    │
└────────────────────────────────────────────────────────────────────────────┘
```

### Design Invariants

1. **One source of truth per library.** Guides live in `guides/`; API signatures and docstrings live in source code; package structure and reading order live in `docs.manifest.json`. Nothing is hand-duplicated between the website and installed package docs.
2. **HTML, Markdown, LLM indexes, and search cannot disagree.** On the web site, Markdown counterparts, `llms.txt`, `llms-full.txt`, and Pagefind search records are all derived from the same rendered `<article>` HTML produced by the Remix + Pitlane build (Pitlane `docs/build/publish.ts`).
3. **Every published document is static.** No request-time HTML rendering, no cookie-personalized responses, and zero Worker invocations on canonical document reads (Pitlane Decision 0001).
4. **Offline docs match the exact installed version.** Every distributed package carries its own version-pinned `INDEX.md`, `LLMS.md`, and rebased `guides/` updated automatically on release.
5. **Every code example is verified.** Any example in doc comments, guides, or `LLMS.md` that fails to compile, type-check, or pass its assertions fails `mise run check`.

---

## Library Repository Contract

Every library repository in `github:corescript/*` implements the following contract.

### 1. Documentation Manifest (`docs.manifest.json`)

Each library repository commits a `docs.manifest.json` at its root, validated against a versioned JSON Schema hosted by `github:corescript/docs`. It declares everything both the offline generator and the unified web site need:

```json
{
  "$schema": "https://corescript.dev/schemas/docs-manifest.v1.json",
  "schemaVersion": 1,
  "id": "core-effect-swift",
  "slug": "core-effect-swift",
  "title": "core-effect-swift",
  "summary": "Swift-first Effect 4 projection and CoreScript Swift runtime.",
  "language": "swift",
  "ecosystem": "swiftpm",
  "version": "0.1.0",
  "upstreamPin": {
    "name": "effect",
    "version": "4.2.0",
    "commit": "b16fde22dd9ade441a56c0b05006b171cf3a31a8"
  },
  "repository": "https://github.com/corescript/core-effect-swift",
  "siteBaseUrl": "https://corescript.dev/core-effect-swift",
  "packages": [
    {
      "name": "Effect",
      "kind": "module",
      "description": "Strongly typed Effect<Success, Failure, Requirements> API for Swift applications.",
      "readme": "README.md",
      "exports": ["Effect", "EffectTesting"]
    },
    {
      "name": "CoreEffect",
      "kind": "module",
      "description": "Low-level erased runtime layer and CoreScript Swift compiler target.",
      "readme": "README.md",
      "exports": ["CoreEffect"]
    }
  ],
  "guideGroups": [
    {
      "title": "Fundamentals",
      "guides": ["getting-started", "services-and-layers", "testing-effects"]
    }
  ],
  "llms": {
    "intro": "guides/llms-intro.md",
    "includeGuides": ["getting-started", "services-and-layers", "testing-effects"]
  },
  "reference": {
    "extractor": "swift-symbolgraph",
    "irPath": ".docs/reference.ir.json"
  }
}
```

Knope updates `version` in `docs.manifest.json` alongside `package.json`, `Cargo.toml`, or release tags so manifest metadata, `LLMS.md`, and web publications stay locked to the exact release version.

### 2. Authored Guides (`guides/`)

* Every library places reader-facing topical guides in `guides/<slug>.md` (or `.mdx` when reusable documentation components are genuinely needed; plain Markdown is preferred by default).
* Required frontmatter fields:
  * `id: guide.<slug>` (preserving existing Workbench record validation across `core-effect-swift`, `core-effect-rs`, and `core-effect-ts`)
  * `title`: concise page title
  * `description`: one-sentence summary used in web metadata, `INDEX.md`, `llms.txt`, and `llms-full.txt`
* Optional frontmatter fields: `llms: true | false` (controls inclusion in `LLMS.md`; defaults to `true`), `variants` (for libraries that have separately addressable renditions, matching Pitlane 0004), and `topics` (keywords for agent search).
* Guides are **topic-oriented**, not numbered tutorial chapters. Navigation groups related topics without implying a mandatory reading order.
* Shared authoring partials (for example `guides/_partials/*.md`) are excluded from publication, indexing, and installed mirrors.
* Every library ships at least `guides/getting-started.md` covering installation, core idioms, and a worked example.
* Where `core-effect-ts` currently splits topical guides between an empty `guides/` directory and `packages/std/ai-docs/src/`, CS-0003 unifies them so `guides/` is the single authored source for both human readers and `LLMS.md`.

### 3. Native Documentation Comments & Verified Examples

Each language keeps its idiomatic documentation comments and enforces zero-warning builds and verified examples:

| Language | Native Doc Standard | Native Build Gate | Example Verification (`mise run docs:test`) |
| --- | --- | --- | --- |
| **TypeScript** | TSDoc in public modules; `@corescript-js-only` portability tags where applicable | `tsrs` declaration emit + strict TSDoc/TypeDoc extraction with zero broken references | Generalizes `core-effect-ts`'s `tooling/docgen/`: extracts every JSDoc example (`import.meta.vitest` / fenced `ts`) and every fenced `ts` block in `guides/*.md` (unless explicitly opted out with a documented fence tag such as `no-check` / `pseudocode`), type-checks under `tsrs` at original source line numbers, and executes runnable examples under Vitest against public package entrypoints. |
| **Swift** | Swift-DocC documentation comments on all `public` declarations | `xcodebuild docbuild ... OTHER_DOCC_FLAGS=--warnings-as-errors` (zero unresolved symbol links) | A SwiftPM doc-example runner extracts fenced `swift` blocks from `guides/*.md` (and doc comments where marked runnable), compiles them against the public package products (never `@testable`), and executes runnable snippets under `swift test` / `swift run`. |
| **Rust** | Rustdoc comments enforced by workspace lints (`missing_docs`, `missing_crate_level_docs`, `missing_errors_doc`, `missing_panics_doc`) | `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --locked --no-deps` | `cargo test --doc --workspace --locked` verifies all rustdoc examples; a dedicated doc-test target includes `guides/*.md` via `#[doc = include_str!("...")]` (or an equivalent harness) so every `rust` fence compiles and runs against the public `core_effect` / crate APIs. |

Skipped or illustrative pseudo-code snippets must use an explicit, auditable fence marker (such as `text` or `ts no-check` / `swift no-check` / `rust ignore`) with a reason; untagged language fences are verified by default.

### 4. Standard `mise` Tasks

Every library repository exposes four uniform documentation tasks, with `docs:test` and `docs:check` wired into `mise run check`:

| Task | Responsibility |
| --- | --- |
| `mise run docs:test` | Type-check/compile and execute all doc-comment and guide examples against the library's public API. |
| `mise run docs:extract` | Run the language-native API extractor and write the schema-validated `reference.ir.json` and portable doc bundle. |
| `mise run docs:installed` | Generate the offline installed documentation set (`INDEX.md`, `LLMS.md`, rebased `guides/`, and README link checks) formatted with the repo's Markdown formatter (`dprint`). |
| `mise run docs:check` | Run the native doc build (warnings as errors), validate `docs.manifest.json` and `reference.ir.json`, verify all links in guides and installed docs, and fail if generated installed docs (`INDEX.md`, `LLMS.md`, rebased `guides/`) are stale relative to their sources. |

---

## Installed Offline Agent Documentation Contract

Adapting Pitlane's `docs/build/installed.ts` and `core-effect-ts`'s `LLMS.md`, every distributed library ships plain-Markdown documentation matched to its installed version so coding agents can read it directly from disk.

### Standard Installed File Set

1. **`INDEX.md`** — Compact, scannable entry point for coding agents (modeled directly on Pitlane's `installedIndex()`):
   * States the exact installed library name, version, and any pinned upstream specification.
   * Instructs agents to search this index by task, export, or description, and to follow installed declarations/sources for exact signatures.
   * Lists every guide grouped in `docs.manifest.json` order as Markdown tables (`| Guide | Description |`) with **relative links** to the installed `guides/*.md` files.
   * Lists every public package, subpath, module, or crate (`| Exports | Description | Docs |`) linked to its local `README.md`.
2. **`LLMS.md`** — Version-pinned, single-file agent guide synthesized from the library's authored `guides/` (and optional `llms.intro` preface):
   * Begins with a generation comment, H1 title, and an explicit version pin (e.g., `This guide is pinned to \`@corescript/std@0.1.0\`, the CoreScript projection of \`effect@4.2.0\` (commit \`b16fde22dd\`).`).
   * Teaches canonical CoreScript idioms first (e.g., portable function spellings in TypeScript, `@Service`/`#effect` in Swift, `effect!`/`#[service]` in Rust).
   * Designed for agents that prefer reading one self-contained Markdown file into context.
3. **`guides/*.md`** — Plain-Markdown mirrors of every published guide for the library:
   * If a guide is authored in MDX with documentation components, the generator renders its semantic Markdown meaning (no unresolved JSX tags or imports, matching Pitlane 0004).
   * All links between guides in the same library are rewritten via an AST-safe Markdown link rewriter (preserving formatting and code blocks, following Pitlane's `rewriteMarkdownLinks()`) to relative local paths (e.g., `services-and-layers.md`).
   * Links to web-only symbol pages or other libraries are rewritten to canonical absolute `.md` URLs on the organization documentation site (e.g., `https://corescript.dev/core-effect-swift/api/effect/struct/effect.md`).
4. **Package / Crate / Target `README.md`** — Every published unit's `README.md` includes a concise `## Documentation` section listing `INDEX.md`, `LLMS.md`, `guides/`, and the online documentation and `llms.txt` URLs (matching `packages/pitlane/README.md`), with links rebased for installed consumers.

### Ecosystem-Specific Packaging

Each package ecosystem exposes installed files differently; every CoreScript library adopts the native layout for its ecosystem:

| Ecosystem | Where Coding Agents Find Installed Docs | Packaging Mechanism |
| --- | --- | --- |
| **TypeScript / npm** (`core-effect-ts`, future `@corescript/*`) | `node_modules/@corescript/<pkg>/INDEX.md`, `LLMS.md`, `guides/*.md`, `README.md` (plus `.d.ts` files for exact TSDoc) | Include `"INDEX.md"`, `"LLMS.md"`, `"guides"`, and `"README.md"` in each published package's `"files"` array in `package.json`. In multi-package workspaces, secondary packages (such as `@corescript/vitest`) ship their own `README.md` and `LLMS.md`/`INDEX.md` (or link cleanly to companion guides). |
| **Swift / SwiftPM** (`core-effect-swift`, future Swift packages) | `.build/checkouts/<repo>/INDEX.md`, `LLMS.md`, `guides/*.md`, `README.md` (CLI) or `SourcePackages/checkouts/<repo>/...` (Xcode), alongside `Sources/` DocC comments | SwiftPM checks out the full tagged git tree. `INDEX.md`, `LLMS.md`, and `guides/` live at the repository root and are updated by `mise run docs:installed` and Knope before tagging. Root-level Markdown files sit outside `Sources/` and add zero Swift compilation cost. |
| **Rust / crates.io** (`core-effect-rs`, future crates) | `$CARGO_HOME/registry/src/<index>/<crate>-<version>/INDEX.md`, `LLMS.md`, `guides/*.md`, `README.md` (alongside `src/` rustdoc) | The primary facade crate (`crates/core_effect/`) — and any standalone publishable crate — includes `INDEX.md`, `LLMS.md`, and `guides/` via `Cargo.toml`'s `include` list (staged into the crate at build/release time and checked for zero drift by `docs:check`). Sub-crates (`effect_rt`, `effect_std`, `effect_macros`, `effect_testing`) ship their own `README.md` pointing to the facade's `INDEX.md`/`LLMS.md` and web `.md` URLs. Package size checks ensure `.crate` archives remain well under crates.io's 10 MB limit. |

### Anti-Drift & Consumer Verification

* `mise run docs:check` verifies that generated installed docs match what is committed/staged and that every relative link inside `INDEX.md`, `LLMS.md`, `guides/*.md`, and `README.md` resolves to a file actually present in the packaged artifact.
* Each repository's outside `consumer/` verification (`mise run consumer`, `mise run std:consumer`, etc.) asserts that the packed artifact (npm tarball, unpacked `.crate`, or SwiftPM dependency) contains `INDEX.md`, `LLMS.md`, and `guides/getting-started.md` with valid relative links.

---

## Unified Reference Intermediate Representation (`reference.ir.json`)

To render one coherent symbol-per-page API reference across TypeScript, Swift, and Rust (and later Kotlin and C#) without duplicating templates or scraping HTML from three incompatible doc generators, every language extractor emits a single language-neutral JSON format: **`reference.ir.json`** (`schemaVersion: 1`).

### Canonical Symbol Identity & Data Model

Adopting Pitlane 0004's symbol-per-page rules across languages:

* **One canonical page per top-level documented declaration**, even when re-exported from multiple public modules, subpaths, or facade crates (for example, `effect_std::Effect` re-exported as `core_effect::Effect` and `core_effect::prelude::Effect`, or `@corescript/std`'s root barrel re-exporting `@corescript/std/Effect`).
* **Deterministic identity:** Each symbol's canonical `id` and URL slug derive from `(library, definingModule, kind, qualifiedName)` — never from traversal order, compiler internal IDs, or numeric collision suffixes.
* **Re-exports never duplicate pages or search entries.** Each canonical symbol lists all of its public `importPaths` and `aliases`; every exporting module overview links to the canonical page, and Pagefind indexes aliases against that single destination.
* **Overloads appear together** on one symbol page.
* **Members stay on their containing type's page** as addressable `#member` sections (methods, properties, initializers, enum cases, associated types, trait implementations), keeping navigation compact and symbol pages self-contained.

Core schema structure:

```ts
interface ReferenceIR {
  schemaVersion: 1;
  library: {
    id: string;
    slug: string;
    version: string;
    language: "typescript" | "swift" | "rust" | "kotlin" | "csharp";
    repository: string;
    commit: string;
    upstreamPin?: { name: string; version: string; commit: string };
  };
  modules: ReferenceModule[];
  symbols: ReferenceSymbol[];
}

interface ReferenceModule {
  id: string;                 // e.g. "std/Effect", "Effect", "effect_std::effect"
  slug: string;               // URL segment, e.g. "effect"
  name: string;               // Display name, e.g. "@corescript/std/Effect"
  importPath: string;         // Canonical import/use spelling
  summary: string;
  discussion?: string;        // Markdown
  symbolIds: string[];        // Defined + re-exported top-level symbol IDs
  badges?: Badge[];           // e.g. feature flags, platform availability
}

interface ReferenceSymbol {
  id: string;                 // Canonical stable ID
  definingModuleId: string;
  slug: string;               // Canonical symbol URL slug
  name: string;
  qualifiedName: string;
  kind:
    | "function"
    | "class"
    | "struct"
    | "enum"
    | "interface"
    | "protocol"
    | "trait"
    | "type-alias"
    | "constant"
    | "variable"
    | "macro"
    | "namespace";
  importPaths: string[];      // Every public import/use path reaching this symbol
  aliases?: string[];         // Public re-export aliases
  badges?: Badge[];           // e.g. "Sendable", "@corescript-js-only", "feature: testing", "async"
  summary: string;
  discussion?: string;        // Markdown with resolved symbol link tokens
  signatures: Signature[];    // Structured declaration(s), type params, params, return, throws/errors
  examples?: CodeExample[];   // Language-tagged verified examples
  errors?: string;            // Documented failure / throws / # Errors / # Panics prose
  members?: ReferenceMember[];// Addressable sections (#<member-slug>) on this symbol's page
  seeAlso?: string[];         // Canonical symbol IDs or guide URLs
  source?: { path: string; line: number; url: string };
}
```

Unresolved internal cross-references inside `reference.ir.json` fail `mise run docs:check` (unless explicitly targeting an external standard-library symbol such as `Swift.Sendable`, `std::error::Error`, or DOM types, which resolve to configured external doc URLs or render as styled code).

### Language-Native Extractors

Each extractor is a small, testable tool owned by the CoreScript docs toolchain (living in `github:corescript/docs` or a companion tooling package) and invoked by `mise run docs:extract`:

1. **TypeScript Extractor (`extract-ts`):**
   * Uses TypeDoc's JSON model as its compiler front end, retaining an isolated compatible TypeScript compiler environment where needed for TypeScript 7 compatibility (following Pitlane 0004's `.typedoc/` precedent — never downgrading a library's own TypeScript toolchain).
   * Reads `package.json` `exports` to map public subpaths (`@corescript/std`, `@corescript/std/Effect`, `@corescript/std/schema`, `@corescript/std/testing`, `@corescript/vitest`), excluding `internal/*` and private declarations.
   * Deduplicates barrel re-exports back to their defining module while recording all public import paths.
   * Preserves `@corescript-js-only` portability tags, `dual` overloads, type parameters, JSDoc `@example` blocks, and source permalinks.
2. **Swift Extractor (`extract-swift`):**
   * Consumes official Swift symbol graph JSON emitted by `swift package dump-symbol-graph` / `swift-symbolgraph-extract` (already recognized in [VISION.md](../VISION.md) as Apple's authoritative SDK/module metadata format).
   * Maps `swift.struct`, `swift.class`, `swift.enum`, `swift.protocol`, `swift.func`, `swift.typealias`, `swift.var`, and Swift 6 macro declarations (`@Service`, `@EffectFn`, `@Layer`, `#effect`, `#yield`, etc.) into `ReferenceSymbol` records.
   * Attaches extension members (`extension Effectful where ScopeKind == Unscoped`, etc.) onto their owning protocol/type page with explicit constraint headings (`where` clauses), preserves Swift 6 `Sendable` / actor-isolation / availability metadata as badges, and resolves DocC symbol links (`` ``Symbol`` ``) to canonical IR IDs.
   * Emits separate module surfaces for `Effect`, `CoreEffect`, and `EffectTesting` without conflating high-level typed Swift APIs with low-level erased runtime symbols.
3. **Rust Extractor (`extract-rs`):**
   * Consumes `rustdoc` JSON (`cargo rustdoc -- -Z unstable-options --output-format json`) using a pinned nightly extraction toolchain isolated solely to `mise run docs:extract` (keeping `cargo test`, `cargo clippy`, and `cargo doc` strictly on the workspace's stable MSRV toolchain). The extractor validates `format_version` explicitly and fails with a clear upgrade diagnostic if a toolchain bump changes the JSON schema.
   * Traverses workspace crates (`core_effect`, `effect_std`, `effect_rt`, `effect_macros`, `effect_testing`) and canonicalizes `core_effect` facade re-exports (`pub use effect_std::*`, `core_effect::prelude::*`) to one canonical symbol page while listing every public `use` path (`core_effect::Effect`, `core_effect::prelude::Effect`, `effect_std::Effect`).
   * Maps structs, enums, traits, functions, type aliases, declarative/procedural macros (`effect!`, `scoped!`, `#[effect_fn]`, `#[service]`), inherent and trait `impl` blocks, `# Errors` / `# Panics` sections, Cargo feature gates (`feature = "testing"`), and rustdoc intra-doc links into `ReferenceIR`.
4. **Future Targets (Kotlin, C#):**
   * When CoreScript adds Kotlin and C# libraries, each adds a native extractor (Dokka JSON / Roslyn metadata + XML docs) emitting the same `reference.ir.json` schema. The web renderer, Markdown exporter, `llms.txt` pipeline, and Pagefind indexer require no language-specific special cases.

---

## Published Static Web Documentation Platform (`github:corescript/docs`)

The organization hosts **one unified static documentation site** in `github:corescript/docs`, following [Pitlane Proposal 0004](https://github.com/pitlane-tools/pitlane/blob/main/proposals/0004-documentation-rebuild.md) and [Pitlane Decision 0001](https://github.com/pitlane-tools/pitlane/blob/main/decisions/0001-static-documentation-delivery.md).

### 1. Application Stack & Static Delivery Contract

* **Framework & Styling:** One conventional Remix application built with Pitlane (`@pitlane/vite-plugin-remix`, `@pitlane/vite-plugin-fetch-server`, `@pitlane/content`, `@pitlane/theme`, `@pitlane/assets`, `satteri`).
  * Styling uses `@pitlane/theme` (`createTheme`, typed token schemas, `<Theme />`, `css()` mixins, `tva()` variants, and `lightDark()` following system color scheme without JavaScript or theme cookies).
  * Static content stays server-only during build-time prerendering. Interactive controls (search dialog, mobile drawers, package-manager disclosure sync, copy/download Markdown actions) use Remix `clientEntry` components, component-owned state, and lifecycle-scoped effects.
* **Syntax Highlighting:** Expressive Code owns all code rendering, GitHub Light/Dark system theming, self-hosted JetBrains Mono font, and library-owned copy buttons uniformly across authored guides, install groups, and generated multi-language API signatures/examples. Highlighting runs strictly at build/dev time—never in a production request path or browser. Opening file-name comments become frame titles rather than copied lines, and Markdown exports preserve them as fence `title="..."` attributes.
* **Complete Static Prerendering:** One Vite `docs-publish` build step renders every public route once through the built server entry and writes all outputs as static Cloudflare Workers assets:
  * Complete HTML documents (shell, navigation, outline, metadata, hydration descriptors, body) + static `404.html`
  * Zero request-time rendering, zero in-Worker HTML cache, zero cookie-personalized HTML, and zero Worker invocations for canonical document reads
  * Provider-native `_redirects` (explicit canonicalization + migration map for moved guides/symbols; unknown URLs return genuine HTTP 404)
  * Provider-native `_headers` advertising Markdown counterparts and UTF-8 media types
* **No-JavaScript & Accessibility Quality Bar:** Reading, ordinary links, deep links, package-manager/install alternatives (native `<details>` with default open), and library navigation all work without JavaScript. A single narrow early-restoration inline script is permitted solely to restore a stored package-manager preference from `localStorage` before paint without hiding the article; no second imperative bootstrap is allowed without a formal decision. Content complies with WCAG reflow; dialogs support keyboard dismissal, focus placement, and focus restoration; reduced motion is respected.
* **MDX Authoring & Typechecking Gate:** Guides requiring reusable Remix documentation components may use `.mdx`, backed by full VS Code IntelliSense and a headless CLI MDX check (`mdx-analyzer` / `checkMdx`) configured for Remix's `remix/ui` JSX runtime (never React types or `any` shims). Verifying the MDX Analyzer + Remix + TypeScript 7 matrix is an explicit Phase 1 implementation gate, matching Pitlane 0004.

### 2. URL Hierarchy & Multi-Library Information Architecture

URLs are predictable, human-readable, and consistent across every library so both humans and agents can navigate directly:

| Route Pattern | Content | Markdown Counterpart |
| --- | --- | --- |
| `/` | Organization home, CoreScript overview, and registered library directory | `/index.md` |
| `/corescript/<slug>` | Cross-cutting CoreScript architecture, vision, and conformance guides | `/corescript/<slug>.md` |
| `/<library>/` | Library overview (install, packages/crates/targets, quick start, links to guides & API) | `/<library>/index.md` |
| `/<library>/guides/<slug>` | Topical guide (e.g., `/core-effect-swift/guides/getting-started`) | `/<library>/guides/<slug>.md` |
| `/<library>/api/` | Library API reference overview (all public modules/subpaths/crates) | `/<library>/api/index.md` |
| `/<library>/api/<module>/` | Module/subpath/crate overview listing defined and re-exported symbols | `/<library>/api/<module>/index.md` |
| `/<library>/api/<module>/<kind>/<symbol>` | Canonical symbol-per-page reference (signatures, params, members, examples, errors, import paths) | `/<library>/api/<module>/<kind>/<symbol>.md` |
| `/llms.txt` | Organization-wide LLM index (CoreScript overview + every library with pointers to per-library LLM indexes) | Plain text (`text/plain; charset=utf-8`) |
| `/llms-full.txt` | Organization overview and all guides concatenated in reading order | Plain text (`text/plain; charset=utf-8`) |
| `/<library>/llms.txt` | Complete LLM index for one library in sidebar order (guides + modules + canonical symbol pages) | Plain text (`text/plain; charset=utf-8`) |
| `/<library>/llms-full.txt` | Complete single-file Markdown corpus for one library (overview + guides + API reference) | Plain text (`text/plain; charset=utf-8`) |

### 3. Single-Source Markdown Exports, HTTP Headers, and LLM Feeds

Directly following Pitlane's `docs/build/exports.ts` and `docs/build/publish.ts`:

* **Per-Page Markdown Counterparts:** For every published HTML document, `docs-publish` extracts its single `<article>` element, converts it to clean GFM Markdown (resolving documentation components to readable Markdown, preserving code-block languages and `title` attributes, and rewriting all on-site links to absolute `.md` URLs), and emits YAML frontmatter (`title`, `description`, `url`, `library`, `version`, `language`).
* **HTTP Discovery (`_headers`):** Every HTML route shape carries:
  ```text
  Link: <https://corescript.dev<markdown-path>>; rel="alternate"; type="text/markdown"
  ```
  Rules use parameterized route shapes to stay well within Cloudflare's 100-rule `_headers` ceiling, followed by `/*.md` dropping `Link` and setting `Content-Type: text/markdown; charset=utf-8`, and `text/plain; charset=utf-8` on all `llms*.txt` endpoints.
* **Copy / Download Markdown Controls:** Every guide and API reference page exposes accessible controls to copy the page's Markdown or open its `.md` counterpart directly.
* **`llms-full.txt` Splitting Contract:** Every `llms-full.txt` opens with a short machine-readable preface explaining its exact delimiter rules: each page begins with its title as the sole level-1 heading (`# Title`), followed by `Source: <canonical-.md-url>` and `> <description>`, running until the next `# ` heading outside code blocks.
* **Why Per-Library `/<library>/llms.txt` and `/<library>/llms-full.txt` Matter:** In a multi-library organization that will grow to dozens of packages (Effect projections, platform SDKs, SQL/HTTP drivers, CoreScript UI hosts), one monolithic `llms-full.txt` containing every symbol of every library would become too large for practical agent ingestion. Giving every library its own `/<library>/llms.txt` and `/<library>/llms-full.txt` — indexed from the root `/llms.txt` — keeps agent retrieval fast, targeted, and bounded.

### 4. Search Contract (Pagefind)

* Built during `docs-publish` from the exact same rendered `<article>` HTML and canonical URLs, loaded lazily in the browser only when the reader opens search.
* Every search document records structured metadata/filters for **`library`** (e.g., `core-effect-swift`), **`language`** (`TypeScript`, `Swift`, `Rust`), **`section`** (`Guide` vs. `API`), and **`module`** (e.g., `@corescript/std/Effect`, `effect_std`), plus symbol **`aliases`** so searching a re-exported name resolves to the canonical symbol page.
* Results clearly distinguish topical guides from API symbols and display the library/language badge so identical names across projections (`Effect`, `Layer`, `Scope`, `ManagedRuntime`) are never ambiguous.
* Keyboard opening, loading state, no-results state, and recoverable error feedback are required; search failure never impairs reading or navigation.

### 5. Library Ingestion & Release Automation

`github:corescript/docs` tracks registered libraries in a single checked-in registry file, `libraries.json`:

```json
{
  "libraries": [
    {
      "id": "core-effect-ts",
      "repository": "corescript/core-effect-ts",
      "ref": "v0.1.0",
      "bundle": "docs-bundle-v0.1.0.tar.gz",
      "sha256": "..."
    },
    {
      "id": "core-effect-swift",
      "repository": "corescript/core-effect-swift",
      "ref": "v0.1.0",
      "bundle": "docs-bundle-v0.1.0.tar.gz",
      "sha256": "..."
    },
    {
      "id": "core-effect-rs",
      "repository": "corescript/core-effect-rs",
      "ref": "v0.1.0",
      "bundle": "docs-bundle-v0.1.0.tar.gz",
      "sha256": "..."
    }
  ]
}
```

* **Release flow:** When a library repo cuts a release (via Knope), its release workflow runs `mise run docs:extract`, attaches the verified `docs-bundle-<version>.tar.gz` (`docs.manifest.json`, `guides/`, `reference.ir.json`, package READMEs) to the GitHub Release, and dispatches an automated update PR against `github:corescript/docs` bumping `libraries.json` (with SHA-256 integrity hash).
* **Local development & cross-repo PR previews:** `github:corescript/docs` supports an override flag/env var (e.g., `DOCS_LOCAL_OVERRIDES='{"core-effect-swift":"../core-effect-swift"}'`) so authors and agents can preview uncommitted guide or API changes locally or deploy a Cloudflare branch preview from a library PR before release.
* **Self-contained builds:** Production builds of `github:corescript/docs` verify each downloaded bundle's SHA-256 and validate every manifest and `reference.ir.json` against the schema before rendering. A broken library bundle fails the PR check cleanly rather than publishing corrupt docs.

---

## Onboarding New Libraries

Every new library repository created in `github:corescript/*` adopts the pattern as part of its initial scaffolding and acceptance criteria:

1. Commit `docs.manifest.json` and `guides/getting-started.md` (with `id`, `title`, `description` frontmatter).
2. Configure zero-warning native doc builds (`tsrs`/TypeDoc, `xcodebuild docbuild --warnings-as-errors`, or `cargo doc` with `-D warnings`).
3. Wire `mise run docs:test`, `mise run docs:extract`, `mise run docs:installed`, and `mise run docs:check` (included in `mise run check`).
4. Ship `INDEX.md`, `LLMS.md`, `guides/`, and updated `README.md` inside the published package/crate/SwiftPM tag, verified by the repository's `consumer/` test.
5. Attach the release doc bundle in the release workflow and register the library in `github:corescript/docs`'s `libraries.json`.

Once proven across `core-effect-ts`, `core-effect-swift`, and `core-effect-rs`, this checklist will be codified as an organization policy under `policies/` alongside [`policies/workbench-preview.md`](../policies/workbench-preview.md).

---

## Compatibility & Scope

### Compatibility

* **Native ecosystem documentation is preserved.** `core-effect-rs` continues to publish full rustdoc to `docs.rs`; `core-effect-swift` continues to build a warning-free DocC archive for Xcode and Swift Package Index; `core-effect-ts` continues to ship rich TSDoc inside `.d.ts` files on npm.
* **Existing Workbench record rules are preserved.** `guides/*.md` files keep `id: guide.<slug>` and `title` frontmatter, adding `description` as a backward-compatible field.
* **Existing `core-effect-ts` `LLMS.md` contract is preserved and extended.** `packages/std/LLMS.md` remains version-pinned and checked by `mise run docs:check`, gaining `INDEX.md` and `guides/` beside it.

### In Scope

* JSON Schemas for `docs.manifest.json` and `reference.ir.json` (`schemaVersion: 1`).
* Shared installed-docs generator (`INDEX.md`, `LLMS.md`, AST-safe rebased `guides/`, link verification).
* Three native API extractors: TypeScript (TypeDoc → IR), Swift (symbol graph JSON → IR), and Rust (`rustdoc` JSON → IR).
* Unified static web documentation repository (`github:corescript/docs`) built with Remix + Pitlane, Expressive Code, Pagefind, Markdown counterparts, `_headers`, `_redirects`, `sitemap.xml`, org + per-library `llms.txt` and `llms-full.txt`, and Cloudflare Workers static asset deployment.
* Full adoption in `core-effect-ts`, `core-effect-swift`, and `core-effect-rs` (including guide example verification, installed offline docs packaging, and release bundle automation).

### Explicitly Out of Scope (Non-Goals)

* **Multi-version historical web hosting** (e.g., versioned web dropdowns for old major releases): installed offline docs already pin every consumer to its exact installed version; web version selectors can be added later if major-version churn justifies the complexity.
* **In-browser interactive code playgrounds** (compiling/running Swift or Rust in WASM inside documentation pages).
* **Custom hosted MCP documentation servers** or request-time Worker search/RAG endpoints: static `.md` counterparts, `llms.txt`, `llms-full.txt`, and offline installed Markdown work natively with every coding agent at zero operational cost.
* **Ordered tutorial curricula:** guides remain topic-oriented; tutorials remain separate future work.
* **Extracting a generic public documentation framework:** build and prove `github:corescript/docs` for CoreScript first before considering external reuse (matching Pitlane 0004's scope discipline).

---

## Preview & Verification Plan

### Workbench Previews

1. **Unified Web Documentation Preview (`github:corescript/docs`):**
   * **Artifact:** Live Cloudflare Workers branch preview (via `wrangler versions upload`) rendering real guides and extracted symbol-per-page API references for `core-effect-ts`, `core-effect-swift`, and `core-effect-rs`.
   * **Manual & automated checks against the preview:**
     * Real browser verification of navigation across all three libraries, narrow-width reflow, light/dark system theming, copy-code controls, copy/download Markdown controls, no-JS reading of guides and `<details>` install groups, and Pagefind search filtered by library/language/kind.
     * HTTP probes confirming `200` on canonical HTML and `.md` counterparts, `Link: <...>; rel="alternate"; type="text/markdown"` headers on HTML pages (and absent on `.md`), `Content-Type: text/markdown; charset=utf-8` on `.md`, `200` on `/llms.txt`, `/llms-full.txt`, and `/<library>/llms(-full).txt`, `307` canonical redirects, and genuine `404` on unknown paths.
     * Cloudflare static-asset verification confirming document requests do not invoke application Worker code, paired with a reproducible measurement report (compressed/decoded JS bytes, Pagefind chunk transfer, artifact sizes) posted on the PR.
2. **Offline Installed Documentation Preview (per library repository):**
   * **Artifact:** Each library's `consumer/` test / runnable example program ([Workbench Preview Policy](../policies/workbench-preview.md)) verifies the packed distribution (`npm pack`, `cargo package`, SwiftPM checkout) contains `INDEX.md`, `LLMS.md`, and `guides/*.md` with zero broken local links and valid version pins, while executing the library's runnable preview program strictly against its public API.

### Acceptance Criteria

Implementation of CS-0003 is complete when all of the following pass mechanically:

1. **Schema & IR integrity:** `docs.manifest.json` and `reference.ir.json` validate against versioned JSON Schemas for `core-effect-ts`, `core-effect-swift`, and `core-effect-rs`, with zero unresolved internal cross-references and zero duplicate canonical symbol pages for re-exports.
2. **Verified examples across all three languages:** `mise run docs:test` compiles/type-checks and runs doc-comment and guide examples in `core-effect-ts`, `core-effect-swift`, and `core-effect-rs` with zero failures.
3. **Zero-drift installed offline docs:** `mise run docs:check` passes in all three repositories, and each repository's packed `consumer/` check confirms `INDEX.md`, `LLMS.md`, and `guides/` are present, version-pinned, and link-valid offline.
4. **Unified static web site:** `github:corescript/docs` builds all three libraries into complete static Cloudflare assets; every published HTML page has a matching `.md` counterpart, valid `Link` header, and entry in its library's `llms.txt` and `llms-full.txt`; Pagefind returns unambiguous language-tagged results for both guides and symbols.
5. **MDX tooling gate (if MDX guides are authored):** VS Code IntelliSense and headless CLI MDX typechecking against `remix/ui` are verified with positive and deliberate-error test cases.
6. **Agent usability smoke check:** Verified in a clean offline checkout of each library (reading only `INDEX.md` / `LLMS.md` / `guides/`) and against the preview's `/llms.txt` that an agent can discover installation, idioms, and exact symbol contracts without browsing HTML or external sites.
7. **Measurement report:** Published artifact sizes, compressed/decoded JS payload, search index transfer, and static-delivery evidence are recorded on the implementation PR.

---

## Phased Implementation Plan

1. **Phase 1 — Schemas & Unified Docs Platform (`github:corescript/docs`):**
   * Author JSON Schemas for `docs.manifest.json` and `reference.ir.json` (`v1`).
   * Bootstrap `github:corescript/docs` with Remix + Pitlane (`@pitlane/vite-plugin-remix`, `@pitlane/content`, `@pitlane/theme`, `@pitlane/assets`, Expressive Code, Pagefind, `docs-publish` static exporter, Cloudflare Workers static asset config, and branch-preview workflow).
   * Complete the MDX Analyzer + Remix + TypeScript 7 verification gate.
   * Build the shared installed-docs generator (`INDEX.md`, `LLMS.md`, AST-safe rebased `guides/`, link checker) and test it with a representative fixture library.
2. **Phase 2 — TypeScript Extractor & `core-effect-ts` Adoption:**
   * Implement `extract-ts` (TypeDoc → `reference.ir.json` with isolated TS compiler environment if needed, subpath export mapping, and `@corescript-js-only` badges).
   * Unify `packages/std/ai-docs/src/` into `guides/`; wire `docs.manifest.json`, `mise run docs:extract`, `docs:installed`, `docs:test`, and `docs:check`.
   * Ship `INDEX.md`, `LLMS.md`, and `guides/` inside `@corescript/std` (and companion docs in `@corescript/vitest`), verified in `consumer/`.
   * Register `core-effect-ts` in `github:corescript/docs` and verify guides, symbol pages, `.md`, and `llms*.txt` on a Cloudflare preview.
3. **Phase 3 — Rust Extractor & `core-effect-rs` Adoption:**
   * Implement `extract-rs` (`rustdoc` JSON → `reference.ir.json` with `format_version` guard, facade re-export canonicalization across `core_effect` / `effect_std` / `effect_rt` / `effect_macros` / `effect_testing`, and `# Errors` / `# Panics` / feature-flag extraction).
   * Add guide doctest verification (`docs:test`), `docs.manifest.json`, `INDEX.md`, `LLMS.md`, and `.crate` packaging + `consumer/` verification for `core_effect`.
   * Register `core-effect-rs` in `github:corescript/docs` and verify cross-library navigation and Pagefind disambiguation between TS and Rust symbols.
4. **Phase 4 — Swift Extractor & `core-effect-swift` Adoption:**
   * Implement `extract-swift` (Swift symbol graph JSON → `reference.ir.json` with DocC link resolution, extension-constraint grouping, macro declarations, and Swift 6 `Sendable`/availability badges).
   * Add SwiftPM guide-example compilation/run verification (`docs:test`), `docs.manifest.json`, `INDEX.md`, and `LLMS.md`.
   * Register `core-effect-swift` in `github:corescript/docs` and verify all three projections together on the Cloudflare branch preview.
5. **Phase 5 — Release Automation, Measurements, & Organization Policy:**
   * Wire Knope release workflows in all three repositories to upload verified doc bundles and open `libraries.json` update PRs on `github:corescript/docs`.
   * Capture and publish the browser/asset/static-delivery measurement report and run the offline/online agent smoke checks.
   * Follow up with an organization-wide policy in `corescript/evolution/policies/` making this pattern standard for all future libraries.

---

## Alternatives Considered

### Independent documentation site per library repository

Giving each library its own Remix/Pitlane site (`docs/` inside each repo) keeps each repository self-contained, but duplicates the Remix shell, theme, Expressive Code pipeline, Pagefind configuration, and Cloudflare deployment across every repo—and fragments cross-language discovery for libraries that intentionally mirror one another (`core-effect-ts`, `core-effect-swift`, `core-effect-rs`). One unified `github:corescript/docs` site consuming versioned bundles from each repo keeps infrastructure in one place while preserving per-library `/<library>/llms.txt` and independent library release lifecycles.

### Linking out to native API hosts (`docs.rs`, Swift-DocC) instead of a unified symbol-per-page IR

Delegating Swift and Rust API reference to DocC and `docs.rs` avoids writing two extractors, but breaks the core agentic contract: `docs.rs` and DocC do not publish uniform `.md` counterparts with `Link: rel="alternate"` headers, cannot participate in a single library `/<library>/llms-full.txt` or unified Pagefind symbol search, and force agents to parse three incompatible HTML formats. Because both Swift (`swift-symbolgraph-extract`) and Rust (`rustdoc --output-format json`) already emit structured JSON natively, normalizing them into one `reference.ir.json` is modest, mechanical work while keeping `docs.rs` and DocC intact for native ecosystem users.

### Hosted MCP documentation server or Worker-backed search

Running an MCP server or Cloudflare Worker search endpoint adds request-time infrastructure, cold-start/CPU budgets, authentication/discovery friction, and a hard online dependency. Plain Markdown counterparts, `llms.txt` / `llms-full.txt`, lazy static Pagefind, and offline installed `INDEX.md` / `LLMS.md` / `guides/` work out of the box with every coding agent, offline or online, with zero runtime cost.

### Maintaining separate human guides and `LLMS.md` agent docs

Authoring `guides/` for humans and `ai-docs/` / `LLMS.md` separately guarantees eventual drift and doubles authoring work. Generating `LLMS.md` and installed `guides/` directly from `guides/` (with concise frontmatter controls) upholds Principle 5 (**Specify once**).

### Server-rendering documentation with cookie preferences

Already evaluated and rejected in [Pitlane Decision 0001](https://github.com/pitlane-tools/pitlane/blob/main/decisions/0001-static-documentation-delivery.md) after direct measurements showed guide and dense reference SSR exhausting Cloudflare Workers Free's 10 ms CPU ceiling. Full build-time prerendering with native `<details>` and a narrow early-restoration script preserves functionality and eliminates server CPU risk completely.

---

## Open Questions

Each question notes our current leaning for review while this proposal is in `draft`:

1. **Canonical web domain and root path:** Should the unified site live at `corescript.dev` (with `/` as the organization landing page and `/<library>/...` for each library) or on a dedicated subdomain such as `docs.corescript.dev`?
   * *Current leaning:* `corescript.dev` root (with `/` as landing/directory and `/<library>/...` per library), keeping URLs short and matching `pitlane.tools`'s single-origin layout.
2. **Scope of the root `/llms-full.txt`:** As the organization grows beyond three libraries to dozens of `@corescript/*` packages, concatenating every library's full API reference into root `/llms-full.txt` could exceed practical single-file context budgets.
   * *Current leaning:* Root `/llms-full.txt` contains the CoreScript overview and authored guides across libraries, while each library's `/<library>/llms-full.txt` contains that library's complete guides plus symbol-per-page API reference (all linked from root `/llms.txt`).
3. **Pinning nightly `rustdoc` JSON in `core-effect-rs`:** `rustdoc --output-format json` currently requires nightly (`-Z unstable-options`), whereas `core-effect-rs` enforces a stable MSRV (`rust-version = "1.100"`).
   * *Current leaning:* Isolate a pinned nightly toolchain exclusively to `mise run docs:extract` (mirroring Pitlane 0004's isolated TypeDoc TypeScript environment), keeping `cargo test`, `cargo clippy`, and `cargo doc` strictly on the stable MSRV toolchain until Rust stabilizes `--output-format json`.
4. **Unifying `packages/std/ai-docs/src/` with `guides/` in `core-effect-ts`:** `core-effect-ts` already has a rich, test-verified `ai-docs/src/` tree organized into numbered topic folders (`01_effect` through `11_portability`).
   * *Current leaning:* Migrate those topics into `guides/` as the single authored source for both web guides and `LLMS.md`, preserving every type-checked and runnable Vitest example without losing coverage.
5. **Codifying as an organization policy:** Should a companion policy file (`policies/agentic-documentation.md`) be opened alongside this proposal or after Phase 4 proves the pattern across all three existing libraries?
   * *Current leaning:* Keep CS-0003 focused on the design and initial three-library rollout, then record the settled contract in `policies/agentic-documentation.md` once implementation evidence is in hand (matching how Pitlane recorded Decision 0001 after Proposal 0004).
