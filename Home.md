# PackUpdater Wiki

Extended documentation for [PackUpdater](https://github.com/Jammersmurph/PackUpdater), a NeoForge
mod that updates a [PackWiz](https://packwiz.infra.link) modpack before Minecraft starts.
One jar supports both older ModLauncher-based NeoForge and newer NeoForge without
ModLauncher, with no Java agent or launcher arguments.

The current source supports **NeoForge for Minecraft 1.20.1 through 26.3** with
the same jar. [Report compatibility problems on GitHub](https://github.com/Jammersmurph/PackUpdater/issues/new).
Expanded compatibility starts with 1.7.0.
See [Compatibility](Compatibility) before choosing an artifact for a pack.

## Pages

- **[Troubleshooting and recovery](Troubleshooting-and-recovery)** — retry a download, verify or repair files, and recover local edits in 1.8.0

- **[Configuration](Configuration)** — every configuration key, grouped by what you are trying to do
- **[Compatibility](Compatibility)** — supported Minecraft/NeoForge range and single-jar installation
- **[Optional-mod groups](Optional-mod-groups)** — config schema, bulk selection, and authoring examples
- **[Installer and branding](Installer-and-branding)** — standard installer, pack names, artwork, and migration
- **[Restricted platforms](Restricted-platforms)** — Android launchers, headless servers, and the
  install paths that exist for them
- **[How it works](How-it-works)** — architecture, the three install engines, and design notes
- **[Building](Building)** — development setup, project layout, and CI
- **[Changelog](https://github.com/Jammersmurph/PackUpdater/blob/main/CHANGELOG.md)** — detailed release notes

## Quick start

Modpack authors need two files. See the
[README](https://github.com/Jammersmurph/PackUpdater#for-modpack-authors) for that.

Both are attached to the [release assets](https://github.com/Jammersmurph/PackUpdater/releases):

```
mods/packupdater.pw.toml        <- from the release assets
config/packupdater.properties   <- from the release assets, set packupdater.url
```

then `packwiz refresh`. No CI changes are required.

PackUpdater includes the themed update window, pack branding, and grouped optional
mods through its maintained companion installer. Authors can add
`optional-groups.toml` beside the hosted `pack.toml`; the example is attached to
releases alongside the required setup files. See [Optional-mod groups](Optional-mod-groups).

> If your pack is hosted on GitHub, `packupdater.url` must use the `raw.githubusercontent.com` host
> with the branch in the path — a `github.com` blob link returns HTML and the update fails with a
> 404. See [Configuration](Configuration#hosting-the-pack-on-github).

## Credits

PackUpdater is a heavily modified fork of [BrassUpdater](https://github.com/Brassworks-smp/BrassUpdater) by
[swzo](https://github.com/salem-5). See the
[README credits section](https://github.com/Jammersmurph/PackUpdater#credits).
