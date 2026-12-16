# Build log

## Step 0 — Feasibility check

Target environment: Linux x86_64, Python 3.12, CPU only, wheels only.

This assessment was completed before designing the demonstration. It uses repository source inspection, published package metadata, documentation, and implementation reasoning. No installation, import, Python execution, or notebook execution was performed.

### Original ML4DFT package

Inspected the upstream repository README and `pyproject.toml`.

The current upstream metadata declares:

- Distribution name: `egxc`.
- Version: 0.0.1.
- Python requirement: 3.12 or newer.
- JAX dependency: `jax[cuda12]==0.10.1`.
- Build backend: Hatchling.
- Additional dependencies covering molecular electronic structure, neural networks, data loading, plotting, and experiment management.

The upstream repository documents PySCF-backed CPU preprocessing, JAX electronic-structure primitives, differentiable SCF solvers, and SAIL training scripts.

A normal upstream installation would request CUDA dependencies and require a source-build installation. These conflict with the specified CPU-only and wheels-only environment.

A CPU-only installation obtained by bypassing or modifying the upstream dependency declaration might be technically possible. However, this would require resolving and testing the upstream dependency graph and checking for GPU-specific assumptions.

The original package is therefore excluded from the executable requirements. No Git commit is invented or included as an unused installation pin.

This is an installation-constraint decision, not a claim that all ML4DFT algorithms are inherently incompatible with CPUs.

### Package-level feasibility

| Package or component | Version | Installation assessment | Import and execution uncertainty |
|---|---|---|---|
| ML4DFT / egxc | 0.0.1 upstream metadata | Standard installation unsuitable because of CUDA dependency and source build | Not tested; alternative CPU installation may be possible |
| JAX requested by upstream | 0.10.1 with cuda12 extra | Incompatible with the requested CPU-only dependency policy as declared | Not tested; CPU JAX is generally possible, but upstream compatibility is unverified |
| ML4DFT differentiable SCF solver | Upstream 0.0.1 | Requires upstream dependency resolution | CPU execution and imports unverified |
| ML4DFT SAIL training pipeline | Upstream 0.0.1 | Requires upstream dependency resolution | CPU training feasibility unverified |
| PySCF | 2.8.0 | Linux x86_64 manylinux wheel confirmed in PyPI release files | High confidence in CPU RHF support; actual import and calculation untested |
| PyTorch CPU | 2.5.1+cpu | CPython 3.12 Linux x86_64 CPU wheel confirmed in official PyTorch wheel index | High confidence in CPU tensor operations and matrix exponential differentiation; actual import untested |
| NumPy | 1.26.4 | Known release with CPython 3.12 Linux wheels | High confidence; actual import untested |
| SciPy | 1.14.1 | Known release with CPython 3.12 Linux wheels | High confidence; actual import untested |
| h5py | 3.12.1 | Known release with CPython 3.12 Linux wheels | High confidence; actual import untested |
| Matplotlib | 3.9.2 | Known release with CPython 3.12 Linux wheels | High confidence; actual import and plotting untested |
| threadpoolctl | 3.5.0 | Known pure-Python wheel release | High confidence; actual thread limiting untested |
| Papermill | 2.6.0 | Known pure-Python wheel release | High confidence; actual notebook execution untested |
| ipykernel | 6.29.5 | Known pure-Python wheel release | High confidence; actual kernel startup untested |

No package is recorded as successfully installed or imported. Such a claim would require execution evidence.

The requirements pin all explicitly listed dependencies. Transitive dependencies are resolved by pip under the wheels-only restriction; their complete resolution has not been verified.

### Metadata consulted

- https://github.com/ESEberhard/ML4DFT
- https://github.com/ESEberhard/ML4DFT/blob/main/pyproject.toml
- https://arxiv.org/abs/2604.21657
- https://pypi.org/project/pyscf/2.8.0/
- https://pypi.org/project/torch/2.5.1/
- https://download.pytorch.org/whl/cpu/torch/
- https://pyscf.org/user/scf.html
- https://pyscf.org/pyscf_api_docs/pyscf.scf.html

PySCF 2.8.0 provides the release artifact:

`pyscf-2.8.0-py3-none-manylinux_2_17_x86_64.manylinux2014_x86_64.whl`

The official PyTorch CPU index provides:

`torch-2.5.1+cpu-cp312-cp312-linux_x86_64.whl`

The base PyTorch version exists on PyPI. The CPU-specific local version is intentionally obtained from the official PyTorch index to avoid CUDA packages.

## Step 1 — Select the closest feasible implementation

The original method learns an SCF initialization by differentiating through parts of the electronic-structure solver.

The replacement preserves the following scientific workflow:

1. Construct molecular geometries.
2. Generate converged electronic density matrices through real electronic-structure calculations.
3. Learn density-matrix initializations from training geometries.
4. Incorporate a differentiable electronic-structure relaxation operation into training.
5. Run the actual electronic-structure solver using the learned initialization.
6. Compare held-out convergence, energy agreement, and iteration counts.

PySCF is the real electronic-structure package used in the notebook.

PyTorch is the real automatic-differentiation and neural-network package.

The locally implemented components are:

- Geometry-conditioned density initializer.
- Closed-shell density parameterization through orbital rotations.
- Differentiable restricted Hartree–Fock Fock-matrix construction.
- Differentiable commutator-based orbital relaxation.
- Combined density-supervision and relaxation objective.
- Benchmark orchestration and result reporting.

None of these locally implemented components is presented as an imported ML4DFT function.

The differentiable relaxation operation is not the original SAIL solver or a differentiation through PySCF DIIS iterations.

## Step 2 — Study design

Selected four molecular families: LiF, LiH, HF, and H2O.

LiF provides a small ionic-materials example relevant to the target research field. The remaining molecules provide additional electronic environments while maintaining inexpensive closed-shell calculations.

Each family contains six uniformly scaled reference geometries.

- Total: 24 geometries.
- Training: 16 geometries.
- Held out: eight geometries.
- Held-out interpolation scale: 0.98.
- Held-out extrapolation scale: 1.16.

All systems use restricted Hartree–Fock with STO-3G.

Training reference densities are generated before optimization. Held-out reference calculations are generated only after model training and prediction have completed.

Each family has a separate neural network because the atomic-orbital dimensions differ.

This is geometric generalization within fixed compositions, not transferable initialization across arbitrary molecular sizes or compositions.

## Step 3 — Conservative numerical design

Design decisions made to reduce execution and numerical risks:

- Selected mature PySCF and PyTorch releases with available Linux wheels.
- Disabled CUDA visibility and explicitly selected the CPU device.
- Limited numerical libraries and PyTorch to one thread.
- Used double precision for density matrices and training.
- Used small molecules and a minimal basis.
- Avoided differentiating through eigendecompositions.
- Preserved the electron count and closed-shell occupations through orbital rotations.
- Checked density symmetry, electron count, and idempotency before SCF.
- Added training-only numerical validation of the differentiable Fock construction against PySCF.
- Excluded failed or invalid training labels.
- Used bounded training epochs and SCF iteration limits.
- Disabled persistent PySCF checkpoint output.
- Retained failed systems in benchmark rows.
- Recorded exception classes without exposing traceback paths.
- Avoided saving model weights or external datasets.
- Used fresh SCF solvers for baseline and learned initialization.
- Added progress lines throughout reference generation, training, prediction, and benchmarking.

The training objective and relaxation step were selected as conservative educational approximations. Their numerical effectiveness is unknown until execution.

## Step 4 — Expected resource usage

Static engineering estimates, not measured benchmarks:

| Stage | Estimated CPU duration |
|---|---|
| Imports and initialization | 5–60 seconds |
| Training reference SCF calculations | 2–90 seconds |
| Density and integral preparation | 2–60 seconds |
| Fock consistency validation | 2–60 seconds |
| Neural-network training | 5–180 seconds |
| Learned density prediction | 2–60 seconds |
| Held-out reference SCF calculations | 2–60 seconds |
| Learned SCF calculations | 2–120 seconds |
| Reporting and plotting | 2–30 seconds |

The small system sizes and fixed iteration limits are intended to fit the 25-minute CPU budget with no individual cell exceeding 10 minutes.

These runtime limits are not verified. Slow CPU environments, dependency initialization, or unusual numerical behavior could invalidate the estimates.

The notebook uses only three inline figures, each approximately 6 by 4 inches at 100 dpi.

Expected output storage is well below 20 MB. Exact notebook and output sizes remain unmeasured.

## Step 5 — Output and acceptance design

Runtime-generated outputs:

- `output/scf_benchmark.csv`
- `output/held_out_summary.csv`
- `output/training_history.csv`
- `output/scf_iterations.png`
- `output/energy_agreement.png`
- `output/training_loss.png`

The benchmark CSV always retains 24 system rows if notebook execution reaches the reporting stage.

The notebook reports:

- Default and learned SCF convergence.
- Iteration counts for each attempted calculation.
- Total energies and energy differences.
- Learned density validation errors.
- Prediction preparation time.
- SCF execution time.
- Successful, unsuccessful, and energy-inconsistent comparisons.
- Held-out iteration reduction or increase.

The primary iteration comparison is restricted to held-out calculations with successful convergence and energy agreement. The complete held-out convergence success rate is reported separately.

If the learned initializer does not reduce the mean iteration count, the notebook states this explicitly.

If no valid held-out comparisons exist, it reports that acceleration cannot be assessed.

## Known experimental limitations

- Original ML4DFT imports and functions are not exercised.
- The upstream package's alternative CPU installation remains unverified.
- Restricted Hartree–Fock replaces Kohn–Sham DFT.
- The differentiable orbital-relaxation step is an independent approximation.
- Training does not differentiate through the actual PySCF SCF iterations.
- Fixed-family networks do not demonstrate chemical or size transfer.
- Minimal-basis molecular results cannot establish performance in realistic materials.
- No density-only loss ablation is included.
- No projected-default initialization benchmark is included.
- Potential acceleration cannot be attributed solely to solver-aligned learning without those additional controls.
- No repeated wall-time benchmark is included.
- PySCF iteration counts do not account for all Fock-build overhead.
- Dependency resolution, imports, numerical behavior, runtime, and output sizes remain unverified.

## Execution status

Not executed.

No installation attempts were made.

No import attempts were made.

No numerical results, training curves, convergence counts, or speedups were fabricated.

No observed execution failures are available to report. The fallback decision addresses a verified conflict in upstream installation metadata rather than an observed installation failure.

The courier should convert the percent-format source to `demo.ipynb` using the `python3` kernelspec and execute the repository verification workflow.

Acceptance remains pending actual execution.
