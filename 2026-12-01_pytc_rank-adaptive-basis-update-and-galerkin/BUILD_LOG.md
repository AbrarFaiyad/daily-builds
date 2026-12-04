# Build log

Build of the PyTC learning kit for `Rank-adaptive basis-update and Galerkin solvers for the
random phase approximation and coupled-cluster theory` (arXiv:2611.38569, as listed in the
item). Platform: Linux, CPU only, Python 3.12.16. A venv and scratch clones lived outside
the build folder and are not part of the kit.

## What I checked first

- **PyPI `pytc` is a different project.** `pip download pytc==0.9` fails at metadata
  generation. Its PyPI summary reads "Tokyo Cabinet Python bindings." It was not used.
- **The PyTC repository** (cloned with `--depth 1` to a scratch directory, HEAD dated
  2026-11-28) lists the distribution as `pytc-qc`. Its README documents
  `pytc.solver.bug_ccsd.low_rank_ccsd`, and the repo has examples 07 to 10 for BUG RPA,
  CCSD, MP2, and CCSD(T).
- **PyPI `pytc-qc` 0.3.0** (uploaded 2026-11-30, MIT) contains `pytc/solver/bug_ccsd.py`
  and the examples in its wheel, so the kit uses the published wheel rather than a git
  checkout. `requirements.txt` therefore pins it as `pytc-qc==0.3.0`.
- **Plan pins resolved as written:** pyscf 2.15.1, numpy 2.5.5, jax 0.12.1, jaxlib 0.12.1,
  matplotlib 3.11.2, papermill 2.7.0, ipykernel 7.4.0. The plan's `pandas` was not needed.
- **License:** the repo `LICENSE` is MIT, and the wheel metadata agrees.

## Environment

- A venv was created outside the build folder and installed `pytc-qc==0.3.0` plus the
  plan pins. `pip freeze --all`, minus pip, setuptools, and wheel, gives the 116 lines of
  `requirements.txt`.
- A dry run of `pip install -r requirements.txt` into a fresh venv resolved with no errors.

## Exploration and findings

1. **Water dimer, 6-31G, density-fitted.** 26 basis functions, 10 occupied orbitals, 16
   virtual orbitals. Recomputing the CCSD energy from PySCF's T2 reproduced `e_corr`, so the
   pair-matrix reshape was checked before truncation.
2. **First BUG-CCSD run:** tau = 1e-2 gave rank 35 and tau = 1e-4 gave rank 94.
3. **Non-reproducible result at tau = 1e-2.** Four fresh processes with the default thread
   count gave ranks 31, 33, 33, and 35 and energy errors between -0.56 and -1.13 mHa. The
   tau = 1e-4 result was identical each time.
   - **Fix:** I ran two fresh processes with OMP, OpenBLAS, MKL, and XLA pinned to one
     thread. Both gave rank 32 and E = -0.272780993937731 in 19 iterations.
   - The notebook sets these variables before NumPy and JAX load. The reported numbers use
     this single-thread setting. Other BLAS or XLA builds may still differ at a truncation
     boundary.
4. **Logging side effect.** Importing `pytc` prints a startup block and writes `pytc.log` to
   a `logs/` folder beside the installed package. In the venv that folder is inside the
   environment, not the build folder. The block is kept in the notebook output; it has no
   paths.

## Build and execution

- `demo.ipynb` and `README.md` are generated from one script (kept outside the build
  folder), so the executive summary is identical in both (113 words).
- First full papermill execution (before the thread fix): 22 cells, no errors. It was
  superseded because of finding 3.
- Final execution: `papermill demo.ipynb demo.ipynb` run from the build folder with
  `--kernel python3`, wall time about 57 s, exit 0, zero error outputs. papermill prints
  an ipykernel notice about unencrypted TCP to the terminal; it does not appear in the
  saved notebook.
- Checks on the saved files: no `%pip` or `!pip` cells, 7 code cells, 2 inline figures,
  no absolute paths, user names, or host names in any file, and no checkpoint or cache
  folders.
- Sizes: `demo.ipynb` about 124 KB, the whole folder about 232 KB.

## What did not work or was not checked

- The `arXiv` link and the paper's reported numbers (roughly linear rank growth,
  about 0.02% error for 5 to 30 water molecules, and the CO/Cu(111) and benzene-dimer
  results) were not checked. The network was limited to package indexes and the PyTC
  repository, and the paper itself was not fetched. The notebook says so.
- The paper's large-scale and periodic claims are not tested; the demo covers one water
  dimer only.
- The `DF-CCSD wall time` line in the notebook varies from run to run. The energies do not.

## Review note (pass 3)

Checked against PLAN.md and the task rules: cell order and the required sections; executive
summary is 113 words and identical in the notebook and README; no pip code cells; kernelspec
`python3`; no error outputs; 2 inline figures; sizes (notebook about 132 KB, folder well under
limits); output/ holds only 2 PNG and 1 CSV; requirements.txt is fully pinned and includes
papermill and ipykernel; no absolute paths, user or host names, or credentials in any file;
no cache or checkpoint folders. Changes: none needed to the kit files. PLAN.md was deleted.
Note: the plan expected a numpy fallback because PyPI `pytc` was a different package; the build
instead found `pytc-qc` and used the real PyTC solver, as described above.
