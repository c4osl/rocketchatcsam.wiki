# Installation

## Prerequisites

* Node.js version 22 or newer, required by `@rocket.chat/apps-compiler`, which `npm run package`/`deploy` depend on
* A Rocket.Chat server new enough to satisfy this app's `requiredApiVersion` in `app.json` (currently `^1.19.0`). Packaging and deploying both check this automatically and tell you if your target server is too old.

## Setup

1. Clone this repository
2. run `npm install`

That also pulls in the Rocket.Chat Apps CLI as a project dependency, there's nothing to install globally, and applies two patches to it and to `@rocket.chat/apps-compiler` via `patch-package`. See [Troubleshooting](Troubleshooting) for what those patches fix.

## Method 1: package as .zip

run `npm run package`. The resulting package goes in the `dist` directory in the project folder as a .zip file. Rocket.Chat administrators can upload the .zip as a Private App through the Marketplace interface.

![Getting to the Marketplace](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/marketplace.png)
![Uploading a Private App](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/installPrivateApp.png)

## Method 2: deploy directly to server

Create a file called `.rcappsconfig` that resembles this:
```
{
    "url": "https://server.url",
    "username": "admin_username",
    "password": "admin_password",
    "ignoredFiles": [
        "**/package-lock.json",
        "**/package.json",
        "**/tsconfig.json",
        "**/*.js"
    ]
}
```
Then run `npm run deploy`.

Use this for localhost testing, when frequent small changes need to land on your local RC instance quickly.

See also: [Configuration](Configuration), [Testing](Testing), [Troubleshooting](Troubleshooting), [Resources](Resources)
