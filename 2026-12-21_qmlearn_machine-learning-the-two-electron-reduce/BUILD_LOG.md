# BUILD_LOG

What was tried, what failed, and how each problem was handled. Environment: Python 3.12 (the only interpreter available), CPU only, no compiler. Virtual environments and clones were kept outside this folder.

## 1. Pinned candidate packages failed to install

- Installed the planned pins in one pip call. `pyscf==2.3.0` has no Python 3.12 wheel. pip tried to build it from source and failed because `cmake` was missing. No C compiler (`gcc`) is installed, and there is no `sudo`.
- Checked the package index: `pyscf==2.3.0` is not offered as a binary for this interpreter. Versions 2.4.0 and later are.
- **Fix:** pinned `pyscf==2.4.0`, which has a cp312 wheel. This is one minor version above QMLearn's declared cap (`pyscf<=2.3.0`). The energies were not compared with 2.3.0, because 2.3.0 could not be built here.

## 2. QMLearn cannot be pip-resolved with pyscf 2.4.0

- QMLearn is not on PyPI. I cloned the GitHub repository at commit `bd115b2d2ec3915e6b99902a33b541e10b55fdca` (package version 0.0.1 in the source, MIT license).
- `pip install --dry-run` of QMLearn together with `pyscf==2.4.0` failed with ResolutionImpossible, because QMLearn's metadata requires `pyscf<=2.3.0`.
- **Fix:** QMLearn is installed separately with `pip install --no-deps git+...@<commit>`. `requirements.txt` lists every other package and records the commit in a header comment. README and the notebook's Install section give the second command.
- **Check:** in a fresh environment built from `requirements.txt` and then the `--no-deps` git install, the notebook ran cleanly and gave the same numbers as the development run.

## 3. Cleanup of pinned packages

- `pip freeze` from the working environment was used for `requirements.txt`. It included `cmake==3.31.6`, which was only needed for the failed pyscf 2.3.0 build. It was removed.

## 4. API probing

- `QMMol(method="rks", basis="sto-3g", xc="lda,vwn_rpa")` plus `duplicate()` and `run()` gives a 7 × 7 1-RDM for water and a converged SCF.
- QMLearn and PySCF print debugging text to stdout (`Kwargs`, `PROPERTIES`, `rmsd_final_min`). Calls are wrapped in `quiet()` in the notebook.
- `QMModel(mmodels={"gamma": ...}).fit(X, y)` takes the external potential as features and the 1-RDM as targets. `predict()` returns a flat 49-element vector, which is reshaped to 7 × 7.
- `calc_etotal(gamma)` is forwarded from the engine to `QMMol` through `__getattr__`.

## 5. Model choice: what was compared and when

- Development probe on the same six training and two test geometries (before the notebook was written) gave these test errors, as (max |dγ|, dE in Ha) for the two test points:
  - KRR linear, alpha=1e-6: (5.6e-3, 2.3e-3) and (3.9e-3, 1.5e-3)
  - KRR RBF, gamma=1e-3, alpha=1e-6: (2.2e-3, −6.4e-3) and (2.0e-3, −4.5e-3)
  - LinearRegression: (1.0e-2, −1.1e-4) and (6.7e-3, −1.5e-4)
- The notebook's primary model is KRR with a linear kernel and alpha=0.1, the value in QMLearn's documentation example. The probe did not test alpha=0.1. Because the probe errors were seen before the choice, the two test points are not a clean validation set. The notebook says so.
- The learning curve uses the same primary model on the first 2, 4, and 6 training geometries. The training order was set so the first 2 and first 4 points are spread over the box, before any results were seen.

## 6. Warnings with install paths

- The first full notebook run printed PySCF's B3LYP warning and tqdm's IProgress warning. Both fire on import, before the filters were set, and the warning text included install-directory paths.
- **Fix:** the `warnings.filterwarnings` calls moved above the QMLearn import. A grep over the saved notebook and CSV found no paths, user names, or host names.

## 7. Run-to-run noise in the LinearRegression baseline

- Ordinary least squares on 49 features from six geometries is underdetermined. The centred training matrix has singular values about 1.6, 0.69, 0.013, 0.0015, 5.9e-5, and 0 (rank 5).
- Repeated runs of the same fit gave energy errors that varied: about −0.7e-4 to −6.8e-4 Ha on the first test point, and −1.6e-4 to −4.7e-4 Ha on the second (across 8 runs in development). The 1-RDM errors were stable to three significant figures.
- The KRR results were identical across all runs and across the two environments (development and fresh venv).
- **Handling:** the notebook keeps the baseline but says its energy numbers are noisy. Results do not rank it against KRR on energy.

## 8. Final runs

- Development run: `papermill demo.ipynb demo.ipynb` from the build folder, with the kernel `python3` from a venv outside this folder. Notebook run time was about 5 seconds. Zero error outputs.
- Verification run: a fresh venv built from `requirements.txt` plus the `--no-deps` QMLearn install, then `papermill` again. KRR and learning-curve numbers matched the development run exactly. LinearRegression energies moved within the range in item 7.
- Saved notebook: 28 cells, one inline figure, executive summary 116 words, no pip magics, kernel `python3`.
- Outputs in `output/`: `errors.csv` (2 rows) and `learning_curve.png` (6 × 4 in at 100 dpi).

## 9. Known gaps

- The 2-RDM, which is the paper's main object, was not run. The demo uses the 1-RDM because that path is documented in the QMLearn source and runs on CPU with a small basis.
- Energies use PySCF 2.4.0 rather than the 2.3.0 that QMLearn declares.
- The model is a single-molecule, single-basis result with six training points. It says nothing about periodic, reactive, or ionic systems.

## 10. Review pass

- Checked against PLAN.md and the task rules: cell order, no pip magics, kernelspec `python3`, no error outputs, executive summary is 116 words and identical in notebook and README, no absolute paths, user names or host names in any file, only PNG and CSV in output/, folder is about 130 KB, requirements fully pinned and include papermill and ipykernel, no stray caches or folders.
- Changed: nothing in the kit needed fixing. Deleted PLAN.md.
- Deviation from PLAN.md, already recorded above: pyscf 2.4.0 instead of 2.3.0, and QMLearn installed with `--no-deps` from a pinned commit.
