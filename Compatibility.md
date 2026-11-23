# Compatibility

PackUpdater is a **single-jar NeoForge modpack updater**, not a separate build for
each Minecraft version. Put the same jar in `mods/` and configure
`config/packupdater.properties`. No `-javaagent` or other JVM arguments are needed.
Forge, Fabric, and Quilt are not supported by this jar.

## Supported versions

The current source supports **NeoForge for Minecraft 1.20.1 through 26.3**,
including the releases between those endpoints. Both generations of mod metadata
allow the corresponding Minecraft and NeoForge versions, and the publication
workflow advertises the stable releases in this range.

If you encounter a compatibility problem, [open a GitHub issue](https://github.com/Jammersmurph/PackUpdater/issues/new)
with the Minecraft version, NeoForge version, Java version, and full launch log.

## Desktop regression checks

The current source has been tested in visible Prism Launcher instances:

| Minecraft | NeoForge | Checks |
|---|---|---|
| 1.20.1 | 47.1.106 | Java 17, updater GUI, optional selection, same-launch addition |
| 1.21 | 21.0.167 | GUI, optional selection, addition/replacement; regression after 1.20.1 changes |
| 1.21.1 | 21.1.216 | Addition, replacement, removal, GUI and optional selection |
| 26.3 | 26.3.0.115 | Updater GUI, optional selection and same-launch addition |

There is **one jar**, not per-version builds. The initial 1.21/1.21.1/26.3 tests
used one identical build; adding Java 17 support for 1.20.1 was followed by a 1.21
regression test with that updated build. No helper mod is needed or bundled.

**Release status:** these changes are on `main`, but are not in the previously
published 1.6.3 jar. Until a new release is tagged, build the current source or use
the `packupdater` artifact from a successful
[main build](https://github.com/Jammersmurph/PackUpdater/actions/workflows/build.yml?query=branch%3Amain).
CI rebuilds the embedded bootstrap from source, so its archive checksum may differ
from the locally tested jar without changing the updater code.

## How one jar supports both loaders

- Older NeoForge uses the existing ModLauncher transformation service.
- NeoForge 1.20.1 uses the original `net.minecraftforge` public loader APIs;
  later releases use the renamed `net.neoforged` namespace. Both `mods.toml` and
  `neoforge.mods.toml` are bundled in the same jar, covering the metadata change
  in earlier NeoForge releases as well.
- Newer NeoForge uses an early, highest-priority mod-file locator that runs before
  the built-in mods-folder scan.
- Both call the same updater engine, use the same config and installer, and share
  a guard against running twice.

Loading-screen progress uses public loader methods and an updater-owned bar.
Updating does not depend on private progress-bar fields.

The game still needs its own required Java version: 1.20.1 was tested on Java 17,
1.21/1.21.1 on Java 21, and 26.3 on Java 25. The updater and its embedded
bootstrap target Java 17 bytecode.

## Scope and limitations

Desktop tests verify a downloaded ordinary mod actually loads in that same
launch—not just that the game accepts the jar. Already-loaded early plugins,
including PackUpdater itself, may need another launch after replacement.

Dedicated servers, Android/restricted launchers, and other operating systems need
separate launch testing. Their existing updater paths remain, but a Prism desktop
test does not verify those environments.

An installer-download HTTP error is separate from loader compatibility. A 1.21
attempt received HTTP 403 from GitHub; repeatable tests then used a local snapshot
of the installer downloaded during the successful 1.21.1 baseline. These local URLs
are testing-only and must not be shipped in a pack.

See the [repository compatibility guide](https://github.com/Jammersmurph/PackUpdater/blob/main/docs/Compatibility.md)
for exact evidence, automated test coverage, and reproduction steps.
