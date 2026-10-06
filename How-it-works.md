# How it works

## The chain

PackUpdater registers as a ModLauncher `ITransformationService`. That is deliberate: the
transformation-service phase runs before any mod is constructed and before the game window exists,
which is early enough to hand off to the PackWiz installer and — when there is a display — early
enough that the NeoForge loading screen is still up to display progress.

On launch:

1. Read the configuration. See [Configuration](Configuration).
2. Extract the embedded bootstrap jar to a temp directory.
3. Start a child JVM, unless the platform forbids it.
4. The bootstrap self-updates the PackWiz installer from its GitHub release, then runs it against the
   game directory.

There is a self-update step in the middle because the installer is worth keeping current, and because
the bootstrap is the only thing that can replace a running file. It keeps a copy of its own jar in
memory and restores it if a download fails.

## Components

| File | Role |
| --- | --- |
| `UpdatePlugin` | The `ITransformationService`. Reads config, decides whether to run, delegates. |
| `UpdaterBootstrap` | Starts the updater, chooses an engine, drives the loading screen. |
| `UpdaterConfig` | Key resolution: JVM argument, then config file, then default. |
| `GuiCapability` | Asks a short-lived child JVM whether it can open a window. |
| `GuiProbe` | Builds a real off-screen window and reports the result. |
| `OptionalModFilter` | Rebuilds a pack index without optional mods the pack disables. |
| `InProcessInstaller` | Downloads and verifies a pack without forking. |
| `bootstrap/` | The bootstrap's source, and the script that builds its jar. |

## Progress reporting

When a window is available, PackUpdater reports progress on the NeoForge loading screen by parsing
the installer's output. It recognises two shapes: a leading `(3/259)` counter, and a set of known
phrases such as `Checking local files` or `Finished successfully`.

This is matched by pattern, which has a real consequence: **wording changes upstream silently
degrade the display** without affecting the update itself. If the loading screen stops updating but
the update still works, that is the likely cause.

To make the meter determinate, PackUpdater reflects on `ProgressMeter.steps`, a private field whose
name is not part of any API. If a NeoForge update renames it, the reflection is caught and logged at
debug level and progress reporting silently degrades to the loading screen's own messages. Nothing
breaks.

## Why the bootstrap is source in this repository

It was originally an opaque 100 KB binary committed straight into `src/main/resources`. It is now
readable source under [`bootstrap/`](https://github.com/Jammersmurph/PackUpdater/tree/main/bootstrap),
built by [`bootstrap/build.sh`](https://github.com/Jammersmurph/PackUpdater/blob/main/bootstrap/build.sh).

The code is a decompilation-derived fork of the PackWiz bootstrap, so it is functional rather than
idiomatic. Two things in it were changed for this project, both to do with argument handling:

- the release asset name became a system property rather than a new command-line option, because the
  bootstrap forwards its entire argv to the installer, and the installer's parser only accepts a
  fixed set of `bootstrap-*` options. An invented option reached the installer and was rejected,
  failing every update with `Unrecognized option`.
- `filterArgs` now skips empty arguments, which previously threw on `arg.charAt(0)`.

## Reproducible builds

`bootstrap/build.sh` pins two things that are easy to get wrong:

- `--release 21`. Minecraft 1.21.1 runs on Java 21, which loads class files up to version 65. A jar
  built on a newer local JDK carries a higher version and every forked install dies with
  `UnsupportedClassVersionError`. CI asserts the version on every build.
- `--date`. Without fixed entry timestamps, two builds of identical sources produce different
  archives.

## Notable upstream behaviour

The PackWiz installer's CLI path force-enables every optional mod:

```java
iOptionDetails.setOptionValue(true);
```

Any non-interactive install therefore installs the union of all optional mods. Both of PackUpdater's
fallback paths work around this by rebuilding the index instead. See
[Restricted platforms](Restricted-platforms).

## Credits

The transformation-service approach, the bootstrap-then-installer hand-off, and the loading-screen
progress reporting all originate in [BrassUpdater](https://github.com/Brassworks-smp/BrassUpdater)
by [swzo](https://github.com/salem-5). See [How it works](Home) for the full lineage.