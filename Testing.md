# Testing

## Contents
1. [Unit tests (CI)](#unit-tests-ci)
2. [Analysis figures](#analysis-figures)
3. [L-curve and Picard figures](#l-curve-and-picard-figures)
4. [Synthetic tests](#synthetic-tests)

---

## Unit tests (CI)

MuRAT includes a class-based test suite in `Tests/` that runs automatically on every push and pull request via GitHub Actions. Three test classes cover different aspects:

| Class | What it tests |
|---|---|
| `TestRepositoryStructure` | Critical files exist; all `.m` sources parse; no duplicates; no backup files; regression guards on `Murat_testData` and `Murat_testAll` |
| `TestSacIo` | `fget_sac` is on the path; sample SAC headers have the fields MuRAT needs; skips gracefully if sample data is absent |
| `TestParallel` | `parfor` is available and produces correct results; skips if Parallel Computing Toolbox is absent |

Run locally from the repository root:

```matlab
results = runtests('Tests');
assertSuccess(results);
```

The CI badge on the repository homepage shows the current status of the master branch.

---

## Analysis figures

After each run, MuRAT writes analysis figures to `<Label>/Tests/`. These are the primary quality-control tool — examine them before trusting any inversion result.

### Peak-delay analysis (`PD_Analysis_*Hz.tif`)

Peak delay should increase linearly with travel time. The figure plots peak delay versus travel time with a fitted line.

![Peak-delay analysis](https://github.com/LucaDeSiena/MuRAT/blob/master/img/PD_analysis_MSH.png)

**Pass:** data scatter around a positive-slope line with moderate variance.
**Fail (action):**
- No trend → check that P-picks are correct and that `minimumPeakDelay` / `maximumPeakDelay` are appropriate for your frequency band.
- Outlier cloud → tighten `stDevPD` to exclude anomalous measurements.

### Coda attenuation analysis (`Qc_Analysis_*Hz.tif`)

Qc should be approximately constant with travel time or ray length. This confirms the wavefield is diffuse in the coda window.

![Coda attenuation analysis](https://github.com/LucaDeSiena/MuRAT/blob/master/img/Qc_analysis_6_Hz.png)

**Pass:** Qc values scatter around a horizontal line.
**Fail (action):**
- Strong positive or negative trend → the coda window is contaminated by coherent phases. Try the `'Travel'` or `'Peak'` lapse-time method, or increase `startLapseTime`.

### Coda-normalisation analysis (`CN_Analysis_*Hz.tif`)

The normalised log direct-wave energy, corrected for the coda constant of each ray, should decrease linearly with travel time. The figure shows the corrected data (black circles) overlaid on the line −t·Q⁻¹ given by the average Q (red line).

![Coda-normalisation analysis](https://github.com/LucaDeSiena/MuRAT/blob/master/img/CN_analysis_MSH.png)

**Pass:** data cluster around the red line.
**Fail (action):**
- Data above the trend → reduce `tresholdNoise` to discard low-SNR waveforms.
- Data scattered with no trend → check that `bodyWindow` is not too large (picks up multiple phases).

### Declustering (`Clustering.tif`)

Shows all rays (black) against selected rays after declustering (red). Verify that the selected rays cover the study area and that the decluster factor is not discarding too much data.

---

## L-curve and Picard figures

Located in `<Label>/Tests/LCurve/`. These guide the choice of damping and smoothing parameters for the Qc and Q inversions.

![L-curve example](https://github.com/LucaDeSiena/MuRAT/blob/master/img/L-curve_Qc_3_Hz.png)

The L-curve plots the solution norm (x-axis) against the residual norm (y-axis) for a range of regularisation parameters. Select the damping at the **corner** — the point of maximum curvature — which balances data fit against model roughness.

The Picard condition plot (generated alongside the L-curve) shows singular value decay against the data coefficients. A good inversion has data coefficients that decay faster than singular values down to some noise level.

**Practical rule:** if fewer than half the singular values satisfy the Picard condition, the problem is severely underdetermined — reduce the number of grid nodes or add more data.

---

## Synthetic tests

### Checkerboard test

Located in `<Label>/Checkerboard/`. MuRAT generates a 3D checkerboard pattern with `Murat_checkerboard3D`, runs it through the same inversion pipeline, and saves the input–output comparison.

![Checkerboard example](https://github.com/LucaDeSiena/MuRAT/blob/master/img/Q-Checkerboard_18_Hz_H.png)

A well-resolved inversion should recover the alternating pattern in high-ray-coverage regions. The checkerboard half-wavelength is set by `Murat.input.checkerboardSize` (typically 2–4 × node spacing).

### Spike test

Located in `<Label>/Spike/`. A single anomaly is placed at a user-specified grid node (`Murat.input.spike_o`, `spike_e`) and recovered. The spike test is more sensitive than the checkerboard to smearing: a recovered anomaly wider than the input spike indicates spatial averaging.

Use both tests together:
- Checkerboard → reveals the overall spatial resolution across the model volume.
- Spike → reveals the point-spread function at a specific location of interest.
