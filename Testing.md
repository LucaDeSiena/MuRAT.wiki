# Testing

## Contents
1. [Unit tests (CI)](#unit-tests-ci)
2. [Analysis figures](#analysis-figures)
3. [L-curve and Picard figures](#l-curve-and-picard-figures)
4. [Synthetic tests](#synthetic-tests)

---

## Unit tests (CI)

MuRAT includes a class-based test suite in `Tests/` that runs automatically on every push and pull request via GitHub Actions (MATLAB R2021b). Tests that need a toolbox or the sample data skip gracefully when these are absent.

| Class | What it tests |
|---|---|
| `TestRepositoryStructure` | Critical files exist; all `.m` sources parse; no duplicates; no backup files; regression guards on `Murat_testData` and `Murat_testAll` |
| `TestSacIo` | `fget_sac` is on the path; sample SAC headers have the fields MuRAT needs; skips gracefully if sample data is absent |
| `TestParallel` | `parfor` is available and produces correct results; skips if Parallel Computing Toolbox is absent |
| `TestFunctional` | Toolbox-free smoke test of the data-reading pipeline (`fget_sac` → `Murat_test` → `Murat_testData`) on the MSH sample data |
| `TestEnvelope` | `envelopeSmoothTime` reaches `Murat_envelope` in sequential and parallel processing |
| `TestCodaCheck` | Coda-window position for every `lapseTimeMethod`, with zero and non-zero origin time |
| `TestUnfoldXYZ` | `Murat_unfoldXYZ` ordering, including single-node axes |
| `TestInputMethods` | Example input files only use inversion methods the code accepts |
| `TestTikhonovSmoothing` | First-difference smoothing in the Tikhonov inversions of Qc and Q |
| `TestRelativeDamping` | Damping relative to ‖A‖, FISTA warm start and iteration-limit warning |
| `TestHeadlessRun` | `MuRAT.m` with a predefined `inputFile` and the printed regularisation summary |

Run locally from the repository root:

```matlab
results = runtests('Tests');
assertSuccess(results);
```

The CI badge on the repository homepage shows the current status of the master branch.

---

## Analysis figures

After each run, MuRAT writes analysis figures (`.fig` and `.png`) to `<Label>/Tests/`. These are the primary quality-control tool — examine them before trusting any inversion result.

### Peak-delay analysis (`PeakDelay/PD_analysis_*_Hz`)

Peak delay should increase linearly with travel time. The figure plots peak delay versus travel time with a fitted line.

![Peak-delay analysis](https://github.com/LucaDeSiena/MuRAT/blob/master/img/PD_analysis_MSH.png)

**Pass:** data scatter around a positive-slope line with moderate variance.
**Fail (action):**
- No trend → check that P-picks are correct and that `minimumPeakDelay` / `maximumPeakDelay` are appropriate for your frequency band.
- Outlier cloud → tighten `stDevPD` to exclude anomalous measurements.

### Coda attenuation analysis (`Qc/Qc_analysis_*_Hz`)

Qc should be approximately constant with travel time or ray length. This confirms the wavefield is diffuse in the coda window.

![Coda attenuation analysis](https://github.com/LucaDeSiena/MuRAT/blob/master/img/Qc_analysis_6_Hz.png)

**Pass:** Qc values scatter around a horizontal line.
**Fail (action):**
- Strong positive or negative trend → the coda window is contaminated by coherent phases. Try the `'Travel'` or `'Peak'` lapse-time method, or increase `startLapseTime`.

### Coda-normalisation analysis (`Q/CN_analysis_*_Hz`)

The normalised log direct-wave energy, corrected for the coda constant of each ray, should decrease linearly with travel time. The figure shows the corrected data (black circles) overlaid on the line −t·Q⁻¹ given by the average Q (red line).

![Coda-normalisation analysis](https://github.com/LucaDeSiena/MuRAT/blob/master/img/CN_analysis_MSH.png)

**Pass:** data cluster around the red line.
**Fail (action):**
- Data above the trend → reduce `tresholdNoise` to discard low-SNR waveforms.
- Data scattered with no trend → check that `bodyWindow` is not too large (picks up multiple phases).

### Declustering (`Clustering/ClusteringQc_*_Hz`, `ClusteringQ_*_Hz`)

Shows all rays (black) against selected rays after declustering (red). Verify that the selected rays cover the study area and that the decluster factor is not discarding too much data.

---

## L-curve and Picard figures

L-curves are in `<Label>/Tests/LCurve/` (`L-curve_Qc_*_Hz`, `L-curve_Q_*_Hz`, plus separate files for the checkerboard and spike inversions). They are produced only with the `'Tikhonov'` method and show the effect of damping, not smoothing. Damping is relative to ‖A‖ (see [Input Files](Input-Files#Inversion)); `Murat.input.dampingSweepValues` compares several values directly.

![L-curve example](https://github.com/LucaDeSiena/MuRAT/blob/master/img/L-curve_Qc_3_Hz.png)

The L-curve plots the solution norm (x-axis) against the residual norm (y-axis) for a range of regularisation parameters. Select the damping at the **corner** — the point of maximum curvature — which balances data fit against model roughness.

The Picard condition plot (a panel of the Qc analysis figure) shows singular value decay against the data coefficients. A good inversion has data coefficients that decay faster than singular values down to some noise level.

**Practical rule:** if fewer than half the singular values satisfy the Picard condition, the problem is severely underdetermined — reduce the number of grid nodes or add more data.

---

## Synthetic tests

### Checkerboard test

Located in `<Label>/Checkerboard/`. MuRAT generates a 3D checkerboard pattern with `Murat_checkerboard3D`, runs it through the same inversion pipeline, and saves the input–output comparison.

![Checkerboard example](https://github.com/LucaDeSiena/MuRAT/blob/master/img/Q-Checkerboard_18_Hz_H.png)

A well-resolved inversion should recover the alternating pattern in high-ray-coverage regions. The checkerboard half-wavelength is set by `Murat.input.sizeCheck` (typically 2–4 × node spacing).

### Spike test

Located in `<Label>/Spike/`. A single anomaly is placed in a user-specified volume (`Murat.input.spikeLocationOrigin`, `spikeLocationEnd`, value `spikeValue`) and recovered. The spike test is more sensitive than the checkerboard to smearing: a recovered anomaly wider than the input spike indicates spatial averaging.

Use both tests together:
- Checkerboard → reveals the overall spatial resolution across the model volume.
- Spike → reveals the point-spread function at a specific location of interest.
