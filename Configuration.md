# Configuration

## Obtaining the required configuration credentials

* The PhotoDNA credentials can be acquired via https://www.microsoft.com/en-us/photodna/cloudservice.
* To receive the NCMEC credentials for automated report functionality, write an email to espteam@ncmec.org to request the registration form.

## Configuration

As Administrator go to Marketplace > Private Apps and click on `Photo DNA CSEM-scanning`. This will open the App Info page:

![App Info](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/settings.png)

The service will not be active until you enter your API key in the `API Subscription Key` field. This corresponds to the *primary key* received during the PhotoDNA registration.

In `CSEM Quarantine Target Channel` you have to provide the channel name where quarantined messages will move to. Please be sure to have this channel created like shown in the following image:

![targetChannel](https://raw.githubusercontent.com/c4osl/rocketchatcsam/main/doc/privateQuarantineChannel.png)

If the target channel does not exist, or can no longer be found, the flagged image(s) get removed from the message instead.

In `Limit image analysis to specified channels` you may provide a comma-separated list of channels to limit the analysis to. In the depicted setting, only images uploaded in the channel `testchannel` will be subject to investigation by this app.

### When PhotoDNA can't be reached

If the app can't get a usable result from PhotoDNA for an image (network error, unexpected API response, missing credentials), it doesn't treat that as a non-match. The message still goes to the quarantine channel, with a notice on it explaining what failed and why. It's not a confirmed match, just something for a human to check.

## Verifying your API key

Once you've entered your API Subscription Key, an administrator can run `/photodna-test-connection` in any channel to verify the key and connectivity, without uploading an image first. The app sends a small bundled sample image to PhotoDNA and replies (visible only to you) with a success confirmation, or PhotoDNA's actual error (an invalid key, for example). Non-administrators who run the command are told they don't have permission.

See also: [Installation](Installation), [Testing](Testing), [Troubleshooting](Troubleshooting)
