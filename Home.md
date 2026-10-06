# PackUpdater Wiki

Extended documentation for [PackUpdater](https://github.com/Jammersmurph/PackUpdater), a NeoForge
mod that updates a [PackWiz](https://packwiz.infra.link) modpack before Minecraft starts.

## Pages

- **[Configuration](Configuration)** — every configuration key, grouped by what you are trying to do
- **[Restricted platforms](Restricted-platforms)** — Android launchers, headless servers, and the
  install paths that exist for them
- **[How it works](How-it-works)** — architecture, the three install engines, and design notes
- **[Building](Building)** — development setup, project layout, and CI

## Quick start

Modpack authors need two files. See the
[README](https://github.com/Jammersmurph/PackUpdater#for-modpack-authors) for that.

Both are attached to the [release assets](https://github.com/Jammersmurph/PackUpdater/releases):

```
mods/packupdater.pw.toml        <- from the release assets
config/packupdater.properties   <- from the release assets, set packupdater.url
```

then `packwiz refresh`. No CI changes are required.

> If your pack is hosted on GitHub, `packupdater.url` must use the `raw.githubusercontent.com` host
> with the branch in the path — a `github.com` blob link returns HTML and the update fails with a
> 404. See [Configuration](Configuration#hosting-the-pack-on-github).

## Credits

PackUpdater is a fork of [BrassUpdater](https://github.com/Brassworks-smp/BrassUpdater) by
[swzo](https://github.com/salem-5). See the
[README credits section](https://github.com/Jammersmurph/PackUpdater#credits).