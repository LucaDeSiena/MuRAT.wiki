# FAQ — General

## What does MuRAT stand for?
**Multi-Resolution seismic Attenuation Tomography.** "Multi-resolution" refers to the simultaneous use of ray-traced (high-frequency, short-scale) and diffusion-kernel (long-scale) sensitivity to map different attenuation parameters at complementary scales.

## Do I need a velocity model?
Yes, but not necessarily an elaborate one. If you have no local model, set `Murat.input.availableVelocity = 0` and use the bundled `iasp91.txt` (global 1D model) or `LITHO1.0.nc` (global 1D laterally varying). MuRAT will interpolate either onto your inversion grid. A 3D model (`availableVelocity = 1`) improves ray paths but requires a formatted text file — see `velocity_models/modvMSH.txt` for the expected structure.

## What is the difference between MuRAT3 and MuRAT4?
MuRAT4 is a complete rewrite with:
- Class-based unit tests and continuous integration
- A selective `addpath` that avoids loading hidden or private folders
- Removal of GPL-licensed GIBBON dependencies (replaced by MIT-licensed code)
- Improved SAC header validation with `getFieldValue` (no `eval()`)
- Automatic `.mat` save-format selection based on file size
- Full `CITATION.cff`, `CONTRIBUTING.md`, `CHANGELOG.md` and `THIRD_PARTY_NOTICES.md`

The scientific methods are those of MuRAT3, but MuRAT3 input files do not run unchanged: see the migration table in the [CHANGELOG](https://github.com/LucaDeSiena/MuRAT/blob/master/CHANGELOG.md#migrating-a-30-input-file) and start from a 4.x example input.

## What changed in MuRAT 4.1?
Damping is now relative to the inversion matrix, the Tikhonov inversion supports gradient smoothing, damping sweeps run several damping values on the same processed data, the coda-normalisation method computes the coda constant ray by ray, and MuRAT can run headless. **Damping values from 4.0 input files are not interchangeable** with 4.1 — see [Input Files](Input-Files#Inversion). The full list is in the [CHANGELOG](https://github.com/LucaDeSiena/MuRAT/blob/master/CHANGELOG.md).

## Can I use MuRAT without the Parallel Computing Toolbox?
Yes. Set `Murat.input.workers = []` to run sequentially. Parallel processing is optional — it typically reduces data-processing time by 3–4× on an 8-core machine but is not required for correctness.

## What data formats does MuRAT support?
Only SAC (Seismic Analysis Code) binary format. MuRAT uses a MIT-licensed `fget_sac.m` (MuRAT Authors 2026) in `Utilities_Matlab/MatSAC/`, and `fread_sac` from the F_SAC library (`Utilities_Matlab/F_SAC/`). Convert your data to SAC using ObsPy, SAC, or IRIS tools before using MuRAT.

## Can MuRAT handle ocean-bottom seismometer (OBS) data?
In principle yes, if the SAC headers are correctly populated. Set station elevation to a negative value in metres (depth below sea level). Ray tracing and kernel computation work in 3D, so submarine paths are handled geometrically. Check that your velocity model covers the relevant depth range.

## What are albedo and extinction length?
Albedo (B0) and inverse extinction length (Le⁻¹) are scattering parameters that describe how energy is partitioned between scattering and absorption. They are required inputs for the Paasschens kernel and set the diffusion constant D = v/(3 B0 Le⁻¹) used in the coda-normalisation method. With `Murat.input.diffusionConstant = 'Inverted'`, MuRAT also estimates D from the data and prints it next to this theoretical value. Use published regional values (e.g. from Multiple Lapse-Time Window Analysis — MLTWA) as a starting point. The sensitivity of results to these parameters is discussed in Del Pezzo et al. 2018 (Geosciences).

## How do I cite MuRAT?
Use the Zenodo concept DOI [10.5281/zenodo.13996751](https://doi.org/10.5281/zenodo.13996751) (always the latest version) and the method paper(s) for the technique you used. See [CITATION.cff](https://github.com/LucaDeSiena/MuRAT/blob/master/CITATION.cff) and the full reference list in the [README](https://github.com/LucaDeSiena/MuRAT#citing-murat).
