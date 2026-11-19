# Getting Started

## Contents
1. [System requirements](#system-requirements)
2. [Installation](#installation)
3. [Run a sample dataset](#run-a-sample-dataset)
4. [Prepare your own data](#prepare-your-own-data)

---

## System requirements

| Requirement | Detail |
|---|---|
| MATLAB | R2021b or higher (tested on R2021b with GitHub Actions) |
| Operating system | macOS, Linux, Windows |
| Required toolboxes | Signal Processing, Curve Fitting, Mapping, Optimization and Global Optimization |
| Recommended toolbox | Parallel Computing (significant speed-up for large datasets) |

MuRAT bundles all additional dependencies in `Utilities_Matlab/` and adds them to the MATLAB path automatically on startup. No manual `addpath` calls are needed.

---

## Installation

### Option 1 — Clone (recommended)

```bash
git clone https://github.com/LucaDeSiena/MuRAT.git
cd MuRAT
```

Work in this local folder. Do not run MuRAT from inside your GitHub Desktop sync folder; keep the cloned repo clean and copy the folder elsewhere for each project.

### Option 2 — Download ZIP

Download the latest release from the [Releases page](https://github.com/LucaDeSiena/MuRAT/releases) and unzip it anywhere on your system.

### Option 3 — MATLAB Online

Click the **Open in MATLAB Online** badge on the repository homepage to run MuRAT directly in a browser without a local installation.

---

## Run a sample dataset

Three complete example datasets are included:

| Dataset | Input file | Area | Notes |
|---|---|---|---|
| Mount St. Helens | `Murat_inputMSH.m` | Cascade Range, USA | 1-component, 3D velocity model |
| Romania | `Murat_inputRomania.m` | Vrancea seismic zone | 3-component, 1D velocity model |
| Toba | `Murat_inputToba.m` | Sumatra supervolcano (863 three-component recordings, 2008) | 3-component, 1D velocity model |

**Steps:**

1. Open MATLAB and change the working directory to the MuRAT folder.
2. Open `MuRAT.m`.
3. Run the file. A dialog will ask you to select an input file — choose one of the three examples above.
4. MuRAT will create a results folder (e.g. `MSH/`) in the working directory. If a folder with that name already exists, it is renamed `MSH_old1`, `MSH_old2`, … so earlier results are kept.

To run without the file dialog (headless or batch), define the input file first:

```matlab
inputFile = fullfile(pwd,'Murat_inputToba.m'); MuRAT
```

or from the system command line:

```bash
matlab -batch "inputFile = fullfile(pwd,'Murat_inputToba.m'); MuRAT"
```

Expected runtime: ~4 s (MSH, parallel, 4-core laptop) or ~15 s (MSH, sequential); ~150 s for Toba with all three methods on an 8-core MacBook Air M2.

---

## Prepare your own data

MuRAT requires SAC files corrected for instrument response, stored in a single folder. The following SAC header fields must be populated:

| Field | Content | Unit | Required? |
|---|---|---|---|
| `a` (or your `PTime`) | P-wave pick in waveform reference time | seconds | **Yes** |
| `t0` (or your `STime`) | S-wave pick | seconds | Optional |
| `o` (or your `originTime`) | Origin time | seconds | Optional |
| `evla`, `evlo` | Event latitude, longitude | degrees | **Yes** |
| `evdp` | Event depth | **kilometres** | **Yes** |
| `stla`, `stlo` | Station latitude, longitude | degrees | **Yes** |
| `stel` | Station elevation | **metres** | **Yes** |

> **Note:** depth must be in kilometres and station elevation in metres — these are the most common unit errors.

Use `Murat_testAll.m` (in `Utilities_Matlab/MyUtilities/`) to check all headers before running the full analysis:

```matlab
Murat_testAll('path/to/your/sac_folder');
```

This produces `DataHeaders.xlsx` listing every header field per file, so you can spot missing or incorrectly populated fields before investing time in the full run.
