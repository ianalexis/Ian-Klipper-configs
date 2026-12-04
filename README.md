# Ian's Klipper configs

Backups of the Klipper configuration of my 3D printers, copied byte for byte from each printer's config folder.

| Folder | Printer | Stock config |
| --- | --- | --- |
| [Qidi Q2](Qidi%20Q2/) | Qidi Q2 | Qidi firmware 01.01.03.02 |

## How the backups work

- Each folder holds the printer's whole config folder (Fluidd → Configuration), not only the files I changed, so a firmware update can be compared against all of it.
- Every change I make to the manufacturer's config sits between two markers. `grep -rn "IAN-MOD START" .` lists them all.

  ```ini
  # >>> IAN-MOD START: what it does
  ...
  # <<< IAN-MOD END
  ```

- Where I can, my changes live in a `custom.cfg` that `printer.cfg` includes. An update that replaces the stock files then drops only one include line.
- The history adds the stock config first and each change as its own commit after it.
- `.gitattributes` stores files byte for byte, because some printer files use Windows line endings. `.gitignore` skips the `.bak` and `.bkp` copies the printers keep.

Each printer's README lists its changes and how to check them after a firmware update.
