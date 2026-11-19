# Output Files

MuRAT writes all outputs into a folder named after `Murat.input.label` (e.g. `MSH/`). The structure below is created automatically.

## Folder tree

```
MSH/
├── TXT/                   ← georeferenced model text files
├── Results/
│   ├── PeakDelay/         ← Peak-Delay-3D_F_Hz_ maps
│   ├── Qc/                ← Qc-3D_F_Hz maps
│   ├── Q/                 ← Q-3D_F_Hz maps
│   ├── Parameter/         ← empty (not written by the current pipeline)
│   └── Qc_vs_frequency.png
├── Tests/
│   ├── PeakDelay/         ← PD_analysis_F_Hz
│   ├── Qc/                ← Qc_analysis_F_Hz
│   ├── Q/                 ← CN_analysis_F_Hz
│   ├── LCurve/            ← L-curve_Qc_F_Hz, L-curve_Q_F_Hz (+ _Checkerboard_, _Spike_)
│   ├── Clustering/        ← ClusteringQc_F_Hz, ClusteringQ_F_Hz
│   └── DataHeaders.xlsx
├── Rays/                  ← Rays_PeakDelay_F_Hz, Rays_Q_F_Hz
├── Kernels/               ← kernel figures
├── Checkerboard/
│   ├── Qc/                ← Qc-Checkerboard_F_Hz
│   ├── Q/                 ← Q-Checkerboard_F_Hz
│   └── PD/                ← PD-HitMap_F_Hz
├── Spike/
│   ├── Qc/                ← Qc-Spike_F_Hz
│   └── Q/                 ← Q-Spike_F_Hz
├── matfiles/              ← interpolated and raw models per frequency (.mat)
└── Murat.mat              ← full MATLAB structure (all inputs and outputs)
```

`F` is the central frequency, with `_` for the decimal point (e.g. `1_5` for 1.5 Hz). Map figures are saved as a 3D `.fig` plus three `.png` sections (`_H`, `_SN`, `_WE`).

If a folder with the same label exists, it is renamed `MSH_old1`, `MSH_old2`, … before the run. With `Murat.input.dampingSweepValues`, each damping value gets its own folder (`MSH_damp_0p1/`, …) with its own `Murat_damp_0p1.mat`.


---

## DataHeaders.xlsx

Written during the check stage to `<Label>/Tests/DataHeaders.xlsx`. One row per SAC file with columns for every header field MuRAT reads (P-pick, S-pick, origin time, coordinates, elevation). Use this to diagnose missing or erroneous header values before re-running.

---

## Murat.mat

The complete `Murat` structure saved at the end of the run. Contains all inputs, all intermediate measurements, ray matrices, kernel matrices, inversion outputs and synthetic test results. Load it to reproduce any figure or do further analysis:

```matlab
load('MSH/Murat.mat', 'Murat');
```

Files larger than 2 GB are saved with `-v7.3` (HDF5 format); smaller files use the faster `-v7` format.

---

## Figures

All `.fig` files are created with the `Visible = 'off'` option. Open them with:

```matlab
openfig('MSH/Results/Qc/Qc-3D_6_Hz.fig', 'visible')
% or double-click the file and type:
shg
```

`.png` exports are also written alongside every `.fig` for easy inspection without MATLAB.

---

## Visualising in external tools

The `TXT/` files are structured for direct import into [GeophysicalModelGenerator.jl](https://github.com/JuliaGeodynamics/GeophysicalModelGenerator.jl):

```julia
using GeophysicalModelGenerator
data = load_GMG("MSH/TXT/Qc_6_Hz.txt")
```

The resulting structure can be exported to VTK and opened in ParaView for 3D visualisation.
