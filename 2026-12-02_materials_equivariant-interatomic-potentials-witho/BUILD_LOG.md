# BUILD_LOG

Learning kit for Geodite (IBM, "Equivariant Interatomic Potentials without Tensor Products", JCTC, arXiv:2601.15492). Built on CPU only.

## Environment

- The shell had no `python3` on PATH, but a Python 3.12 interpreter was available under its system bin directory. I created a venv outside the build folder with it. Caches and Jupyter runtime and data directories were also kept outside the build folder.
- Installed the five planned pins (`numpy==2.5.5`, `ase==3.30.0`, `matplotlib==3.11.2`, `ipykernel==7.4.0`, `papermill==2.7.0`). They resolved without conflicts. `pip freeze` gave 65 pinned lines, which became `requirements.txt`. Every line is `name==x.y.z`.

## Checking Geodite before deciding to run it

- Cloned `IBM/materials` into a scratch directory outside the build folder and read `models/pos_egnn/mlip/README.MD` and `setup.py`.
- The README example uses `GeoditeCalculator("MP", device="cuda:0", ...)`. The checkpoint is a Hugging Face download of about 3.6M parameters.
- `setup.py` pins `numpy==1.26.4`, `torch==2.8.0`, `torch_geometric==2.5.3`, `pymatgen==2024.4.13` and needs Python 3.11 or newer. It conflicts with this environment's numpy 2.5.5.
- Decision: do not install Geodite or download weights. The notebook runs an 8-atom Lennard-Jones cluster through ASE as a stand-in, and says so. This follows the rule against downloading models and the plan's fallback.

## ASE check

- `LennardJones.__init__(**kwargs)` accepts any keyword. A misspelled keyword (`sigam=`) runs without error. This became Gotcha 3.
- Defaults: `rc=None`, `ro=None`, `smooth=False`. The docstring says `ro` defaults to 0.66·rc when smooth is on, and that energy is shifted to be continuous at `rc`.
- `MaxwellBoltzmannDistribution` emits a DeprecationWarning in 3.30. I switched to `ase.md.velocitydistribution.thermalize_momenta`, which takes the same `rng` argument. The notebook then prints no warnings.

## What failed first, and the fix

1. **First geometry (4 Å box, 0.9 Å minimum distance).** Energy was +4.88 eV, not the negative value the plan expected. Maximum force was 113 eV/Å. The 1 fs NVE drift was 5.3% with the hard cutoff and 5.6% with the smooth cutoff. At 0.5 fs it was 2.1%. The geometry was too compact, so I changed the generator.
2. **Second geometry (4.5 Å box, 1.0 Å minimum distance, smooth cutoff `rc=3.0`, `ro=2.4`).** Energy −1.0855 eV, maximum force 15.15 eV/Å, finite-difference error 5.6e-8 eV/Å. NVE drift was 2.5% at 1 fs and 0.5% at 0.5 fs. This is the final setup. The plan's fallback (halve dt and report the change) was applied, and the notebook reports both timesteps.
3. **Symmetry checks.** Energy change under rotation was 4.9e-15 eV and force equivariance error was 7.3e-14 eV/Å. These are far below the plan's 1e-10 targets.

## Final build

- `papermill demo.ipynb demo.ipynb -k python3` from the build folder, using relative paths. 24 of 24 cells ran with 0 error outputs. Wall-clock time was about 2.5 s.
- The kernel printed a "running over TCP without encryption" notice on the console. It is not in the notebook outputs, and it is a local kernel-transport notice, not an error.
- Notebook contains no absolute paths, user or host names, or environment variables. I scanned for these after the final run.
- `output/` holds `energy_drift.png` (6×4 in, 100 dpi, 44 KB) and `summary.csv` (9 rows). No other binaries.
- The Results cell was written from the executed values. Each value was copied from the run output, not estimated.

## Not done

- Geodite was not run, and its accuracy and speedup claims were not checked.
- The results table in the notebook refers to the LJ stand-in, not to Geodite.

## Review (pass 3)

Checked: the executive summary is identical in the notebook and README (101 words, limit 120). Cell order matches the spec. Kernelspec is `python3`. There are no error outputs and no `%pip` or `!pip` cells. Every line of requirements.txt is pinned, and it includes papermill and ipykernel. The notebook is 87 KB, with one inline figure. output/ holds one PNG and one CSV. I scanned for absolute paths, user and host names, and found none. There are no caches or checkpoint folders. The Results table matches the executed output and summary.csv.
Changed: no content changes were needed. I removed PLAN.md.
