# Resources

Rocket.Chat's app tooling is spread across several repos and npm packages, and not all of them are current. This list reflects what to use as of 2026-08-11 and needs rechecking over time.

## Follow

* **[RocketChat/Rocket.Chat](https://github.com/RocketChat/Rocket.Chat)**, the main monorepo. `packages/apps-engine` here is the real source for `@rocket.chat/apps-engine` on npm, which is the framework that an app is developed for: `App`, `IHttp`, `IRead`, `IPersistence`, and so on.
* **[RocketChat/Rocket.Chat.Apps-cli](https://github.com/RocketChat/Rocket.Chat.Apps-cli)**, which gives the `rc-apps` command used to package and deploy an app (its compiler, [RocketChat/Rocket.Chat.Apps-compiler](https://github.com/RocketChat/Rocket.Chat.Apps-compiler), is a separate repo it calls internally).
* **[Apps Engine docs](https://developer.rocket.chat/docs/rocketchat-apps-engine)**, the official developer docs, good for concepts, though they don't name specific repos or versions.

## Ignore

* **[RocketChat/Rocket.Chat.Apps-engine](https://github.com/RocketChat/Rocket.Chat.Apps-engine)** is archived and stuck at `v1.46.1` while npm is on `1.65.1`, since its source moved into the monorepo.
* **[RocketChat/Rocket.Chat.Apps-ts-definition](https://github.com/RocketChat/Rocket.Chat.Apps-ts-definition)** is archived and points at the Apps-engine repo above, which is itself stale. The real current source is the monorepo's `packages/apps-engine`.
* **[RocketChat/Rocket.Chat.Demo.App](https://github.com/RocketChat/Rocket.Chat.Demo.App)** hasn't been touched since April 2023 and shows outdated patterns.

It's not something that needs to be referenced, but it's worth noting that `packages/apps` in the monorepo is the private runtime that actually executes apps on the server.

See also: [Installation](Installation), [Configuration](Configuration), [Testing](Testing), [Troubleshooting](Troubleshooting)
