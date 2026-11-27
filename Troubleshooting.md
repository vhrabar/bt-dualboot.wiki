# Troubleshooting

## `Neither backup option given!`
Cause: `--sync`/`--sync-all` requires an explicit backup decision.

Fix: add `-b [path]` or `-n`.

## `--backup/--no-backup options makes sense only with --sync/--sync-all`
Cause: backup flags were used with `-l` or another non-sync command.

Fix: drop them, or add `--sync`/`--sync-all`.

## Listing or syncing fails, or shows nothing
Cause: `-l`, `--sync` and `--sync-all` need read access to `/var/lib/bluetooth`.

Fix: run them with `sudo`. With `uvx`, make sure root can find it: `sudo env "PATH=$PATH" uvx --from bt-dualboot-sync bt-dualboot -l`.


## No Windows partition found / more than one
Fix: run `bt-dualboot --list-win-mounts`. If it's empty, mount the Windows partition. If there are several, choose one with `--win /mount/point`.

## `The Windows registry ... is read-only`
Cause: the partition is mounted read-only, often because Windows hibernated or Fast Startup is on.

Fix: `sudo mount -o remount,rw /mnt/win/path`. If it stays read-only, boot Windows, disable Fast Startup, and do a full shutdown.

## `Couldn't read the Windows registry` / `Couldn't write the Windows registry`
Cause: `reged` (from `chntpw`) failed. Possible reasons are a missing `chntpw`, a wrong mount point, a damaged hive, or a hibernated partition.

Fix: check `which reged`, confirm the path with `--list-win-mounts`, and re-run with `DEBUG=1` to see the `reged` output.

## `Can't push ...! Not found or already in sync!`
Cause: the device either isn't paired on both OSes or already has the same key on both.

Fix: run `sudo bt-dualboot -l`. Only devices under "Needs sync" can be pushed.

## Device is under "Have to be paired in Windows"
Fix: boot Windows, pair the device, then pair it again in Linux and sync.

## Device is under "Missing pairing key"
Cause: Linux has no pairing key for it, so there's nothing to copy.

Fix: remove and re-pair the device in Linux, then sync again.

## `WARNING: Following devices paired on Linux for multiple BT-adapters`
Cause: the same device is paired against more than one adapter on this machine.

Fix: remove the pairing for the adapter you don't use.

## Sync reported success but the device still asks to pair
- Re-pairing in either OS after the sync invalidates the keys again. Pair once per OS, then sync.
- Try re-running `-l` to confirm the device shows under "Works both in Linux and Windows".
- Report the case in [[Compatibility]] with the adapter and device type.

## Getting more detail
Set `DEBUG=1` to print what's read from and written to the registry:
```console
$ sudo env DEBUG=1 bt-dualboot --sync-all -b --dry-run
```