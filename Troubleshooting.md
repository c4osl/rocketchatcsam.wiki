# Troubleshooting

The app generates logs when it screens images. They are reachable from the App Info page:

![logs](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/logs.png)

Setting up a local Rocket.Chat instance for testing and debugging is [very easy with Docker](https://docs.rocket.chat/deploy/deploy-rocket.chat/deploy-with-docker-and-docker-compose). If Docker Desktop's licensing terms are not favorable for your situation, [Rancher Desktop](https://rancherdesktop.io/) is an effective, free alternative.

If you're trying to use `npm` in PowerShell and a package has an @ symbol in the name, be sure to quote the package name, otherwise PowerShell may interpret the @ as the splat operator.

## `rc-apps package`/`deploy` fails with "is not a constructor"

`@rocket.chat/apps-cli@1.14.0` uses a custom TypeScript transpiler, `@rocket.chat/apps-compiler@0.7.0`, which currently has a bug that affects this project. When you run `rc-apps package` or `rc-apps deploy`, it fails with `TypeError: <SomeClass>_1.<SomeClass> is not a constructor` for any class in its own file that's instantiated in the main App class's constructor. The cause is `AppsEngineValidator.compiledRequire()` incorrectly unwrapping modules that have exactly one export, returning the bare class instead of the module's exports object. It only affects that one packaging-time sanity check, not the actual compiled app or how a real Rocket.Chat server runs it. You can work around this by opening `TypescriptCompiler.js` and commenting out line 172.
* Line 172 as of `apps-compiler@0.7.0` (the exact line may differ in other versions): `this.appValidator.checkInheritance(posixClassFile.replace(/\.ts$/, ""), result);`
* Windows, if installed globally: `%AppData%\npm\node_modules\@rocket.chat\apps-cli\node_modules\@rocket.chat\apps-compiler\compiler\TypescriptCompiler.js`
* *nix, if installed globally: `$(npm list -g | head -1)/node_modules/@rocket.chat/apps-cli/node_modules/@rocket.chat/apps-compiler/compiler/TypescriptCompiler.js`
* If run via `npx`, it's cached instead, e.g. `%LocalAppData%\npm-cache\_npx\<hash>\node_modules\@rocket.chat\apps-compiler\compiler\TypescriptCompiler.js` on Windows. Find the exact path with `npx --yes @rocket.chat/apps-cli --version` and checking npm's npx cache directory.

_-J. F. Gaulter 2023-12-31_  
_-BearlyBelievable 2026-08-06 (updated version numbers, line number, and root cause)_

See also: [Installation](Installation), [Configuration](Configuration), [Testing](Testing)
