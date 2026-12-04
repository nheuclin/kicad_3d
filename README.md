# kicad_3d

3D models for the `kicad_lib` footprints. Clone **once per machine**, not into each project:

```sh
git clone https://github.com/nheuclin/kicad_3d.git ~/Desktop/DEV/kicad_3d
```

Then in KiCad › Preferences › Configure Paths add `INSTRUO_3D` = the absolute path of that clone. Footprints reference models as `${INSTRUO_3D}/<file>`.

v0.1 merges the library's old `Instruo/` folder (the models footprints used, previously copied into each KiCad install) and `lib-MODEL/` into one place. Files that were in both were identical.

## Known gaps

Still missing (referenced by footprints, not found in any library copy in ~/Desktop/DEV on 2026-12-04):
- `DF40C-60DP.stp`
- `u263-241n-4bqc11-1.stp`
