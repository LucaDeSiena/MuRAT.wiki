![MuRAT logo](https://github.com/LucaDeSiena/MuRAT/blob/master/img/muratlogo.jpg)

[![test](https://github.com/LucaDeSiena/MuRAT/actions/workflows/run_test.yml/badge.svg?branch=master)](https://github.com/LucaDeSiena/MuRAT/actions/workflows/run_test.yml)
[![GitHub release](https://img.shields.io/github/v/release/LucaDeSiena/MuRAT?include_prereleases)](https://github.com/LucaDeSiena/MuRAT/releases)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.13996751.svg)](https://doi.org/10.5281/zenodo.13996751)
[![Citing Papers](https://img.shields.io/badge/citing_papers-OpenAlex-brightgreen)](https://openalex.org/works?filter=referenced_works:W2059002776|W2345084914&sort=publication_year:desc)
[![MIT License](https://img.shields.io/github/license/LucaDeSiena/MuRAT)](https://github.com/LucaDeSiena/MuRAT/blob/master/LICENSE.md)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2021b%2B-orange)](https://www.mathworks.com/products/matlab.html)

**MuRAT** (Multi-Resolution seismic Attenuation Tomography) is an open-source MATLAB package for 3D seismic attenuation, scattering, and absorption tomography using body and coda waves at multiple frequencies.

---

## What is MuRAT?

Seismic attenuation imaging captures energy loss in the Earth that velocity tomography cannot see. MuRAT measures and maps three complementary attenuation parameters simultaneously:

| Parameter | Physical meaning | Method |
|---|---|---|
| **Peak delay** | Forward scattering from heterogeneities | Ray-traced delay of the energy peak |
| **Qc** (coda quality factor) | Absorption at late lapse times | Diffusive sensitivity kernels |
| **Q** (total quality factor) | Direct-wave attenuation | Coda-normalisation method |

MuRAT works with standard SAC-format seismic data, requires no pre-existing attenuation model, and produces georeferenced 3D output readable by tools such as [GeophysicalModelGenerator.jl](https://github.com/JuliaGeodynamics/GeophysicalModelGenerator.jl) and ParaView.

---

## Who is it for?

MuRAT is designed for seismologists and volcanologists who want to:

- Calibrate seismic datasets for amplitude-based imaging
- Characterise crustal heterogeneity at fault networks, volcanic areas, or regional scale
- Combine scattering and absorption imaging in one reproducible workflow
- Teach attenuation tomography methods with a fully open-access tool

---

## Quick navigation

| I want to… | Go to |
|---|---|
| Install and run a first example | [Getting Started](Getting-Started) |
| Run MuRAT on my own data immediately | [Quick Start](Quick-Start) |
| Understand the theory and workflow | [How it Works](How-it-Works) |
| Build my input file | [Input Files](Input-Files) |
| Understand the output | [Output Files](Output-Files) |
| Interpret test and validation figures | [Testing](Testing) |
| Browse function descriptions | [Code Map](Code-Map) |
| Contribute or report a bug | [Contributing](Contributing) |

---

## What's new in 4.1

- **Damping is relative to the inversion matrix.** A value of 1 weighs model norm and data misfit equally, and the same value acts alike for Qc and Q. Damping values from input files older than 4.1 are not interchangeable — see [Input Files](Input-Files#Inversion).
- **Smoothing for the Tikhonov inversion** as a first-difference (gradient) regulariser.
- **Damping sweeps** (`Murat.input.dampingSweepValues`): process the data once, invert for several damping values.
- **Coda-normalisation corrections**: the coda constant is computed ray by ray from the diffusion model, with the diffusion constant fixed or inverted (`Murat.input.diffusionConstant`).
- **Headless runs** without the file dialog (see [Quick Start](Quick-Start)).
- Many bug fixes — see the [CHANGELOG](https://github.com/LucaDeSiena/MuRAT/blob/master/CHANGELOG.md).

---

## Citing MuRAT

If you use MuRAT, please cite the Zenodo record ([10.5281/zenodo.13996751](https://doi.org/10.5281/zenodo.13996751), which always resolves to the latest version) and the method papers relevant to the technique you use. See [CITATION.cff](https://github.com/LucaDeSiena/MuRAT/blob/master/CITATION.cff) for a machine-readable citation and the [README](https://github.com/LucaDeSiena/MuRAT#citing-murat) for the full reference list.
