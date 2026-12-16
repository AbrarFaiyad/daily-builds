# ML4DFT: Solver-aligned SCF initialization on CPU

## Executive summary

ML4DFT implements Solver-Aligned Initialization Learning (SAIL), which learns initial electronic density matrices or Hamiltonians to accelerate self-consistent field calculations. This CPU-only study investigates 24 molecular geometries, including lithium fluoride and lithium hydride as small models relevant to ionic materials. PySCF performs genuine restricted Hartree–Fock calculations using the STO-3G basis. A PyTorch model learns density-matrix guesses from training geometries using density supervision and a differentiable electronic-structure relaxation step. Held-out calculations compare convergence, iteration counts, and final energies against PySCF's default initialization. Because ML4DFT declares CUDA dependencies, this notebook implements a simplified SAIL-inspired method rather than executing the original package. No acceleration is assumed.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`.

Use Linux x86_64, Python 3.12, and the `python3` Jupyter kernel.

This kit is AI-generated, educational, and unreviewed. Installation and execution have not been verified.

## What the study does

- Generates 24 fixed molecular geometries in code.
- Uses LiF, LiH, HF, and H2O with six geometries per family.
- Performs genuine restricted Hartree–Fock calculations with PySCF.
- Uses the same STO-3G basis and SCF convergence settings throughout.
- Generates 16 training density labels, subject to successful reference convergence and validation.
- Holds out eight geometries before training.
- Learns physically constrained initial density matrices.
- Differentiates through a genuine Hartree–Fock Fock construction and a simplified orbital-relaxation step.
- Attempts both default-initialized and learned-initialized SCF calculations for every system.
- Reports nonconvergence, iteration counts, energy differences, and initialization costs.

## Study design

| Property | Configuration |
|---|---|
| Molecular families | LiF, LiH, HF, H2O |
| Total geometries | 24 |
| Training geometries | 16 |
| Held-out geometries | 8 |
| Electronic-structure method | Restricted Hartree–Fock |
| Basis set | STO-3G |
| Baseline | PySCF default initial guess |
| Learned model | Family-specific neural density initializer |
| Training | 160 epochs per family |
| Training objective | Density supervision and differentiable relaxation |
| SCF iteration limit | 60 |
| Energy convergence tolerance | 1e-9 Hartree |
| Gradient convergence tolerance | 1e-6 |
| Final energy agreement threshold | 1e-7 Hartree |
| Hardware | CPU only |
| Threads | 1 |

Held-out geometries include one interpolation point and one extrapolation point per family.

## Generated outputs

The following files are created during notebook execution. They do not contain precomputed or invented results.

| File | Description |
|---|---|
| `output/scf_benchmark.csv` | Complete 24-system benchmark, including failures |
| `output/held_out_summary.csv` | Held-out convergence and iteration statistics |
| `output/training_history.csv` | Training objective components by epoch |
| `output/scf_iterations.png` | All-system and held-out iteration comparisons |
| `output/energy_agreement.png` | Held-out final energy differences |
| `output/training_loss.png` | Training objectives for each molecular family |

## Interpretation

A successful learned initialization should reduce SCF iterations while preserving convergence and final electronic energy.

The notebook reports whether the learned initializer improves, worsens, or leaves unchanged the average iteration count among valid held-out comparisons.

It separately reports unsuccessful and energy-inconsistent calculations so that conditional performance cannot be mistaken for performance across the complete test set.

Iteration reduction is not equivalent to wall-time acceleration. Initial-guess preparation and electronic-structure costs must also be considered.

## Limitations

The original ML4DFT package is not installed or imported in this notebook.

Source inspection of the upstream `pyproject.toml` identifies the package as `egxc`, version 0.0.1, with an explicit `jax[cuda12]==0.10.1` dependency. Its declared installation conflicts with the CPU-only requirement. A source installation also requires a build step, conflicting with the wheels-only constraint.

A modified CPU-only installation might be feasible, but this has not been tested.

The source paper's contribution is solver-aligned training of SCF initial guesses. This notebook independently implements a simplified version of that principle:

- PySCF supplies the real Hartree–Fock calculations and molecular integrals.
- PyTorch supplies automatic differentiation and neural-network training.
- A locally implemented orbital-relaxation step replaces the original differentiable SCF solver.
- The combined training objective is educational and is not the published SAIL objective.
- No original ML4DFT model weights, source modules, datasets, or training scripts are executed.

Other limitations include the minimal basis, small closed-shell molecules, family-specific models, absence of a density-only training ablation, absence of a projected-default initialization benchmark, and lack of periodic or transition-metal systems.

The selected systems are small electronic-structure examples relevant to ionic materials, not simulations of realistic molten salts or interfaces.

No speedup, convergence rate, numerical result, or runtime is claimed before execution.

## Source

Eberhard, E. S., Kotsev, V., Güthle, T., and Günnemann, S. (2026). Transferable SCF-Acceleration through Solver-Aligned Initialization Learning. NeurIPS 2026.

- Paper: https://arxiv.org/abs/2604.21657
- Conference record: https://openreview.net/forum?id=Xjaap3pzlS
- Reference implementation: https://github.com/ESEberhard/ML4DFT
- Package license: MIT.
