# Build log: MALA CPU learning kit

Build date: 2026-12-05

## Step 0: Feasibility check

Performed before writing the demonstration using PyPI release information, tagged repository source code, package installation documentation, and dependency metadata.

No package installation, Python import, notebook execution, or runtime benchmark was performed. All compatibility assessments below distinguish source-level evidence from actual execution.

Target environment: Linux x86_64, Python 3.12, CPU only, binary wheels only, no compiler.

| Component | Version | Installation feasibility | Import or execution feasibility | Uncertainty |
|---|---|---|---|---|
| MALA | 1.4.0 | Universal Python wheel confirmed on PyPI | Expected to import as `mala` when required dependencies are present | Moderate: full dependency resolution and imports untested |
| MALA Network | 1.4.0 | Included in MALA wheel | Source confirms PyTorch feed-forward network implementation and CPU configuration | Low to moderate: API inspected, runtime untested |
| MALA Python bispectrum | 1.4.0 | Included in MALA Python source | Source confirms single-element descriptor calculations without LAMMPS | Moderate: numerical correctness, compatibility, and timing untested |
| LAMMPS Python bindings | 2025.7.22.0.0 | Linux x86_64 manylinux wheel confirmed | ML-SNAP enabled by the wheel build's selected CMake preset; shared-library loading remains untested | Moderate: MPI dependencies and MALA interoperability unverified |
| MALA LAMMPS descriptor interface | 1.4.0 | Python interface included in package | Requires working LAMMPS shared library and appropriate descriptor commands and input files | Moderate to high: end-to-end integration untested |
| Quantum ESPRESSO | Not installed | Unavailable under builder constraints | Cannot execute DFT reference calculations | High confidence that this workflow is excluded |
| Quantum ESPRESSO total-energy bindings | Not installed | Not distributed as part of the ordinary MALA PyPI wheel | Requires external installation and compiled components | High confidence that this component is excluded |
| PyTorch CPU | 2.7.1+cpu | CPU-specific Python 3.12 Linux wheel distribution | Standard CPU tensor and optimization APIs expected to work | Low: installation untested |
| NumPy | 2.2.6 | Python 3.12 Linux wheels expected | Meets MALA's NumPy 2 requirement | Low: compatibility with all MALA numerical routines untested |
| SciPy | 1.15.3 | Python 3.12 Linux wheels expected | Required by ASE and MALA descriptor routines | Low |
| ASE | 3.25.0 | Python wheel available for the selected release | Structure generation and periodic geometry APIs expected to work | Low |
| pandas | 2.2.3 | Python 3.12 Linux wheels expected | Compatible with the selected NumPy generation | Low |
| matplotlib | 3.10.3 | Python 3.12 Linux wheels expected | Standard plotting functionality expected to work | Low |
| OpenPMD API | 0.16.1.post1 | CPython 3.12 manylinux x86_64 wheel confirmed | Required dependency; native library loading untested | Moderate |
| Mendeleev | 1.0.0 | Universal Python wheel confirmed | Selected NumPy and pandas versions satisfy inspected dependency constraints | Low to moderate |
| scikit-spatial | 8.1.0 | Universal Python wheel confirmed | Used by MALA's periodic neighborhood implementation | Low to moderate |
| Optuna | 4.3.0 | Python wheel expected | Required by package imports; hyperparameter optimization not exercised | Low |
| TensorBoard | 2.19.0 | Python and supporting binary wheels expected | Required by package imports; logging interface not exercised | Low |
| Meson and Ninja | 1.8.1 and 1.11.1.4 | Binary-compatible distributions expected | Listed MALA dependencies; no compilation invoked | Low |
| Papermill and ipykernel | 2.6.0 and 6.29.5 | Python wheels expected | Required notebook execution infrastructure | Low |

Uncertainty ratings describe confidence based on static evidence rather than observed installation or execution.

### MALA distribution verification

The correct distribution is `materials-learning-algorithms`, not an unrelated distribution named `mala`.

PyPI publishes the following universal wheel:

`materials_learning_algorithms-1.4.0-py3-none-any.whl`

The tagged package source declares Python 3.10.4 or newer and includes PyTorch, NumPy 2, ASE, SciPy, OpenPMD API, Optuna, TensorBoard, Mendeleev, and other supporting dependencies.

Sources:

- https://pypi.org/project/materials-learning-algorithms/1.4.0/
- https://github.com/mala-project/mala/blob/v1.4.0/setup.py
- https://github.com/mala-project/mala/blob/v1.4.0/requirements.txt
- https://github.com/mala-project/mala/blob/v1.4.0/mala/__init__.py

### MALA network verification

Inspected the tagged source implementation of `mala.network.Network`.

The implementation constructs a feed-forward PyTorch network using the central Parameters object.

Verified through source inspection that the selected version exposes:

- `Parameters.network.nn_type`
- `Parameters.network.layer_sizes`
- `Parameters.network.layer_activations`
- `Parameters.network.layer_activations_include_output_layer`
- `Parameters.network.loss_function_type`
- `Network.calculate_loss`
- `Network.do_prediction`

The inspected implementation supports named PyTorch activation functions, including the SiLU and Softplus modules selected for this demonstration.

CPU execution is selected using `Parameters.use_gpu = False`.

The demonstration uses these real package interfaces instead of implementing a replacement under the MALA package name.

Sources:

- https://github.com/mala-project/mala/blob/v1.4.0/mala/network/network.py
- https://github.com/mala-project/mala/blob/v1.4.0/mala/common/parameters.py

### MALA descriptor verification

Inspected the tagged Descriptor and Bispectrum implementations.

The public interface:

`Descriptor.calculate_from_atoms(atoms, grid_dimensions)`

accepts an ASE atomic structure and requested spatial grid.

The package contains an independent native Python bispectrum backend. Setting `Parameters.use_lammps = False` selects this backend without needing the external LAMMPS library.

Important limitations found in the implementation:

- Native Python bispectrum calculation supports one chemical element.
- The backend is intended for small development and educational calculations.
- It is slower than the compiled LAMMPS implementation.
- It does not provide MPI or GPU descriptor acceleration.

The Python backend returns a spatial descriptor array and the calculated point count. Optional coordinate columns are available for checking grid alignment.

Selected aluminum rather than NaCl because the inspected Python implementation explicitly rejects multielement configurations.

Sources:

- https://github.com/mala-project/mala/blob/v1.4.0/mala/descriptors/descriptor.py
- https://github.com/mala-project/mala/blob/v1.4.0/mala/descriptors/bispectrum.py
- https://mala-project.github.io/mala/installation.html

### LAMMPS wheel and SNAP feasibility

PyPI publishes the following wheel:

`lammps-2025.7.22.0.0-py2.py3-none-manylinux2014_x86_64.manylinux_2_17_x86_64.whl`

The wheel supports the target Linux architecture and is not restricted to a particular CPython ABI.

The associated wheel-builder source was inspected at the PyPI-provenance commit:

`071c0a396572b016d2df650cf3fc4be78a1fe94d`

Its build configuration selects LAMMPS `stable_22Jul2025`, enables shared libraries, and imports the LAMMPS `most.cmake` preset.

The selected LAMMPS preset explicitly enables ML-SNAP.

MALA documentation states that LAMMPS releases after January 23, 2025 contain the functionalities required for its descriptor calculations.

This provides source-level evidence that an appropriate wheel exists. It does not prove that the wheel loads successfully in the builder image or that MALA's packaged descriptor input files and shared-library interfaces work with it.

The wheel was not installed or imported.

Decision: use MALA's native Python bispectrum backend rather than introduce the large, untested compiled LAMMPS dependency. The LAMMPS package is deliberately excluded from the required installation because it is not used by this demonstration.

Sources:

- https://pypi.org/project/lammps/2025.7.22.0.0/
- https://github.com/njzjz/lammps-wheel/blob/071c0a396572b016d2df650cf3fc4be78a1fe94d/pyproject.toml
- https://github.com/njzjz/lammps-wheel/blob/071c0a396572b016d2df650cf3fc4be78a1fe94d/CMakeLists.txt
- https://github.com/lammps/lammps/blob/stable_22Jul2025/cmake/presets/most.cmake
- https://mala-project.github.io/mala/install/installing_lammps.html

### Additional dependency verification

OpenPMD API 0.16.1.post1 publishes a CPython 3.12 Linux x86_64 wheel.

Mendeleev 1.0.0 publishes a universal wheel and declares NumPy 2 and pandas 2 dependencies for Python 3.12. The selected numerical-library versions satisfy these inspected constraints.

scikit-spatial 8.1.0 publishes a universal Python wheel.

PyTorch is explicitly pinned to a CPU-specific local version from the official PyTorch CPU wheel index. The local version suffix prevents pip from selecting the regular CUDA-enabled Linux distribution.

Sources:

- https://pypi.org/project/openPMD-api/0.16.1.post1/
- https://pypi.org/project/mendeleev/1.0.0/
- https://pypi.org/project/scikit-spatial/8.1.0/
- https://download.pytorch.org/whl/cpu/torch/

The remaining dependency pins were selected from known published versions with expected Python 3.12 wheel availability. The complete transitive dependency graph has not been resolved or independently wheel-verified.

The requirements file uses `--only-binary=:all:` to prevent an unexpected source build.

## Step 1: Choose a feasible research task

Selected a descriptor-to-LDOS study for displaced FCC aluminum configurations.

Scientific motivation: electronic structure prediction for metallic electrode environments, with a straightforward path toward subsequent interface and electrochemical research.

Study design:

- 24 configurations.
- Four atoms per configuration.
- 64 spatial grid points per configuration.
- 49 energy values per spatial point.
- 18 training configurations.
- Six held-out configurations.
- Fixed random seed.
- Small structural perturbations.
- Explicit periodic boundary treatment.

These design choices preserve the real MALA learning workflow without requiring external DFT calculations.

## Step 2: Replace unavailable reference calculations

Quantum ESPRESSO cannot run in the builder image.

Replaced the DFT reference LDOS with a transparent analytic model whose spectral peaks depend on local coordination-like quantities and weighted neighbor distances.

The model is defined completely inside the notebook.

It is not parameterized from DFT, experimental data, or pretrained weights.

The downstream occupied spectral-weight integral is likewise identified as a model quantity rather than a physical electron count.

## Step 3: Use native MALA components

The intended workflow imports MALA and calls:

- `mala.Parameters`
- `mala.Descriptor`
- `Descriptor.calculate_from_atoms`
- `mala.Network`
- `Network.calculate_loss`
- `Network.do_prediction`

A compact PyTorch optimization loop handles in-memory training.

MALA's higher-level Trainer, DataHandler, Predictor, and total-energy interfaces are not used. This avoids requiring external training datasets, intermediate array files, model checkpoints, or compiled electronic structure components.

The learning model itself is MALA's actual Network class when that class works.

## Step 4: Design runtime failure handling

No runtime failures have been observed because the notebook has not been executed.

The following contingency paths are included to handle potential compatibility failures:

1. If a native descriptor calculation fails, preserve the configuration and failure category in the results table.
2. If native descriptors leave no usable training or test configurations, consistently replace the entire feature dataset with an independent radial descriptor representation.
3. If MALA's network cannot be imported, constructed, trained, or used for its initial inference checks, attempt a separately labeled PyTorch network.
4. If a configuration cannot be evaluated, retain its reference quantity and failure status, leaving unavailable prediction errors blank.
5. If no held-out configurations can be evaluated, report that directly and skip plots requiring predictions.

Fallback implementations are never installed or named as MALA components.

Descriptor and network backend identities are recorded in result files and printed during execution.

An apparent successful fallback run must not be interpreted as verification of native MALA compatibility.

## Step 5: Evaluation design

The notebook evaluates every configuration for which usable descriptors and a trained model are available.

All 24 configurations remain in the configuration-level results table regardless of success.

Reported metrics:

- LDOS mean absolute error.
- LDOS root mean squared error.
- Mean-spectrum baseline error.
- Per-grid-point occupied-weight error.
- Reference and predicted cell-integrated occupied spectral weights.
- Absolute and relative integrated-weight errors.

Held-out per-grid-point errors are saved separately.

Training normalization and the baseline use only training configurations. Training length and architecture are fixed before evaluating held-out data.

The notebook reports whether the network improves on the mean-spectrum baseline rather than assuming an improvement.

## Step 6: Runtime and output budget

The notebook targets the BRIEF_V2.md CPU budget of 25 minutes total and 600 seconds per cell.

The native descriptor calculation is the largest uncertainty.

Controls selected to reduce its cost:

- Four atoms per configuration.
- Single-element material.
- 64 spatial points per configuration.
- Small bispectrum angular expansion with twojmax=2.
- Short descriptor cutoff.
- No MPI.
- No GPU.

Training uses:

- Two hidden layers of 48 units.
- 120 epochs.
- Mini-batches of 128 samples.
- One PyTorch CPU thread.
- No checkpoint writing.

For a complete native run, there are 1,152 training spatial points and 384 held-out spatial points.

Progress is printed during descriptor calculation, optimization, and evaluation.

The intended output consists of small CSV files and at most five figures, each approximately 6 by 4 inches at 100 dpi.

No runtime or output size was measured. Compliance with the execution and file-size limits remains to be verified.

## Verification status

| Check | Status |
|---|---|
| BRIEF_V2.md, BRIEF.md, spec/build_task.md, and items/mala.json read | Completed |
| Step 0 static feasibility assessment | Completed |
| MALA distribution name verified | Completed |
| MALA pinned release wheel verified | Completed |
| MALA network source inspected | Completed |
| MALA Python descriptor source inspected | Completed |
| LAMMPS Linux wheel verified | Completed |
| LAMMPS wheel build and ML-SNAP preset inspected | Completed |
| Quantum ESPRESSO limitation disclosed | Completed |
| Requirements version pins supplied | Completed |
| Wheel-only installation enforced | Specified |
| Full dependency resolution | Not performed |
| Package installation | Not performed |
| Package imports | Not executed |
| Native descriptor calculations | Not executed |
| Neural network training | Not executed |
| Numerical evaluation | Not executed |
| Figures and CSV creation | Not executed |
| CPU runtime measurement | Not performed |
| Papermill verification | Not performed |
| Successful native MALA workflow | Not established |

No empirical numerical results, package installation success, or execution success are claimed.
