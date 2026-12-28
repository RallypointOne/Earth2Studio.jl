# Changelog

## Unreleased

Initial release.

### Added

- `Earth2Studio.earth2studio` and its submodules (`data`, `models`, `perturbation`, `io`, `run`, `statistics`, `utils`) as `PythonCall.Py` references. Nothing is exported, because `run` and `io` would clash with `Base`.
- CondaPkg environment with Python 3.11–3.13 and `earth2studio[data]` 0.18 or newer. Model extras are opt-in through your own `CondaPkg.toml`.
- Python verifies TLS certificates against the OS trust store (via `truststore`), so remote data sources work without changing Julia's own HTTPS settings.
- Docs: quickstart plus Basics, Forecasting, and Julia packages (DimensionalData and Makie) tutorials.

### Fixed

- Fresh installs: pinned `python-dateutil<3`, which `arraylake` requires, and made the eccodes bindings load the conda `libeccodes`, which fixes a crash when two `libeccodes` versions were loaded into one process.
- Pinned `jasper<4.3`: conda-forge's jasper 4.3.0 renamed its shared library (`libjasper.so.7` to `.so.8`) without changing its version pin, so `import earth2studio` failed in `pygrib` against an `eccodes` built for 4.2.
- macOS: torch now comes from conda-forge (`pytorch`) instead of the pip wheel. Newer torch wheels bundle their own `libomp.dylib`, which aborted with `OMP: Error #15` when loaded next to conda's `llvm-openmp`.
