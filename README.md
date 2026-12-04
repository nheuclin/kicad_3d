# kicad_3d

3D models for the `kicad_lib` footprints. Clone **once per machine**, not into each project:

```sh
git clone https://github.com/nheuclin/kicad_3d.git ~/Desktop/DEV/kicad_3d
```

Then in KiCad › Preferences › Configure Paths add `INSTRUO_3D` = the absolute path of that clone. Footprints reference models as `${INSTRUO_3D}/<file>`.

v0.1 merges the library's old `Instruo/` folder (the models footprints used, previously copied into each KiCad install) and `lib-MODEL/` into one place. Files that were in both were identical.

## Known gaps (v0.1)

These models are referenced by footprints but were never committed to the library, so they show as missing in the 3D view. If you have them in an old KiCad install (`.../SharedSupport/3dmodels/Instruo/`), add them here:

- `1473149-4.step`
- `ABM8-16.000MHZ-D1X-T.stp`
- `AP63205WU-7.stp`
- `AS4C16M32MSA-6BIN.stp`
- `ASFL1-24.000MHZ-EC-T.stp`
- `C_0402_1005Metric.step`
- `C_0603_1608Metric.step`
- `DF40C-60DP.stp`
- `DF40HC_4.0_-60DS-0.4V_51_.step`
- `ESDZL5-1F4.step`
- `IFSC2020DZER4R7N01.stp`
- `IS25LP064A-JBLE.stp`
- `LQM18PN4R7MFRL.stp`
- `M24M01E-FMC6TG.stp`
- `MT41K256M16TW-107_P.step`
- `NX2012SA-32.768K-STD-MUB-1.stp`
- `PCM3060PWR.stp`
- `PJS008U-3000-0.stp`
- `PTS815SJM250SMTR_LFS.stp`
- `R_0402_1005Metric.step`
- `SRP2010-2R2M.stp`
- `STPMIC1APQR.step`
- `TAJA475K016RNJ.stp`
- `TL1105SPF250Q.step`
- `TPS62172DSGR.stp`
- `UFBGA10X10P0_6517625.step`
- `UJ20-C-H-G-SMT-2-P16-TR.stp`
- `USBLC6-2SC6.stp`
- `XL-1010RGBC-WS2812B--3DModel-STEP-510211.STEP`
- `u263-241n-4bqc11-1.stp`
