# Troubleshooting

The app generates logs when it screens images, reachable from the App Info page:

![logs](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/logs.png)

Setting up a local Rocket.Chat instance for testing and debugging is [very easy with Docker](https://docs.rocket.chat/deploy/deploy-rocket.chat/deploy-with-docker-and-docker-compose). [Rancher Desktop](https://rancherdesktop.io/) is a free alternative to Docker Desktop.

On Windows, running npm commands from PowerShell needs package names with an `@` in them quoted, or PowerShell reads it as the splat operator.

## A note about our two package patches

`npm install` applies two patches via `patch-package`:

* `patches/@rocket.chat+apps-cli+1.14.0.patch` stops `rc-apps` from overwriting `app.json`'s `requiredApiVersion` to match the `@rocket.chat/apps-engine` devDependency version, since we set that value deliberately.
* `patches/@rocket.chat+apps-compiler+0.7.0.patch` fixes the bug below.

### `AppsEngineValidator.compiledRequire()` breaks any required module with exactly one export

`compiledRequire()`, in `compiler/AppsEngineValidator.js`, runs a compiled file in a `vm` context with a fresh `exports` object, then does:

```js
const result = vm.runInContext(compilationResult.files[`${filename}.js`].compiled, context);
if (Object.keys(exports).length === 1) {
    return result;
}
return exports;
```

`result` is the vm's completion value. A file whose last line is `exports.Foo = Foo;` happens to produce `Foo` as that value, which is why checking the top-level file works. The problem shows up one level down: when that file requires another file with a single export, the same completion-value trick fires again, but the calling code expects a real module object like `SomeModule_1.SomeExport` and gets a bare value instead.

**Reproduction:** have a main App class require another file that exports exactly one class, and instantiate that class in the constructor. Running `rc-apps package` fails with `TypeError: <Name>_1.<Name> is not a constructor`, even though the same code compiles and runs fine on a real Rocket.Chat server. Most TypeScript projects put one class per file, so this comes up often.

**Fix:** always return the real `exports` object from `compiledRequire()`, and move the single-export unwrap into `checkInheritance()`, the only caller that wants it:

```js
compiledRequire(filename, compilationResult) {
    filename = filename.replace(/\\/g, "/");
    const exports = {};
    const context = vm.createContext({
        require: (filepath) => { /* unchanged */ },
        exports,
    });
    vm.runInContext(compilationResult.files[`${filename}.js`].compiled, context);
    return exports;
}

checkInheritance(mainClassFile, compilationResult) {
    const { App: EngineBaseApp } = this.appSourceRequire("@rocket.chat/apps-engine/definition/App");
    const mainClassModule = this.compiledRequire(mainClassFile, compilationResult);
    let RealApp;
    if (typeof mainClassModule === "function") {
        RealApp = mainClassModule;
    } else {
        const exportedKeys = Object.keys(mainClassModule || {});
        RealApp =
            mainClassModule?.default ??
            mainClassModule[mainClassFile] ??
            (exportedKeys.length === 1 ? mainClassModule[exportedKeys[0]] : undefined);
    }
    // unchanged from here
}
```

[PR #25](https://github.com/RocketChat/Rocket.Chat.Apps-compiler/pull/25) attempted a related fix in 2021, for multi-level inheritance ([issue #24](https://github.com/RocketChat/Rocket.Chat.Apps-compiler/issues/24)). It worked under `ts-node`, broke after publication, and was [reverted](https://github.com/RocketChat/Rocket.Chat.Apps-compiler/pull/29) "until we have the time to solve it properly." That never happened, `apps-compiler` is still on `0.7.0` with the same bug.

See also: [Installation](Installation), [Configuration](Configuration), [Testing](Testing), [Resources](Resources)
