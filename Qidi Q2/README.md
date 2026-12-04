# Qidi Q2

Klipper configuration of my Qidi Q2, copied byte for byte from the printer's config folder (Fluidd → Configuration). Apart from my changes, the files match Qidi's stock config for firmware 01.01.03.02 (stock copy: `stock/01.01.03.02` in [pavver/qidi-q2-klipper-config](https://github.com/pavver/qidi-q2-klipper-config)).

## My changes

Every change I made to Qidi's config sits between these markers, so `grep -rn "IAN-MOD" .` lists them all:

```ini
# >>> IAN-MOD START: what it does
...
# <<< IAN-MOD END
```

They are in three files:

- `printer.cfg`: one block that loads `custom.cfg`. It must stay after `[include klipper-macros-qd/*.cfg]`, so that `custom.cfg` overrides Qidi's sections, and above the SAVE_CONFIG block.
- `custom.cfg`: my own file, with three blocks:
  - `[screws_tilt_adjust]`, for `SCREWS_TILT_CALCULATE`.
  - Host_CPU and toolhead temperature sensors.
  - KAMP adaptive meshing (`KAMP/Adaptive_Meshing.cfg`), with a 5 mm mesh margin and 2 mm fuzz that override Qidi's values in `klipper-macros-qd/KAMP_Settings.cfg`.
- `klipper-macros-qd/gcode_macro.cfg`: in `PRINT_START`, the `CUT_FILAMENT_1` before leveling is commented out, so a failed cut (TPU) can't stop the print start. This follows [Qidi's TPU guide](https://wiki.qidi3d.com/en/Q2/tpu-printing-q2). It is edited in place because overriding it from `custom.cfg` would mean copying Qidi's whole `PRINT_START`. The cuts in `M603` (unload) and `M4032` (leveling calibration from the screen) are unchanged.

Every other file is Qidi's. That includes the `KAMP/` folder, which Qidi ships but does not load. The printer writes `MCU_ID.cfg`, `saved_variables.cfg` and the SAVE_CONFIG block at the end of `printer.cfg` (input shaper results, last KAMP mesh).

## After a firmware update

1. Download the printer's config folder over this folder. Git ignores the `.bak` and `.bkp` files.
2. Read `git diff`:
   - A removed IAN-MOD block means the update dropped one of my changes. Put it back from git, upload the file to the printer, and keep it in the same place.
   - Changes outside IAN-MOD blocks are Qidi's. Check whether they touch something `custom.cfg` overrides: `[screws_tilt_adjust]`, the two temperature sensors, `BED_MESH_CALIBRATE` or `_KAMP_Settings`.
   - Removed `#*#` lines mean the calibration results were reset. Copy them back, or calibrate again.
3. Restart Klipper. Fluidd should show no warnings and should list the Host_CPU and toolhead sensors.
4. Commit.
