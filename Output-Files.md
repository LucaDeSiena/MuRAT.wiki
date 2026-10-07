# Output Files

MuRAT writes all outputs into a folder named after `Murat.input.label` (e.g. `MSH/`). The structure below is created automatically.

## Folder tree

```
MSH/
├── TXT/                   ← georeferenced model text files
├── Results/
│   ├── PeakDelay/         ← peak-delay maps (.fig, .tif)
│   ├── Qc/                ← coda-attenuation maps
│   ├── Q/                 ← direct-wave attenuation maps
│   └── Parameter/         ← multi-parameter figures
├── Tests/
│   ├── PeakDelay/         ← PD analysis figures
│   ├── Qc/                ← Qc analysis figures
│   ├── Q/                 ← CN analysis figures
│   ├── LCurve/            ← L-curve and Picard figures
│   └── Clustering/        ← declustering map
├── Rays/                  ← ray coverage figures
├── Kernels/               ← kernel figures
├── Checkerboard/
│   ├── Qc/
│   ├── Q/
│   └── PD/
├── Spike/
│   ├── Qc/
│   └── Q/
└── Murat.mat              ← full MATLAB structure (all inputs and outputs)
```

---

## TXT files

All text files have the same base column structure:

| Column | Content |
|---|---|
| 1 | Latitude (degrees) |
| 2 | Longitude (degrees) |
| 3 | Altitude (metres, positive up) |
| 4 | Mapped parameter value |
| 5 | Hit flag (1 = hit by at least one ray/kernel) |

Files named `*_Checkerboard_*` and `*_Spike_*` have two extra columns:

| Column 6 | Synthetic input value |
| Column 7 | Synthetic recovered value |

**File naming:** `peakdelay_FHz.txt`, `Qc_FHz.txt`, `Q_FHz.txt` where `F` is the central frequency.

---

## DataHeaders.xlsx

Written during the check stage to `Tests/DataHeaders.xlsx`. One row per SAC file with columns for every header field MuRAT reads (P-pick, S-pick, origin time, coordinates, elevation). Use this to diagnose missing or erroneous header values before re-running.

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
openfig('MSH/Results/Qc/Qc_6Hz.fig', 'visible')
% or double-click the file and type:
shg
```

`.tif` exports are also written alongside every `.fig` for easy inspection without MATLAB.

---

## Visualising in external tools

The `TXT/` files are structured for direct import into [GeophysicalModelGenerator.jl](https://github.com/JuliaGeodynamics/GeophysicalModelGenerator.jl):

```julia
using GeophysicalModelGenerator
data = load_GMG("MSH/TXT/Qc_6Hz.txt")
```

The resulting structure can be exported to VTK and opened in ParaView for 3D visualisation.
