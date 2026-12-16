# xtb 6.8.0: Learning GFN2-xTB energies and forces for molten-salt research

## Executive summary

xtb is a semiempirical quantum chemistry package that calculates energies, forces, and electronic properties at substantially lower computational cost than conventional density functional theory. Version 6.8.0 expands tblite integration, including periodic GFN1/GFN2 calculations, and introduces the O1NumHess Hessian algorithm. This CPU-only tutorial uses the independently distributed tblite Python library to perform genuine GFN2-xTB calculations on an isolated lithium chloride pair. We calculate an energy-distance curve, examine atomic charges, and compare analytical forces against finite-difference derivatives. The workflow illustrates how inexpensive quantum calculations could support preliminary configuration screening for molten-salt machine-learning interatomic potentials. It does not execute or benchmark the xtb 6.8.0 executable itself.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`.

Use Python 3.12 on Linux x86-64. To enforce wheel-only installation, use `pip install --only-binary=:all: -r requirements.txt`.

This kit is AI-generated, educational, and unreviewed.

## What you will learn

- How semiempirical extended tight-binding calculations work.
- How to construct atomic configurations without external datasets.
- How to obtain GFN2-xTB energies, analytical forces, and partial atomic charges.
- How to convert electronic structure quantities to eV and Angstrom units.
- How to construct a distance-dependent potential-energy curve.
- How to check analytical forces using finite differences.
- How to assess the usefulness of semiempirical calculations for machine-learning interatomic potentials.

## Computational requirements

- CPU only.
- Python 3.12.
- Linux x86-64.
- No GPU or CUDA.
- No compiler.
- No external model or dataset downloads.
- Fifteen two-atom electronic structure calculations.
- Intended runtime: under ten minutes; actual runtime has not been measured.

## Generated outputs

The following files are created when the notebook executes.

| File | Description |
|---|---|
| `output/licl_scan.csv` | Configuration distances, energies, atomic forces, and partial charges |
| `output/force_validation.csv` | Analytical and finite-difference force comparisons |
| `output/energy_distance.svg` | Relative potential-energy curve |
| `output/force_distance.svg` | Analytical force versus separation |
| `output/charge_distance.svg` | Partial atomic charges versus separation |

Figures are also displayed inline. All exported files are text-based; no PNGs, serialized models, or binary datasets are generated.

## Implementation scope

The tutorial executes genuine GFN2-xTB calculations using tblite 0.4.0, which provides a precompiled CPython 3.12 Linux x86-64 wheel.

It does not execute the standalone xtb 6.8.0 program or reproduce its newly introduced periodic, solvation, ONIOM, or Hessian capabilities.

The isolated LiCl pair is a pedagogical example, not a validated model of bulk molten lithium chloride.

## Verification

The notebook was authored without code execution. Numerical results and figures are generated during notebook execution rather than supplied as fabricated examples.

Execute the notebook from its containing folder using the Python 3 kernel:

`papermill demo.ipynb demo.ipynb -k python3`

## References

- xtb release: https://github.com/grimme-lab/xtb/releases/tag/v6.8.0
- xtb documentation: https://xtb-docs.readthedocs.io/en/latest/
- GFN2-xTB method paper: https://doi.org/10.1021/acs.jctc.8b01176
- tblite documentation: https://tblite.readthedocs.io/en/latest/
- tblite wheel distribution: https://pypi.org/project/tblite/0.4.0/

Upstream xtb license: LGPL-3.0-or-later.
