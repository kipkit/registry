# Kipkit public registry

The registry behind https://apps.kipkit.dev: a static tree (`public/`) that the Kipkit launcher reads. It is the default registry of release builds of the launcher. Served as Cloudflare Workers static assets (no Worker code), like the website.

Layout (written by the Kipkit CLI, never by hand): `public/apps.json` (catalog), `public/apps/{code}.json` (metadata), `public/packages/` (signed `.kip` packages, immutable), `public/i/{code}/` (install pages), `public/kipkit-registry.json`. `public/_headers` sets the cache rules the [registry protocol](https://github.com/kipkit/kipkit/blob/main/docs/specs/registry-protocol.md) asks for.

## Publish an app

From a checkout of [kipkit/kipkit](https://github.com/kipkit/kipkit), once:

```
pnpm kipkit targets add public E:\repos\kipkit-registry\public --url https://apps.kipkit.dev
```

Then, for each app or new version:

```
pnpm kipkit publish <app folder> --to public
cd E:\repos\kipkit-registry
git add -A && git commit -m "feat: publish <app> <version>" && git push
pnpm install   # first time only
pnpm run deploy
```

Add `--unlisted` to keep an app out of `apps.json` (it still installs by code, link or QR). Versions only go up; the app's author key is pinned by the first publish.

Sample apps (sources in [kipkit/kipkit](https://github.com/kipkit/kipkit) under `examples/`) are listed in the catalog and shown on the launcher's first-run screen and in its Library.
