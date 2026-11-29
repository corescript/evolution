# CoreScript

CoreScript is a way to write a whole product in TypeScript and ship it natively on every platform. Shared code is written once. Each platform's views are written separately, in TypeScript, against that platform's own toolkit.

Nothing here is implemented yet. This repository holds the vision, and it will hold the proposals that follow from it.

## What it is

- A strict subset of TypeScript. A CoreScript program is an ordinary TypeScript program that every TypeScript tool accepts, written without the features that only a JavaScript engine can run.
- A compiler from that subset to Swift source, with Kotlin and C# to follow. The app that ships contains no JavaScript engine. On the web and on servers the same source runs as JavaScript.
- TypeScript declarations generated from each platform's SDK, so that platform APIs are used exactly as they exist on the platform.
- Node's built-in modules on every native target, as many as each platform allows, each implemented over the platform's own APIs.
- The Effect programming model as the standard library, in first-party `@corescript/*` packages that keep Effect's API and replace its implementation.
- CoreScript UI, in which a feature's behavior is one shared program and its view is written once per toolkit.

## A taste

A function states how it can fail and what it needs in its type, and the stock TypeScript checker enforces both. Package names are illustrative.

```ts
import { Context, Effect } from "@corescript/std";
import { Schema } from "@corescript/schema";

export interface Cart {
  readonly id: string;
}

export class StoreError extends Schema.TaggedError<StoreError>()("StoreError", {}) {}

export class CartNotFound extends Schema.TaggedError<CartNotFound>()("CartNotFound", {
  id: Schema.String,
}) {}

export class CartStore extends Context.Service<CartStore, {
  find(id: string): Effect.Effect<Cart | undefined, StoreError>;
}>()("shop/CartStore") {}

// (id: string) => Effect<Cart, CartNotFound | StoreError, CartStore>
export const loadCart = Effect.fn("loadCart")(function* (id: string) {
  const store = yield* CartStore;
  const cart = yield* store.find(id);
  if (cart === undefined) return yield* new CartNotFound({ id });
  return cart;
});
```

This file is what Node and a browser load, and what the compiler turns into Swift for an iPhone. A program runs `loadCart` once it provides a `CartStore`, and does not compile until it does.

## Documents

- [VISION.md](VISION.md) explains what CoreScript is for, states the eight principles the design follows, and describes each part: the subset, the compiler, the platform declarations, Node's modules, the libraries, and CoreScript UI. It ends with open questions and the alternatives we considered.
- [proposals/](proposals/) is empty. Each concrete design will be proposed and reviewed there.

## History

This is the project's second direction. The first was a dialect of TypeScript with its own syntax, compiler, content-addressed codebase, source control, and package registry. It was set aside on 2026-11-29 and is preserved, with its one draft proposal, at the [`archive/dialect-vision`](https://github.com/corescript/evolution/tree/archive/dialect-vision) tag. [VISION.md](VISION.md#a-typescript-dialect-with-its-own-tools) records why.

## Status

The project is at the design stage. The first release targets JavaScript and Apple platforms, and [VISION.md](VISION.md#order-of-work) proposes the order of work.
