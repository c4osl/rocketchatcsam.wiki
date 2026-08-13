# Installation

## Prerequisites

* Node.js version 22 or newer, required by `@rocket.chat/apps-compiler`, which `npm run package`/`deploy` depend on
* A Rocket.Chat server new enough to satisfy this app's `requiredApiVersion` in `app/app.json` (currently `^1.19.0`). Packaging and deploying both check this automatically and tell you if your target server is too old.
* A PhotoDNA Cloud Service license and API key, from [Microsoft's application page](https://myphotodna.microsoftmoderator.com/Profile). Qualified organizations only, subject to Microsoft's own vetting.
* A separate SDK from Microsoft is required for hash-based matching.

## Method 1: install from the Marketplace

As an Administrator, go to Marketplace, search for `PhotoDNA Scanning App`, and install it directly. No cloning, no compiling.

![Getting to the Marketplace](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/marketplace.png)

Community (free) workspaces can enable up to [5 Marketplace apps at once](https://docs.rocket.chat/docs/rocketchat-marketplace).

Once installed and configured, run `/photodna-test-connection` in any channel to verify your API key and connectivity, see [Configuration](Configuration).

## Method 2: install manually

[Private App uploads](https://docs.rocket.chat/docs/rocketchat-private-apps) are restricted to Starter and premium plans as of Rocket.Chat 7.0, Community workspaces can't use this method at all. For Starter/premium-plan workspaces that want a specific version, or don't want the published Marketplace one, download the latest `.zip` from the [Releases page](https://github.com/c4osl/rocketchatcsam/releases), or build your own:

1. Clone this repository
2. run `npm install`. This pulls in the Rocket.Chat Apps CLI as a project dependency and applies a patch to it via `patch-package`. See [Contributing](Contributing) for what it fixes.
3. run `npm run package`. The resulting package goes in `app/dist` as a .zip file.

Before installing, you can confirm your PhotoDNA API key and network access work, using one of the project's own bundled sample images:

```
PHOTODNA_API_KEY="your-real-key-here" npm run integration-test
```

No key set, it skips. Bad key, it fails with PhotoDNA's own error (a 401, for example).

Either way, upload the .zip as a Private App:

![Uploading a Private App](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/installPrivateApp.png)

## Method 3: deploy directly to a server

run `npm run deploy -- --url https://server.url --username admin_username --password admin_password`, filling in your own server's details.

Use this for localhost testing, when frequent small changes need to land on your local RC instance quickly.

See also: [Configuration](Configuration), [Troubleshooting](Troubleshooting), [Contributing](Contributing)
