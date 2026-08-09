# Installation

## Prerequisites

* Git
* Node.js version 22 or newer (required by `@rocket.chat/apps-compiler`, which `rc-apps package`/`deploy` depend on)
* [Rocket.Chat Apps-Engine CLI](https://developer.rocket.chat/docs/getting-started-with-apps-engine)
* A Rocket.Chat server version 3.8.0 or newer

## Method 1: package as .zip

1. Clone this repository
2. run `npm install`
3. run `rc-apps package`

The resulting package goes in the `dist` directory in the project folder as a .zip file. Rocket.Chat administrators can upload the .zip as a Private App through the Marketplace interface.

![Getting to the Marketplace](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/marketplace.png)
![Uploading a Private App](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/installPrivateApp.png)

## Method 2: deploy directly to server

1. Clone this repository
2. run `npm install`
3. Create a file called `.rcappsconfig` that resembles this:
```
{
    "url": "https://server.url",
    "username": "admin_username",
    "password": "admin_password",
    "ignoredFiles": [
        "**/README.md",
        "**/package-lock.json",
        "**/package.json",
        "**/eslint.config.js",
        "**/tsconfig.json",
        "**/*.js",
        "**/*.js.map",
        "**/*.d.ts",
        "**/*.spec.ts",
        "**/*.test.ts",
        "**/dist/**",
        "**/.*"
    ]
}
```
4. run `rc-apps deploy`

This method is very convenient for localhost testing and debugging, when you are making frequent minor changes and need to deploy them to your local RC instance.

See also: [Configuration](Configuration), [Testing](Testing), [Troubleshooting](Troubleshooting)
