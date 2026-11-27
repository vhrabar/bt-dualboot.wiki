# How it works

## The problem
Both OSes use the same Bluetooth adapter and the same adapter MAC. Pairing a device in one OS generates new keys for that MAC, so the other OS's saved keys stop working.

## What bt-dualboot does
1. Reads Linux pairing data from `/var/lib/bluetooth` (pairing keys, plus LTK, ERand and EDIV for Bluetooth LE).
2. Finds the mounted Windows partition by looking for `Windows/System32/config/SYSTEM`.
3. Exports `ControlSet001\Services\BTHPORT\Parameters\Keys` from the hive using `reged`.
4. Matches devices by MAC and finds those whose keys differ.
5. Optionally copies the hive to the backup directory.
6. Writes the Linux keys into the hive with `reged`, using flags that keep the hive file the same size.

## What it touches
- Reads: Bluetooth config under `/var/lib/bluetooth`, the Windows `SYSTEM` hive.
- Writes: only Bluetooth key values in the Windows `SYSTEM` hive, plus the optional backup copy. Nothing on the Linux side changes.

## Direction
Linux -> Windows only (currently).

## Further reading
- README: https://github.com/vhrabar/bt-dualboot#dualboot-bluetooth-issue
- Developer notes: `README-dev.md` in the repo
