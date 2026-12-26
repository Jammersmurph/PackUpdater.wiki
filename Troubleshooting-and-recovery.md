# Troubleshooting and recovery

These instructions cover PackUpdater 1.8.0 with the [maintained installer](Installer-and-branding)
or the built-in direct engine. An older or custom installer may ignore maintenance
requests and run a normal update instead.

## A download stopped

Read the short explanation first. A file that doesn't match the pack is rejected
before installation. For an interrupted connection, check that you're online.
If the server is busy, wait a few minutes.

- **Try again** checks the pack again and retries the update. You may be asked
  to confirm new optional choices again. A failed download does not apply the
  other staged files.
- **Skip update**, if offered, continues without the update. Servers may require
  the latest pack. **Close** stops the installer attempt; your launcher decides
  whether Minecraft continues.
- **Show details** expands the technical explanation. **Hide details** closes
  it. If the same file keeps failing, contact the pack author with the file name.
  Check technical details for private links or local paths before sharing.

## Verify or repair files

1. Close the game. Open the instance's game directory, the folder containing `mods` and `config`.
2. Create `.packupdater` if needed. Inside it, create a plain text file called
   `request` with **no extension**. On Windows, check that it isn't `request.txt`.
3. Enter just one word: `verify` to see what would change, or `repair` to apply
   the currently hosted pack. Repair may also update the pack. Both need network
   access for hosted pack metadata.
4. Launch normally. Check `.packupdater/last-update.properties`. `replace.count`
   includes new and changed files; `remove.count` lists planned removals.
   Verification leaves managed files and the manifest untouched. A successful
   request removes the request file. Delete it before launch to cancel.

## Find a local edit

When the updater detects an edited file it must replace or remove, it saves a
copy in `.packupdater/local-<id>/` using the original folder layout. The report's
`backup` entry identifies the folder. Compare your saved copy with the new file
before restoring individual settings. These folders are not automatically
pruned. They are not backups of your worlds or the entire instance.

## Recover after an interruption

Close any other installer running on this instance, make sure there's room for
downloads and backup copies, then relaunch. The updater uses a pending journal
to roll back interrupted file replacements. Leave `.packupdater/transaction`
intact. If recovery keeps failing, stop and ask the pack author for help.

## Ask for help

Include the Minecraft, NeoForge and PackUpdater versions, what you clicked, and
`.packupdater/support.properties` if available. This summary has runtime
information and counts, not file names or URLs. Check its timestamp: early
failures may not produce a new report. Nothing is uploaded automatically.
