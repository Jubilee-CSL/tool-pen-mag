# Pen Machine Agency

A [science-jubilee](https://github.com/machineagency/science-jubilee) tool plugin
for the `tool_pen_maag` tool.

## Origin & credits

This plugin packages the **Passive Pen Tool** originally designed by
[Poofjunior](https://github.com/Poofjunior) as part of the Machine Agency's
Jubilee project.

- Original hardware & documentation: <https://jubilee3d.com/index.php?title=Passive_Pen_Tool>
- Original source in the mother Jubilee repo:
  [`machineagency/jubilee/tools/jubilee_tools/tools/passive_pen_tool`](https://github.com/machineagency/jubilee/tree/main/tools/jubilee_tools/tools/passive_pen_tool)
- Initial commit:
  [`1b494b0`](https://github.com/machineagency/jubilee/commit/1b494b025e7d625bbd5bdda35f135f7a4f22eba5)
  by [Poofjunior](https://github.com/Poofjunior)
  ([full commit history](https://github.com/machineagency/jubilee/commits?author=Poofjunior))

This repo re-packages the original design as a standalone `science-jubilee`
plugin so it can be discovered and used via entry points, without forking the
core.

## Install

```bash
pip install git+https://github.com/<owner>/tool-pen-maag
```

After installation, `ToolChanger` discovers `PenMaag` automatically � no changes
to the science-jubilee source are needed.

## Duet firmware setup (once per machine)

Fill in the parking-post coordinates in the `.g.template` files under `templates/`,
then upload `tpre{N}.g`, `tpost{N}.g`, and `tfree{N}.g` to `0:/sys/` on the Duet.

## Usage

### Draw an exported deck with `pen_maag_draw`

Installing this package registers the `pen_maag_draw` console command in the
active Python environment. Its entry point is declared in `pyproject.toml` and
implemented in `src/tool_pen_maag/scripts/draw_deck.py`.

1. In `science-jubilee-interface`, click **SAUVEGARDER** to export the layout.
   The drawing file is
   `experiment_deck/<experiment-folder>/plan_jubilee.gcode` inside the interface
   repository. It outlines the labware rectangles, not individual wells or the
   deck perimeter.
2. Prepare your existing `.env.hardware` with the machine configuration. Set
   `JUBILEE_EXPERIMENT_DIR` to the exact exported experiment folder for predictable
   selection. Relative paths are resolved against the environment file's folder.
3. After the safety checks below, run:

```text
pen_maag_draw
```

The command creates a `MachineSession`, finds the G-code in
`session.experiment_dir`, detects the `PenMaag` tool slot, picks up the pen,
executes the file, and parks the tool. Firmware must identify the pen with the
tool name `tool_pen_maag` so the plugin can be discovered.

#### Options

| Option | Default | Purpose |
| --- | --- | --- |
| `--env PATH` | `.env.hardware` | Environment file passed to `MachineSession.from_env()`. |
| `--tool N` | Auto-detect | Firmware tool index; choose explicitly when several pen slots exist. |
| `--gcode NAME` | `plan_jubilee.gcode` | G-code filename inside the selected experiment folder. |

```text
pen_maag_draw --help
pen_maag_draw --env .env.hardware --tool 1
pen_maag_draw --gcode mark_slots.gcode
```

#### Automatic experiment selection

In the current core, if `JUBILEE_EXPERIMENT_DIR` is unset,
`MachineSession.from_env()` calls `latest_experiment_dir()`. It discovers the
interface's export root through installed `jubilee.paths` entry points and
selects the first directory in reverse alphabetical order.

This is **not a most-recent-save lookup**: same-day experiment names and numeric
suffixes can select an unexpected folder. The lookup does not verify that the
folder contains the drawing file, and it runs only when the session is created.
Save the layout first; use an explicit `JUBILEE_EXPERIMENT_DIR` for hardware
drawing. Older core versions may require this variable rather than providing
the automatic fallback.

#### Core API for your own workflow

G-code execution already belongs to the core:

```python
session.free_navigator.run_gcode_file(gcode_path)
```

`FreeNavigator.run_gcode_file()` is defined in the core's
`science_jubilee/navigation/free_navigation.py`. It uploads the file and runs a
Duet macro when the transport supports uploading; otherwise it sends the file
line by line. Normal recording-wrapped sessions currently use the latter path.
This API does not pick up the pen or home the machine. Reuse the command's
pickup → execute → park sequence rather than converting the exported JSON again.

#### Before drawing on hardware

- Home the machine and check that the drawing surface and travel paths are clear.
  The command does not home or collision-check the G-code path.
- Calibrate the pen-tip offset and surface height. Interface exports default to
  `Z10` for travel and `Z0` for drawing; these are not automatically calibrated.
- Exported XY coordinates are already machine millimetres. Verify the origin,
  active coordinate system, and bounds; do not apply another canvas conversion.
- Configure and validate the toolchange macros described above.
- Set `JUBILEE_TRANSPORT=hardware` and `JUBILEE_ADDRESS` in your environment file.
  The current hardware session also requires `JUBILEE_CAMERA_ADDRESS` and
  `JUBILEE_NEOPIXEL_ADDRESS`, even for pen-only drawing. Without hardware transport
  selected, the session defaults to mock mode.
- The current script does not check pickup/parking return values or guarantee
  cleanup after an execution error; do not treat it as a fault-safe procedure.

## Hardware

<!-- TODO: add BOM, STL links, assembly notes -->
