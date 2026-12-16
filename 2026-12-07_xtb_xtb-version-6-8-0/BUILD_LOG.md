# Build log

## Build information

- Item: xtb version 6.8.0
- Date: 2026-12-07
- Hardware class: CPU
- Target environment: Linux x86-64, Python 3.12
- Installation policy: precompiled wheels only
- Execution status: not executed; awaiting automated verification

## Approach

Reviewed the item description, builder brief, build specification, upstream release documentation, Python API documentation, GFN2-xTB method paper, and PyPI distribution information.

Selected an isolated LiCl pair as a minimal molten-salt-inspired example. The notebook performs genuine electronic structure calculations rather than replacing the requested method with an empirical analytical potential.

The demonstration includes:

- One introductory single-point calculation.
- Eleven distance-dependent single-point calculations.
- Five calculations for the analytical and finite-difference force comparison.
- Charge conservation and net force consistency checks.
- Three small figures.
- Two CSV datasets.

The resulting workload consists of seventeen two-atom single-point calculations in total.

## Installation obstacle and resolution

The published xtb Python package version 22.1 does not provide a CPython 3.12 Linux wheel.

Attempting to use that distribution would risk an unsupported source build or installation failure under the required environment.

Instead, selected tblite 0.4.0, a genuine extended tight-binding implementation with a published CPython 3.12 manylinux x86-64 wheel:

https://pypi.org/project/tblite/0.4.0/

The backend supports the required GFN2-xTB single-point energy, gradient, and partial-charge calculations.

NumPy is pinned to 1.26.4, avoiding unnecessary NumPy 2 compatibility risks with the older compiled backend.

All direct requirements are pinned to published PyPI versions. Wheel installation and transitive dependency resolution have not been executed or tested.

## Conservative implementation decisions

- Use the documented low-level tblite Calculator interface.
- Use a neutral, closed-shell, two-atom configuration.
- Generate all coordinates directly in NumPy.
- Explicitly convert coordinates, energies, and gradients between atomic units and standard atomistic simulation units.
- Construct independent calculators for each configuration.
- Restrict requested computational threading to one thread.
- Suppress verbose electronic iteration output.
- Avoid external executables, compilation, and dataset downloads.
- Avoid unnecessary dependencies such as ASE, SciPy, pandas, or machine-learning frameworks.
- Use Python's standard CSV library for numerical export.
- Generate text-based SVG figures rather than binary PNG files.
- Display no more than three inline figures.
- Use relative output paths exclusively.
- Report calculated numerical quantities rather than assuming expected values.

## Failures and fixes

No runtime installation or notebook execution was attempted because execution was unavailable during authoring.

The missing CPython 3.12 wheel for the legacy xtb Python distribution was identified through package metadata review, not an observed installation failure.

The proposed resolution is to use the separately distributed tblite backend.

Potential numerical problems are addressed using finite-value checks, charge conservation, net force conservation, and an independent finite-difference force comparison.

No successful execution, measured runtime, numerical accuracy, or completed verification is claimed.

## Expected generated outputs

- `output/licl_scan.csv`
- `output/force_validation.csv`
- `output/energy_distance.svg`
- `output/force_distance.svg`
- `output/charge_distance.svg`

These files are generated only when the notebook executes. No precomputed results are supplied.

All output files are text-based.

## Scientific limitations

The demonstration exercises the core GFN2-xTB energy and force methodology using tblite, not the actual xtb 6.8.0 executable.

The new O1NumHess algorithm, periodic GFN1/GFN2 integration, additional solvation models, and ONIOM functionality are discussed but not demonstrated.

The chosen LiCl pair is not representative of collective molten-salt behavior. No DFT benchmark, experimental comparison, or machine-learning training is performed.

## Verification procedure

The automated verifier should install the pinned requirements, convert the percent-format Python file into a notebook, and execute it using the Python 3 kernel.

Check that:

- All dependencies install from wheels without compilation.
- The notebook completes without tracebacks.
- All seventeen single-point calculations return finite quantities.
- The introductory charge and net force checks pass.
- The finite-difference comparison reports actual calculated discrepancies.
- Five text-based output files are generated.
- No binary output files or external input datasets are created.
- The executive summary matches the README.
- The notebook remains below the required size limit.

Actual verification status remains pending.
