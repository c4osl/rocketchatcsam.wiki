# Contributing

## Getting started

1. Clone this repository
2. run `npm install`. This pulls in the Rocket.Chat Apps CLI as a project dependency.
3. develop your change against a new branch
4. push the branch, GitHub Actions runs the test suite automatically
5. open a PR to `main` once the branch is ready to integrate

## Which Rocket.Chat repos to trust

Rocket.Chat's app tooling is spread across several repos and npm packages, and not all of them are current. This list reflects what to use as of 2026-08-11 and needs rechecking over time.

### Follow

* **[RocketChat/Rocket.Chat](https://github.com/RocketChat/Rocket.Chat)**, the main monorepo. `packages/apps-engine` here is the real source for `@rocket.chat/apps-engine` on npm, which is the framework that an app is developed for: `App`, `IHttp`, `IRead`, `IPersistence`, and so on.
* **[RocketChat/Rocket.Chat.Apps-cli](https://github.com/RocketChat/Rocket.Chat.Apps-cli)**, which gives the `rc-apps` command used to package and deploy an app (its compiler, [RocketChat/Rocket.Chat.Apps-compiler](https://github.com/RocketChat/Rocket.Chat.Apps-compiler), is a separate repo it calls internally).
* **[Apps Engine docs](https://developer.rocket.chat/docs/rocketchat-apps-engine)**, the official developer docs, good for concepts, though they don't name specific repos or versions.

### Ignore

* **[RocketChat/Rocket.Chat.Apps-engine](https://github.com/RocketChat/Rocket.Chat.Apps-engine)** is archived and stuck at `v1.46.1` while npm is on `1.65.1`, since its source moved into the monorepo.
* **[RocketChat/Rocket.Chat.Apps-ts-definition](https://github.com/RocketChat/Rocket.Chat.Apps-ts-definition)** is archived and points at the Apps-engine repo above, which is itself stale. The real current source is the monorepo's `packages/apps-engine`.
* **[RocketChat/Rocket.Chat.Demo.App](https://github.com/RocketChat/Rocket.Chat.Demo.App)** hasn't been touched since April 2023 and shows outdated patterns.

It's not something that needs to be referenced, but it's worth noting that `packages/apps` in the monorepo is the private runtime that actually executes apps on the server.

## Project layout

`app/` holds everything that actually ships as part of the Rocket.Chat App: `PhotoDnaScanningApp.ts` and everything it imports. `tests/` sits as a sibling directory, deliberately not nested inside `app/`.

`rc-apps` compiles every `.ts` file under whatever directory it's run from, with no way to exclude a subdirectory. Our tests import `node:test`, and `rc-apps`'s own module resolver doesn't know what that is, so if it ever saw the test suite, `rc-apps package --no-compile` and `rc-apps submit` would fail before producing anything. Keeping `tests/` outside `app/`'s tree avoids that entirely. This is why `package`/`deploy`/`submit` all `cd app` first.

## Tests

Unit tests live under `tests/`, mirroring `app/`. Run them with `npm test`. They mock `IHttp`/`IRead`, so nothing hits the network.

`tests/fixtures/SampleImages` has a set of PhotoDNA sample images from Microsoft for exercising the API.

`tests/integration/photoDnaLiveConnection.test.ts` hits the live PhotoDNA API for real, to confirm a key and network access actually work. It's not part of `npm test` or CI since it needs a real key, see [Installation](Installation) for how to run it.

## app/package.json is generated, not hand-maintained

`scripts/generate-app-package-json.js` writes `app/package.json` from the root `package.json`'s `typescript`, `@types/node`, `@rocket.chat/apps-engine`, and `@rocket.chat/ui-kit` versions. It runs automatically before `package`/`deploy`/`submit` via npm's `pre*` script hooks. The generated file is gitignored, there's exactly one hand-maintained source of truth for these versions.

`rc-apps` needs `app/package.json` for two things. Its own pre-flight check reads `devDependencies['@rocket.chat/apps-engine']` to compare against `app.json`'s `requiredApiVersion`. Rocket.Chat's own Marketplace review also reads it to pick a TypeScript compiler version, falling back to an ancient one (2.9.1, this app's original scaffold version) if it's missing, which can't parse this project's optional chaining or nullish coalescing syntax. A submission without `app/package.json` present failed with `Unexpected token '?'`.

## Why `PhotoDNACloudService` builds lazily

`AppsEngineValidator.compiledRequire()`, in `@rocket.chat/apps-compiler`, runs a compiled file in a `vm` context with a fresh `exports` object, then does:

```js
const result = vm.runInContext(compilationResult.files[`${filename}.js`].compiled, context);
if (Object.keys(exports).length === 1) {
    return result;
}
return exports;
```

`result` is the vm's completion value. A file whose last line is `exports.Foo = Foo;` happens to produce `Foo` as that value, which is why checking the top-level file works. The problem shows up one level down: when that file requires another file with a single export, the same completion-value trick fires again, but the calling code expects a real module object like `SomeModule_1.SomeExport` and gets a bare value instead.

**Reproduction:** have a main App class require another file that exports exactly one class, and instantiate that class in the constructor. Running `rc-apps package` fails with `TypeError: <Name>_1.<Name> is not a constructor`, even though the same code compiles and runs fine on a real Rocket.Chat server. Most TypeScript projects put one class per file, so this comes up often.

An earlier version of this app was rejected from the Marketplace with exactly this error, `PhotoDNACloudService_1.PhotoDNACloudService is not a constructor`, confirming Rocket.Chat's own review infrastructure hits the same bug.

[PR #25](https://github.com/RocketChat/Rocket.Chat.Apps-compiler/pull/25) attempted a related fix in 2021, for multi-level inheritance ([issue #24](https://github.com/RocketChat/Rocket.Chat.Apps-compiler/issues/24)). It worked under `ts-node`, broke after publication, and was [reverted](https://github.com/RocketChat/Rocket.Chat.Apps-compiler/pull/29) "until we have the time to solve it properly." That never happened, `apps-compiler` is still on `0.7.0` with the same bug.

**Fix:** since Rocket.Chat's own infrastructure runs this same unpatched code, patching our own local copy doesn't help. `PhotoDNACloudService` builds lazily, on first use, instead of in `PhotoDnaScanningApp`'s constructor:

```ts
private lazyPhotoDnaService: PhotoDNACloudService | undefined;

private get photoDnaService(): PhotoDNACloudService {
    if (!this.lazyPhotoDnaService) {
        this.lazyPhotoDnaService = new PhotoDNACloudService();
    }
    return this.lazyPhotoDnaService;
}
```

`checkInheritance()` only runs the app's synchronous constructor, so a dependency that's never instantiated there never triggers the bug, regardless of its own export count. Rocket.Chat's own [Demo App](https://github.com/RocketChat/Rocket.Chat.Demo.App) has the same single-export shape, but its constructor only calls `super()`, which is why it's never hit this. Keep this in mind for any new dependency `PhotoDnaScanningApp` instantiates directly in its own constructor.

## Publishing to the Marketplace

This is a maintainer-only step, submitting an app update for review, not something most contributors will ever need to do.

Follow [Rocket.Chat's own marketplace submission docs](https://developer.rocket.chat/docs/app-submission-to-the-marketplace): `cd app`, then run `rc-apps package --no-compile` to build a submission zip, or `rc-apps submit` to package and submit it directly (prompts for a Rocket.Chat Cloud login and the app's category and pricing details).

`npm run package -- --no-compile` and `npm run submit`, run from the project root, do the same thing, and guarantee you're using this project's own local copy of `rc-apps` rather than a global install that might not match.

### `requiredApiVersion` must match `@rocket.chat/apps-engine` exactly

If `app/app.json`'s `requiredApiVersion` and the root `package.json`'s `@rocket.chat/apps-engine` devDependency ever drift apart, the Marketplace's remote compiler fails with a bare `Internal Error`, no diagnostic content at all. [`TypescriptCompiler.js`](https://github.com/RocketChat/Rocket.Chat.Apps-compiler/blob/master/src/definition/compilers/TypescriptCompiler.js) throws that error whenever the TypeScript Language Service reports compiler options diagnostics; the diagnostics themselves are only `console.log`'d server-side, never returned to the submitter. Resubmitting the exact same export usually compiles fine on the next attempt, without changing anything, so this can look like a flaky Marketplace rather than a real problem. Keep the two values equal instead of relying on the retry.

### Pinned dependency versions

A few dependencies are pinned to specific versions rather than ranges, because the Marketplace's remote install environment fails differently than a local one:

* `@types/node` is pinned to `18.18.6`. `18.18.7` and later add a dependency on `undici-types` for Fetch API globals, which the Marketplace can't resolve regardless of how it's declared.
* `typescript` is pinned to `5.5.4`, the newest version whose `Buffer` typing is still compatible with `@types/node@18.18.6`. `5.6.2` and later report `Interface 'Buffer' incorrectly extends interface 'Uint8Array<ArrayBufferLike>'`.
* `@rocket.chat/ui-kit` is pinned to `0.36.1`. `1.0.0` and later drop `IBlock`, a deprecated export that `@rocket.chat/apps-engine`'s own `.d.ts` files still import. `1.1.0` and later also ship a broken `typia` dependency, a Yarn-internal patch reference that only resolves inside Rocket.Chat's own monorepo.
* `@rocket.chat/icons` is required as an explicit dependency because `ui-kit`'s own type declarations reference it.

See also: [Installation](Installation), [Troubleshooting](Troubleshooting)
