# How it Works

## Contents
1. [Overall workflow](#overall-workflow)
2. [Stage 1 — Checks and setup](#stage-1--checks-and-setup)
3. [Stage 2 — Data processing and forward modelling](#stage-2--data-processing-and-forward-modelling)
4. [Stage 3 — Tomographic inversion](#stage-3--tomographic-inversion)
5. [Stage 4 — Plotting and output](#stage-4--plotting-and-output)
6. [The three attenuation methods](#the-three-attenuation-methods)

---

## Overall workflow

```
MuRAT.m
  │
  ├─ Murat_checks.m        ← validate inputs, build grid, load velocity model
  │
  ├─ Murat_data.m          ← read SAC files, measure attenuation attributes
  │   (or Murat_dataParallelized.m)
  │
  ├─ Murat_inversion.m     ← build kernels/rays, run Tikhonov / FISTA inversions
  │                            run checkerboard and spike tests
  └─ Murat_plot.m          ← generate all figures and save results
```

Each stage saves a `.mat` checkpoint in the `temp/` folder so a crash in a later stage does not require re-running earlier ones.

---

## Stage 1 — Checks and setup

**Entry point:** `Murat_checks.m`

1. Builds the filtered `addpath` list from `Utilities_Matlab/` (excludes `.git`, `.svn`, `private`, hidden folders, and folders with no `.m` files).
2. Validates or creates the output folder tree (`Results/`, `Tests/`, `Checkerboard/`, `Spike/`, `TXT/`, …).
3. Calls `Murat_testData` on every SAC file in the data folder:
   - reads headers with `fget_sac`
   - checks P-pick, event coordinates and station coordinates (mandatory — raises `error`)
   - checks origin time and S-pick (optional — sets `flag`)
   - writes `DataHeaders.xlsx`
4. Loads and interpolates the velocity model onto the inversion grid (`Murat_modv1D` or `Murat_modv3D`).
5. Computes grid geometry in metres using the WGS-84 ellipsoid.

---

## Stage 2 — Data processing and forward modelling

**Entry point:** `Murat_data.m` / `Murat_dataParallelized.m`

For each SAC file:

1. **Load waveform** — `Murat_sisma` reads the file; `Murat_envelope` computes the smoothed energy envelope.
2. **Pick measurements:**
   - `Murat_peakDelay` — finds the delay between P-arrival and the envelope peak.
   - `Murat_Qc` — fits the coda decay in the chosen lapse-time window (linearised or non-linear).
   - `Murat_body` — measures direct-wave and coda energy for coda normalisation.
3. **Ray tracing** — `Murat_tracing` → `Murat_bending` → `Murat_rays` bends rays through the velocity model and computes ray-segment lengths in each grid cell.
4. **Sensitivity kernels** — `Murat_kernels` → `Murat_diffusion` computes 3D diffusive kernels (Paasschens function) for Qc imaging.
5. **Declustering** (optional) — `Murat_declustering` selects the best waveform per sub-cell.

---

## Stage 3 — Tomographic inversion

**Entry point:** `Murat_inversion.m`

For each frequency:

1. **Peak delay** — `Murat_retainPeakDelay` assembles the data vector and ray matrix; the map is produced by a weighted least-squares regionalization.
2. **Qc inversion** — `Murat_inversionQc` → `Murat_tikhonovQc` solves the linear system with Tikhonov regularisation (Regutools) or `Murat_tikhonov_nonneg_fista` (non-negative FISTA).
3. **Q inversion** — `Murat_inversionQ` → `Murat_tikhonovQ` follows the same structure for direct-wave attenuation.
4. **Synthetic tests** — `Murat_checkerboard3D` builds the checkerboard input; `Murat_inputTesting` creates the spike input; both are run through the same inversion pipeline and saved for comparison.

---

## Stage 4 — Plotting and output

**Entry point:** `Murat_plot.m`

- `Murat_imageRays` — ray coverage in 3D.
- `Murat_imageKernels` — kernel coverage per frequency.
- `Murat_imageCheckPeakDelay`, `Murat_imageCheckQc`, `Murat_imageCheckCN` — analysis / QC figures.
- `Murat_image3D`, `Murat_image3D_2panels` — 3D model slices.
- `Murat_imageParameters` — multi-frequency parameter maps.
- `Murat_imageQcFrequency` — Qc vs frequency analysis.
- Text files written to `TXT/` in the format `[Lat, Lon, Altitude_m, Value, HitFlag]`.

---

## The three attenuation methods

### Peak delay (scattering proxy)

The delay between the P-wave arrival and the envelope peak grows with increasing forward scattering. MuRAT measures this delay and maps it via ray-traced sensitivity paths. A linear increase with travel time is the key diagnostic (see [Testing](Testing)).

**Key references:** Takahashi et al. 2007 GJI; De Siena et al. 2016 EPSL.

### Coda attenuation Qc (absorption proxy)

The coda envelope decays as:

```
E(t) ∝ t^(-n) · exp(-ω·t / Qc)
```

MuRAT measures Qc per source–receiver pair using either a linearised log-fit or a non-linear grid search, then inverts the observations using 3D diffusive sensitivity kernels (the Paasschens function). An approximately constant Qc with ray length is the key diagnostic.

**Key references:** De Siena et al. 2016 EPSL; Del Pezzo et al. 2018 Geosciences; Napolitano et al. 2020.

### Direct-wave attenuation Q (total attenuation)

The coda-normalisation method removes source and site effects by dividing direct-wave energy by coda energy measured in the coda window. The coda energy is modelled as diffusive, so each source–receiver pair has a coda constant that depends on the diffusion constant D, the ray length and Qc (`Murat_codaConstant`). After removing it, the normalised log-energy decays linearly with travel time, with slope Q⁻¹. D is either fixed to v/(3 B0 Le⁻¹) or estimated from the data (`Murat.input.diffusionConstant`). MuRAT then inverts the residual data using ray-traced sensitivity.

**Key references:** De Siena et al. 2014 JVGR; De Siena et al. 2017 Scientific Reports.
