# FAQ — Operational

## MuRAT crashes immediately with "No input file selected"
You clicked **Cancel** in the file-selection dialog. Re-run `MuRAT.m` and select a valid input `.m` or `.mlx` file when prompted.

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
- Damping is too high — re-examine L-curve figures and reduce the damping parameter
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
- Try a wider range of damping values by editing the regularisation parameter sweep in your input file
- If the problem is underdetermined (many more unknowns than observations), the L-curve will be monotone — reduce the number of grid nodes
- Switch from Tikhonov to `'Iterative'` or `'Hybrid'` inversion method, which can be more stable in this regime

## Figures are created but invisible
MATLAB creates them with `Visible = 'off'`. Open with:
```matlab
openfig('MSH/Results/Qc/Qc_6Hz.fig', 'visible')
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
