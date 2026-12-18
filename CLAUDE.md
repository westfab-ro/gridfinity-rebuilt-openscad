# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Westfab fork of [kennetek/gridfinity-rebuilt-openscad](https://github.com/kennetek/gridfinity-rebuilt-openscad) (parametric Gridfinity bins and baseplates in OpenSCAD), with Westfab tooling layered on top to batch-generate STLs and render product preview images for listings (eMAG, westfab.ro).

**This repo is the reference for anything Gridfinity-related.** When a question or task involves Gridfinity dimensions, bin/baseplate geometry, or generating custom boxes, answer from and build with this codebase (`src/core/standard.scad` holds the spec constants) rather than from general knowledge or another generator.

## Upstream vs. Westfab code

Everything Westfab-specific lives in **new files**, so `git merge upstream/main` stays conflict-free. Keep it that way: prefer adding scripts or new `.scad` files over editing upstream ones.

Westfab-owned:
- `generate_bins.sh`, `generate_baseplates.sh` — batch STL generation
- `westfab-previews/` — Blender preview render pipeline
- `westfab-instructions.md` — full workflow guide (options tables, layout JSON format, product notes). Read it before changing the generation or render flow, and update it when the flow changes.

Everything else (`*.scad`, `src/`, `tests/`, `docs/`, `mkdocs.yml`, pre-commit config, CI) is upstream.

Remotes: `origin` = `westfab-ro/gridfinity-rebuilt-openscad` (push here), `upstream` = `kennetek/...` (pull only).

## Commands

Run everything from the repo root. `openscad` must be on PATH (override with `OPENSCAD=`); Blender is expected at `/Applications/Blender.app/Contents/MacOS/Blender` (override with `BLENDER=`).

```bash
# Batch STLs: every size in the X/Y range set at the top of each script
./generate_bins.sh          # -> stl/bins/bin_<x>x<y>x<gridz>.stl
./generate_baseplates.sh    # -> stl/baseplates/baseplate_<x>x<y>.stl

# One-off custom part: override customizer variables with -D
openscad -o stl/bins/bin_3x2x6.stl -D gridx=3 -D gridy=2 -D gridz=6 -D include_lip=true gridfinity-rebuilt-bins.scad

# Preview renders (white, gray, black by default; or name colors after the layout)
westfab-previews/render_preview.sh westfab-previews/layouts/WF-GF-4X4.json [color ...]
# -> westfab-previews/output/<layout>_<color>_preview.png

# Upstream lint (what CI runs)
pre-commit run --all-files

# Upstream tests (pytest, run from repo root; pyproject.toml marks the rootdir)
pytest tests/
pytest tests/test_bins.py::TestBinHoles::test_no_holes
```

Things that will trip you up:

- **Batch options are script variables, not flags.** Bin height, lip, scoop, tab style, hole options and the size range are edited at the top of the `generate_*.sh` scripts. The scripts' defaults (no tabs, no scoop, no holes, `gridz=5`) deliberately differ from the customizer defaults in `gridfinity-rebuilt-bins.scad`.
- **`stl/` and `westfab-previews/output/` are gitignored** and regenerated on demand. A pre-commit hook also rejects any `.stl`. Layout JSONs reference STLs by path relative to `stl/`, so generate the STLs before rendering.
- **Root-level `*.json` is gitignored** (`/*.json`) — those are local OpenSCAD customizer presets. The tracked parameter sets used by tests are in `tests/*.json`.
- **Tests only check that OpenSCAD runs without `ERROR:`** and write images into `images/` for manual inspection; they don't assert on geometry. `tests/openscad_runner.py` hard-codes the Windows OpenSCAD path in `OpenScadRunner.__init__`, so they don't run on macOS without pointing `openscad_binary_path` at the local binary.
- The upstream pre-commit config includes `no-commit-to-branch` (blocks commits on `main`) — relevant only if pre-commit hooks are installed locally; Westfab work is committed directly to `main`.
- Upstream recommends an OpenSCAD development snapshot; the stable release can take minutes per bin where snapshots take seconds, which matters for the 25-part batch loops.

## Architecture

### OpenSCAD model

Top-level `.scad` files in the repo root are **customizer entry points** (`gridfinity-rebuilt-bins.scad`, `-baseplate.scad`, `-lite.scad`, `gridfinity-spiral-vase.scad`): a block of parameters with customizer comments, then a short implementation that calls into `src/`. Any top-level variable can be overridden from the CLI with `-D name=value`, which is how the generate scripts drive them. Trailing comments like `//.1` or `// [0:Full,1:Auto,...]` are customizer metadata, not notes — don't remove them.

`src/core/` is the library:

- `standard.scad` — all Gridfinity spec constants (42 mm grid, 7 mm height unit, base/lip/baseplate profiles). It is pulled in with `include` (so constants are visible); every other file is pulled in with `use` (modules/functions only). New constants go here.
- `bin.scad` — the bin API. Bins are a struct-like value, not globals: `new_bin(grid_size, height_mm, ...)` returns a bin, `bin_render(bin) { ... }` builds it and subtracts its children, and `bin_subdivide(bin, [nx, ny])` / `bin_translate(bin, [x, y])` position children inside the infill. Accessors are `bin_get_*`.
- `cutouts.scad` — what goes inside `bin_render`: `cut_compartment_auto` (tab + scoop compartment), `compartment_cutter`, `cut_chamfered_cylinder`. Inside `bin_subdivide`, `cgs()` (from `helpers/grid_element.scad`) gives the current cell's size.
- `base.scad`, `wall.scad`, `tab.scad`, `gridfinity-rebuilt-holes.scad` — base profile, wall + stacking lip, label tabs, and magnet/screw holes. Hole settings travel as one bundle from `bundle_hole_options(...)`.
- `gridfinity-rebuilt-utility.scad` — height conversion (`height(gridz, gridz_define, enable_zsnap)`, `fromGridfinityUnits`).
- `gridfinity-baseplate.scad` — baseplate cutter/profile used by the baseplate entry point.

A custom bin is therefore: build a bin with `new_bin`, then compose cutters inside `bin_render`. The commented examples at the bottom of `gridfinity-rebuilt-bins.scad` show the patterns (fractional compartments, overlapping cutters, per-cell children); `docs/` has the upstream reference for each entry point.

### Preview pipeline

`westfab-previews/render_layout.py` runs inside headless Blender. It reads a layout JSON (one baseplate STL plus bin placements by grid `col`/`row` and footprint `w`/`l`), imports the STLs from `stl/`, auto-rotates and seats each bin into the baseplate sockets, and renders on a white background with a fixed camera, lighting and procedural PLA material. Camera, lights and materials are fixed in the script on purpose so every product image looks the same — change a layout JSON, not the script, unless the intent is to restyle all previews.

Layouts are named after the product SKU (`layouts/WF-GF-4X4.json`). A layout is a product definition: its bin list must match the product's specs in the separate `company-os` vault (`~/workspace/company-os/1_Products/<SKU>.md`), and what happens to renders after this repo (OneDrive masters, JPEG conversion, R2 upload) is documented there in `1_Products/_docs/Product images.md`.
