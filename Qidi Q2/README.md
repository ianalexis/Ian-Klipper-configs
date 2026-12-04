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
- `custom.cfg`: my own file, with four blocks:
  - `[screws_tilt_adjust]`, for `SCREWS_TILT_CALCULATE`.
  - Host_CPU and toolhead temperature sensors.
  - KAMP adaptive meshing (`KAMP/Adaptive_Meshing.cfg`), with a 5 mm mesh margin and 2 mm fuzz that override Qidi's values in `klipper-macros-qd/KAMP_Settings.cfg`.
  - A copy of Qidi's `M191` that also takes `MIN=`, for OrcaSlicer's minimal chamber temperature (see below).
- `klipper-macros-qd/gcode_macro.cfg`, edited in place because overriding `PRINT_START` from `custom.cfg` would mean copying all of it:
  - The `CUT_FILAMENT_1` before leveling is commented out, so a failed cut (TPU) can't stop the print start. This follows [Qidi's TPU guide](https://wiki.qidi3d.com/en/Q2/tpu-printing-q2). The cuts in `M603` (unload) and `M4032` (leveling calibration from the screen) are unchanged.
  - Its two `M191` calls pass `MIN={params.CHAMBER_MIN_TEMP|default(0)}`.

Every other file is Qidi's. That includes the `KAMP/` folder, which Qidi ships but does not load. The printer writes `MCU_ID.cfg`, `saved_variables.cfg` and the SAVE_CONFIG block at the end of `printer.cfg` (input shaper results, last KAMP mesh).

## OrcaSlicer minimal chamber temperature

A filament's chamber temperature in OrcaSlicer has a Target and a Minimal. With the Minimal set, the print starts once the chamber reaches it, and the chamber keeps heating to the Target during the print. OrcaSlicer only passes the value to the start G-code, so the printer profile's Machine start G-code must hand it to `PRINT_START`:

```gcode
PRINT_START BED=[bed_temperature_initial_layer_single] HOTEND=[nozzle_temperature_initial_layer] CHAMBER=[chamber_temperature] CHAMBER_MIN_TEMP=[chamber_minimal_temperature] EXTRUDER=[initial_no_support_extruder]
```

`PRINT_START` sets the heater to the Target with `M141` after homing, and its two `M191` calls then wait only for the Minimal. With the Minimal at 0, or within 2 °C of the Target, `M191` waits as Qidi's does: for the Target minus 2 °C, with the Target capped at 65 °C. Stock Qidi firmware ignores `CHAMBER_MIN_TEMP` and waits for the Target.

## After a firmware update

1. Download the printer's config folder over this folder. Git ignores the `.bak` and `.bkp` files.
2. Read `git diff`:
   - A removed IAN-MOD block means the update dropped one of my changes. Put it back from git, upload the file to the printer, and keep it in the same place.
   - Changes outside IAN-MOD blocks are Qidi's. Check whether they touch something `custom.cfg` overrides: `[screws_tilt_adjust]`, the two temperature sensors, `BED_MESH_CALIBRATE`, `_KAMP_Settings` or `M191`. If Qidi changes `M191`, or the way `PRINT_START` heats the chamber, bring the copy in `custom.cfg` up to date.
   - Removed `#*#` lines mean the calibration results were reset. Copy them back, or calibrate again.
3. Restart Klipper. Fluidd should show no warnings and should list the Host_CPU and toolhead sensors.
4. Commit.
