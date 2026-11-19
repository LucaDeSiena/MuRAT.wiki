# Quick Start

This page gets you from a SAC data folder to 3D attenuation maps in the shortest path. Read [Input Files](Input-Files) for full parameter descriptions.

## Prerequisites

- MuRAT installed (see [Getting Started](Getting-Started))
- A folder of instrument-corrected SAC files with populated headers
- A velocity model (use `iasp91.txt` from `velocity_models/` if you have none)

---

## Step 1 — Copy and edit an input file

Copy the closest example input to your working directory:

```matlab
% In MATLAB, from the MuRAT folder:
copyfile('Murat_inputRomania.m', 'Murat_input_MyProject.m')
```

Open `Murat_input_MyProject.m` and set at minimum:

```matlab
%% GENERAL
Murat.input.dataDirectory   = 'path/to/your/sac_folder';
Murat.input.label           = 'MyProject';   % output folder name
Murat.input.workers         = [];            % [] = sequential (safe for first run)

%% WAVEFORM DATA
Murat.input.originTime      = [];            % [] if not in headers
Murat.input.PTime           = 'a';          % SAC header field for P-pick
Murat.input.STime           = [];           % [] if not available
Murat.input.POrS            = 2;            % 2 = P-wave, 3 = S-wave
Murat.input.centralFrequency = [3 6 12 18]; % Hz — adjust to your data

%% GEOMETRY
Murat.input.origin          = [lat_min, lon_min, depth_max_km];
Murat.input.end             = [lat_max, lon_max, depth_min_km];
Murat.input.gridLat         = 10;   % number of nodes
Murat.input.gridLong        = 10;
Murat.input.gridZ           = 5;
Murat.input.availableVelocity = 0;  % 0 = 1D model
Murat.input.namev           = 'iasp91.txt';
```

---

## Step 2 — Check headers

Before the full run, verify your SAC headers:

```matlab
Murat_testAll('path/to/your/sac_folder');
```

Open the generated `DataHeaders.xlsx` and confirm that P-picks, coordinates and depths are populated and in the correct units (depth in km, elevation in m).

---

## Step 3 — Run MuRAT

```matlab
% Open MuRAT.m and run it, then select your input file when prompted
```

Or without the dialog (also for headless or batch runs):

```matlab
inputFile = fullfile(pwd,'Murat_input_MyProject.m'); MuRAT
```

---

## Step 4 — Check the test figures

Open the `MyProject/Tests/` folder. Before examining results, confirm:

1. **`PeakDelay/PD_analysis_*_Hz.png`** — peak delay increases linearly with travel time ✓
2. **`Qc/Qc_analysis_*_Hz.png`** — Qc is roughly constant with ray length ✓
3. **`Q/CN_analysis_*_Hz.png`** — log direct energy, corrected for the coda constant, decreases linearly with travel time ✓

If any of these fail, see [Testing](Testing) for diagnosis.

---

## Step 5 — Set damping and re-run

Damping is relative to the inversion matrix (since MuRAT 4.1): a value of 1 weighs model norm and data misfit equally, values between 0.01 and 1 are a sensible range, and an empty value means 0.1. Two ways to choose it:

- Open `MyProject/Tests/LCurve/L-curve_Qc_*_Hz.fig` and `L-curve_Q_*_Hz.fig` (Tikhonov only) and identify the corner.
- Set `Murat.input.dampingSweepValues = [0.03 0.1 0.3];`. Data are processed once, each value is inverted separately, and results go to `MyProject_damp_0p03/`, `MyProject_damp_0p1/`, …

Update `dampingValueQc` and `dampingValueQ` with the chosen values (one per frequency), set `dampingSweepValues = []`, and re-run with `workers = 8` (or your core count) for the final maps.

---

## Step 6 — Visualise results

Output text files in `MyProject/TXT/` follow the format `[Lon, Lat, Altitude (m), Value, HitFlag]` and can be loaded directly into [GeophysicalModelGenerator.jl](https://github.com/JuliaGeodynamics/GeophysicalModelGenerator.jl) or ParaView. See [Output Files](Output-Files) for the full file list.
