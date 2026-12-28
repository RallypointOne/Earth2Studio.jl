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
- macOS: `using Earth2Studio` no longer aborts with `OMP: Error #15`. The torch 2.16 wheel bundles its own `libomp.dylib`, which loads next to conda's `llvm-openmp`. Earth2Studio now sets `KMP_DUPLICATE_LIB_OK=TRUE` on macOS so both runtimes can load. LLVM does not support running two OpenMP runtimes in one process.
