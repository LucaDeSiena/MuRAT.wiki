# History

- **2006–2010** — MuRAT was built by Luca De Siena during his PhD at INGV-Osservatorio Vesuviano (Naples, Italy) using MATLAB, C++, csh, and Fortran.

- **2010–2013** — MuRAT 1.0 was developed while De Siena was a research assistant at Westfälisches Wilhelms-Universität Münster (Germany). It enabled 3D total-attenuation imaging with the coda-normalisation method. Key contributors: Christine Thomas (WWU Münster) and Richard Aster (Colorado State University).

- **2014** — MuRAT 1.0 published in [De Siena et al. 2014, JVGR](https://www.sciencedirect.com/science/article/abs/pii/S0377027314000961) with two sample datasets (Mount St. Helens and Vesuvius).

- **2018** — [MuRAT2D](https://github.com/LucaDeSiena/MuRAT2D) released from the [Volcano Earth Imaging group](https://www.lucadesiena.com) at the University of Aberdeen (UK). Adds 2D peak-delay (scattering) and kernel-based Qc (absorption) imaging. Designed for small datasets with no prior velocity information.

- **2021** — MuRAT 3 released as a multi-frequency, parallelised code for full 3D attenuation, scattering and absorption imaging.

- **2026** — MuRAT 4.0 released. Complete rewrite with:
  - Class-based unit tests and GitHub Actions CI
  - Removal of all GPL-licensed dependencies (GIBBON replaced by MIT code)
  - Improved SAC header validation without `eval()`
  - `CITATION.cff`, `CONTRIBUTING.md`, `CHANGELOG.md`, and `THIRD_PARTY_NOTICES.md`
  - Support for MATLAB Live Script (`.mlx`) input files (R2021b+)
  - MIT-licensed `fget_sac.m` reimplementation replacing unlicensed MatSAC files
  - Back-tested on MATLAB R2020b and R2021b via GitHub Actions
  - Improved parallelisation and checkpoint-based restart
  - New Zenodo DOI: [10.5281/zenodo.23170041](https://doi.org/10.5281/zenodo.23170041)

- **November 2026** — MuRAT 4.1.0 released:
  - Damping relative to the inversion matrix, gradient smoothing for Tikhonov, and damping sweeps
  - Coda-normalisation method with ray-by-ray coda constants and a fixed or inverted diffusion constant
  - Headless runs and many bug fixes (see the [CHANGELOG](https://github.com/LucaDeSiena/MuRAT/blob/master/CHANGELOG.md))
  - All versions: Zenodo concept DOI [10.5281/zenodo.13996751](https://doi.org/10.5281/zenodo.13996751)
  - JOSS paper submitted (2026)

MuRAT 3.0 is archived at: Luca De Siena et al. (2026). LucaDeSiena/MuRAT: Legacy MuRAT3.0 Code (v3.26.01.20). Zenodo. <https://doi.org/10.5281/zenodo.18314469>
