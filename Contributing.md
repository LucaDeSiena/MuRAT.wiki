# Contributing

MuRAT welcomes contributions — bug reports, documentation improvements, new examples, and new features. This page summarises the process; the full guidelines are in [CONTRIBUTING.md](https://github.com/LucaDeSiena/MuRAT/blob/master/CONTRIBUTING.md) in the repository.

## Reporting a bug

Open an issue at <https://github.com/LucaDeSiena/MuRAT/issues> and include:

1. What you expected and what happened, with the complete MATLAB error message.
2. Your MATLAB release (`version`), OS, and installed toolboxes (`ver`).
3. Your input file (or the relevant section of it).
4. If possible, a minimal SAC dataset that reproduces the problem (link to it rather than attaching large files).

## Requesting a feature

Open an issue describing the scientific use case, the method (with references if published), and expected inputs and outputs. Discuss before implementing to avoid duplicated work.

## Contributing code

1. Fork the repository and create a branch from `master`:
   ```bash
   git checkout -b fix-my-issue
   ```
2. Follow the naming conventions: functions go in `bin/` as `Murat_*.m`, each with a help header (purpose, inputs, outputs).
3. Keep units consistent: event depth in km, station elevation in m.
4. Add or update tests in `Tests/`. Run them locally before opening a PR:
   ```matlab
   results = runtests('Tests');
   assertSuccess(results);
   ```
5. Update `CHANGELOG.md` under the `[Unreleased]` section.
6. Open a pull request against `master` and describe what changed and why.

## Third-party code rules

Before adding any third-party file:
- Confirm the licence permits redistribution with MIT-licensed software. **GPL v2/v3 is incompatible** — do not add GPL code.
- Add the licence file to the component's subfolder in `Utilities_Matlab/`.
- Add a row to `THIRD_PARTY_NOTICES.md`.
- If no licence is stated, add a clarifying notice file (see existing examples).

## Running the CI tests locally

The same tests that run on GitHub Actions can be run locally from MATLAB:

```matlab
cd /path/to/MuRAT
results = runtests('Tests');
table(results)
```

The CI workflow (`.github/workflows/run_test.yml`) runs on MATLAB R2021b with base MATLAB only, so tests that need a toolbox or the sample datasets skip there. Run the suite locally with your toolboxes installed to exercise them.
