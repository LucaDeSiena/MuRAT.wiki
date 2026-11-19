# Code Map

All executable functions live in `bin/`. Utility and third-party code lives in `Utilities_Matlab/`. This page maps every function to its role in the pipeline.

## Entry points

| File | Role |
|---|---|
| `MuRAT.m` | Main script — path setup, parallel pool, stage orchestration, checkpointing; runs headless if `inputFile` is defined |
| `Murat_dampingRuns` | Runs inversion and plotting once per value in `dampingSweepValues`, each in its own folder |
| `Murat_inputMSH.m` | Example input — Mount St. Helens |
| `Murat_inputRomania.m` | Example input — Romania |
| `Murat_inputToba.m` | Example input — Toba |

---

## Stage 1 — Checks (`Murat_checks.m`)

| Function | Role |
|---|---|
| `Murat_checks` | Top-level: path filtering, folder creation, data checks, velocity loading |
| `Murat_testData` | Header validation for every SAC file; returns `muratHeader` table and `sacHeader` struct |
| `Murat_testAll` | Stand-alone utility (`Utilities_Matlab/MyUtilities/`) to check headers and write `DataHeaders.xlsx` without a full run |
| `Murat_modv1D` | Interpolate a 1D velocity profile onto the 3D inversion grid |
| `Murat_modv3D` | Interpolate a 3D velocity volume onto the inversion grid |
| `Murat_readLithos1` | Read LITHO1.0 NetCDF velocity model |
| `Murat_rescale` | Regrid a field from one coordinate system to another; fills boundary NaNs |
| `Murat_unfoldXYZ` | Expand (x,y,z) grid vectors to a full point matrix |
| `Murat_DDcoordinates` | Compute degree-to-distance conversion factors for the inversion grid |

---

## Stage 2 — Data processing

| Function | Role |
|---|---|
| `Murat_data` | Sequential loop over SAC files |
| `Murat_dataParallelized` | Parallelised loop (requires Parallel Computing Toolbox) |
| `Murat_sisma` | Load a SAC file and extract header + waveform |
| `Murat_test` | Single-file header reader and quality check |
| `Murat_envelope` | Compute and smooth the energy envelope |
| `Murat_picking` | Extract P/S picks and origin time from SAC header |
| `Murat_originTime` | Resolve origin-time field from header |
| `Murat_components` | Handle 1-, 2- or 3-component data |
| `Murat_peakDelay` | Measure peak-delay from the envelope |
| `Murat_peakDelayCheck` | Quality check on peak-delay measurement |
| `Murat_retainPeakDelay` | Assemble peak-delay data vector for inversion |
| `Murat_Qc` | Measure Qc (linearised or non-linear) |
| `Murat_retainQc` | Assemble Qc data vector for inversion |
| `Murat_codaCheck` | Quality check on coda window |
| `Murat_codaMatrix` | Build coda sensitivity matrix |
| `Murat_body` | Measure direct-wave and coda energy for coda normalisation |
| `Murat_declustering` | Select best waveform per sub-cell |
| `Murat_tracing` | Initialise ray path tracing |
| `Murat_traveling` | Travel time between bent ray points |
| `Murat_velocity` | Velocity at a point by linear interpolation |
| `Murat_veldicity` | Velocity gradient at a point, used in ray bending |
| `Murat_bending` | Iterative ray bending for curved paths |
| `Murat_segments` | Compute ray-segment lengths in each grid cell |
| `Murat_rays` | Assemble full ray matrix for inversion |
| `Murat_location` | Convert geographic to grid coordinates |
| `Murat_kernels` | Compute 3D sensitivity kernels for Qc |
| `Murat_diffusion` | Evaluate the Paasschens diffusive kernel function |
| `Murat_paasschensFunction` | Core Paasschens function implementation |
| `Murat_dataWarning` | Emit warnings for data-quality issues |
| `Murat_selection` | Apply travel-time and SNR cuts to waveform measurements |

---

## Stage 3 — Inversion

| Function | Role |
|---|---|
| `Murat_inversion` | Top-level: assemble matrices, run inversions, run synthetic tests |
| `Murat_inversionQc` | Weight the Qc system, set relative damping, call the chosen solver |
| `Murat_tikhonovQc` | Tikhonov inversion for Qc: L-curve (Regutools) and non-negative solution (FISTA) |
| `Murat_inversionQ` | Assemble the Q system, set relative damping, call the chosen solver |
| `Murat_tikhonovQ` | Tikhonov inversion for Q: L-curve (Regutools) and non-negative solution (FISTA) |
| `Murat_tikhonov_nonneg_fista` | Non-negative Tikhonov solver (FISTA) for Qc and Q, warm-started from the regionalised model |
| `Murat_regulariser` | Damping and first-difference smoothing operators for the FISTA solver |
| `Murat_gradientOperator` | First-difference (gradient) operator of the regular 3D grid |
| `Murat_printRegularisation` | Print ‖A‖ and the absolute damping and smoothing weights |
| `Murat_lsqlinQmean` | Average Q from coda-normalised energies; diffusion constant fixed (`'Theoretical'`) or estimated (`'Inverted'`) |
| `Murat_codaConstant` | Coda constant per ray from the diffusion model |
| `Murat_smoothing` | Model covariance with a correlation length, for the `'Particle'`, `'Annealing'` and `'Global'` methods |
| `Murat_hitmap` | Compute hit-count maps from ray or kernel matrices |
| `Murat_checkerboard3D` | Build 3D checkerboard pattern for synthetic test (MIT-licensed) |
| `Murat_inputTesting` | Create checkerboard and spike synthetic inputs |
| `Murat_fold` / `Murat_unfold` | Reshape 3D arrays to column vectors and back |
| `Murat_cornering` | Check a point is in the grid and find its cell vertices |

---

## Stage 4 — Plotting

| Function | Role |
|---|---|
| `Murat_plot` | Top-level: call all imaging and figure-saving functions |
| `Murat_imageRays` | Ray coverage in 3D |
| `Murat_imageKernels` | Kernel coverage figures |
| `Murat_imageCheckPeakDelay` | Peak-delay analysis figure |
| `Murat_imageCheckQc` | Qc analysis figure |
| `Murat_imageCheckCN` | Coda-normalisation analysis figure |
| `Murat_imageDeclustering` | Declustering map |
| `Murat_imageParametersMaps` | Frequency-slice parameter maps |
| `Murat_image3Dparameters` | 3D parameter image without interpolation |
| `Murat_imageParameters` | Parameter models in space and on a 3D map (not called by the pipeline) |
| `Murat_imageQcFrequency` | Qc vs frequency |
| `Murat_image3D` | 3D model slice figure |
| `Murat_image3D_2panels` | Two-panel 3D comparison (input vs output) |
| `Murat_saveFigures` | Export figure as `.fig` + `.png` sections |
| `Murat_saveFigures_2panels` | Export two-panel figures |
| `Murat_test_vel_models` | Velocity model QC figure |

---

## Utilities

| Function | Location | Role |
|---|---|---|
| `Murat_changeHdr` | `MyUtilities/` | Modify SAC header fields |
| `Murat_plotMore` | `MyUtilities/` | Additional post-processing plots |
| `freq_analysis` | `MyUtilities/` | Frequency-domain analysis helper |
| `hitmap` | `MyUtilities/` | Standalone hit-map utility |
| `SetFDefaults` | `bin/` | Apply standard figure formatting |
| `myfig` | `bin/` | Create a figure with standard properties |
| `saveFigureAsImage` | `bin/` | Save figure to image file |
| `tryIndex` | `bin/` | Safe array indexing helper |
