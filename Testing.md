# Testing

Unit tests live under `tests/`, mirroring `config/`, `lib/`, and `commands/`. Run them with `npm test`. They mock `IHttp`/`IRead`, so nothing hits the network.

`tests/fixtures/SampleImages` has a set of PhotoDNA sample images from Microsoft for exercising the API.

`tests/integration/photoDnaLiveConnection.test.ts` hits the live PhotoDNA API for real, using one of those sample images, to confirm your key and network access actually work. It's not part of `npm test` since it needs a real key:

```
PHOTODNA_API_KEY="your-real-key-here" npm run integration-test
```

No key set, it skips. Bad key, it fails with PhotoDNA's own error (a 401, for example).

## CI

GitHub Actions runs `npm test` on every push and PR. See the [Actions tab](https://github.com/c4osl/rocketchatcsam/actions). The integration test isn't part of that run since it needs a real key.

See also: [Installation](Installation), [Configuration](Configuration), [Troubleshooting](Troubleshooting), [Resources](Resources)
