# FAQ — Operational

## MuRAT crashes immediately with "No input file selected."
You clicked **Cancel** in the file-selection dialog. Re-run `MuRAT.m` and select a valid input `.m` or `.mlx` file when prompted, or define `inputFile` before running it (see [Quick Start](Quick-Start)).

## My damping values from MuRAT 4.0 give very different maps
Since 4.1, damping is relative to the largest singular value ‖A‖ of the inversion matrix. MuRAT prints ‖A‖ for each inversion: divide the old absolute value by it, or start again from the default (empty = 0.1) and the L-curves.

## Warning `MuRAT:fistaMaxIterations`
The Tikhonov solver reached `MaximumIterations` before converging. This is common with damping below about 0.1. Increase `Murat.input.MaximumIterations` or the damping.

## Error: "Missing P value in file: …"
The SAC file listed in the error has a `-12345` P-pick (the SAC missing-value sentinel). Run `Murat_testAll` on your data folder to find all files with missing picks and correct their headers before re-running.

## Error: "Missing event latitude (evla) in file: …"
Same issue for event coordinates. Use `Murat_changeHdr.m` to set the correct value, or re-export the file from your data processing chain with correct metadata.

## The test figures show no linear trend for peak delay / Qc / Q
This usually means:
- Travel-time range is too wide — tighten `mintravel` and `maxtravel`
- Too many noisy waveforms — increase `tresholdNoise`
- Frequency band is wrong for your dataset — check spectrograms and adjust `centralFrequency`
- Data not corrected for instrument response — re-process your SAC files

## The inversion produces a flat (featureless) map
Common causes:
- Damping is too high — re-examine L-curve figures or run a damping sweep (`dampingSweepValues`) and reduce the damping parameter
- Smoothing is too high — with `'Tikhonov'`, reduce `smoothingValueQc` / `smoothingValueQ` or set them to 0
- Too few rays hitting each cell — reduce grid node count or expand `origin`/`end` bounds
- Hit-flag column (column 5 in TXT files) is zero everywhere — check ray coverage figure in `Rays/`

## MATLAB runs out of memory during inversion
- Reduce `kernelTreshold` (lower values use coarser kernel grids and less memory)
- Reduce grid resolution (`gridLat`, `gridLong`, `gridZ`)
- For very large datasets, run with `-v7.3` save format and close all other MATLAB figures

## Parallel run gives different results from sequential run
This can happen due to floating-point non-associativity in parallel reduction. For publication runs, use sequential mode and switch to parallel only to check that results are stable. If results differ substantially, check for race conditions in any shared data structures in your custom code.

## `Murat_testAll` does not find my SAC files
Check that file extensions are lowercase `.sac` — MuRAT's `createsList` searches for `*.sac`. Files named `*.SAC` will be missed. Rename them with:
```bash
# In a Unix shell:
for f in *.SAC; do mv "$f" "${f%.SAC}.sac"; done
```

## The L-curve figure does not show a clear corner
- Compare a few damping values directly with `Murat.input.dampingSweepValues` (e.g. `[0.03 0.1 0.3]`) and inspect the maps and synthetic tests
- If the problem is underdetermined (many more unknowns than observations), the L-curve will be monotone — reduce the number of grid nodes
- Try one of the global optimisation methods (`'Particle'`, `'Annealing'` or `'Global'`), which show a cost function instead of an L-curve

## Figures are created but invisible
MATLAB creates them with `Visible = 'off'`. Open with:
```matlab
openfig('MSH/Results/Qc/Qc-3D_6_Hz.fig', 'visible')
```
Or double-click the `.fig` file in the Current Folder browser, then type `shg` in the command window.

## How do I run only the plotting stage after changing a figure style?
Load the forward checkpoint and call `Murat_plot` directly:
```matlab
load('temp/Murat_inverse.mat', 'Murat');
Murat = Murat_plot(Murat);
```

## How do I add a new frequency to an existing run?
Re-run the full pipeline with the additional frequency included in `centralFrequency`. Checkpointing means the checks stage is fast, but the forward stage needs to re-process all waveforms. There is no partial-frequency restart mechanism in the current version.
