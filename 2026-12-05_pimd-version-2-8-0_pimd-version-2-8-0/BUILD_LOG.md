# Build log: PIMD 2.8.0 learning kit

## Environment and setup
- Python 3.12 was used to create a venv outside the kit folder. A bare `python3` was not on PATH.
- Pinned packages installed into that venv: numpy 2.5.5, matplotlib 3.11.2, ipykernel 7.4.0, papermill 2.7.0, nbformat 5.11.1, nbclient 0.11.0. All installed without error.
- `requirements.txt` is the full `pip freeze` of that venv (63 pins, including transitive dependencies). A fresh venv installed it with exit 0, `pip check` reported no problems, and its freeze matched the file exactly.
- The `python3` kernelspec was registered inside the venv with `ipykernel install --prefix`. papermill ran with `JUPYTER_PATH` pointing at the venv's `share/jupyter`.

## Source checks
- The package page (ccse.jaea.go.jp/software/PIMD) confirms PIMD 2.8.0, the MBX interface, and the Apache 2.0 license.
- The PIMD user manual PDF could not be read. The WebFetch tool returned the raw PDF binary, so the manual was not summarised. The notebook links to it and does not claim anything from it.
- PIMD itself was not built or run. The network allowed package installs and documentation only, and the package is a standalone compiled code. The demo is a NumPy re-implementation of the ring-polymer idea on a 1D harmonic oscillator.

## First attempt (failed to give useful statistics)
- Ring-polymer MD with a single Langevin friction on all Cartesian bead momenta, 200,000 steps per run, 20 burn-in blocks.
- Diagnosis: with mass-1 beads the ring centroid is soft, with frequency ω/√P (0.25 at P = 16). A friction of 1 overdamps it. The bead-averaged x² autocorrelation was 0.38 at 10 time units. The error at β = 0.5 was ±0.32, which is too large to use.
- Changing the friction did not fix it. Lowering it shrank the errors a little but pulled the mean low, so the run had not equilibrated.

## Fix
- The thermostat now acts in normal-mode coordinates, PILE-style: friction 2/√P on the centroid and 2ω_k on each internal mode. The normal-mode transform was checked to be orthogonal.
- Runs were lengthened to 1,000,000 steps, with 50,000 burn-in steps. Each run takes about 16 s.
- Result: errors fell to about ±0.01 to ±0.07 across the β scan.

## Test runs
- Test 1, 200,000 steps with the first attempt: discarded, see above.
- Test 2, final code, 1,000,000 steps: papermill run, 15 cells, no error cells, about 3 minutes total.
- After the final papermill run, the notebook's markdown cells were edited to fix the gotcha wording and remove absolute paths. Those edits changed markdown only, so the code cells and their saved outputs are unchanged. The notebook was not re-executed after these edits. The saved notebook was checked for error outputs (none) and for absolute paths (none).

## Leak check and fixes
- A scan of the saved notebook found two absolute paths, inside the gotcha about the kernel (a venv location and an interpreter location, both written as absolute paths). Both were removed and the notebook was re-checked: no matches for absolute paths, usernames, or host names.
- The item had no source paper. The last cell names the software itself as the citation, which the package page gives.

## Output and size
- `output/`: two CSV files and two PNG figures, all small (a few tens of KB).
- `demo.ipynb` is about 120 KB, with 2 inline figures and short printed summaries.

## Not done
- The manual PDF was not read.
- PIMD itself was not run, and the MBX interface was not used.
- The license was checked against the package page only, not against a license file in the release.

## Review pass (pass 3)
- Checked: executive summary is 101 words and identical in notebook and README; cell order matches the spec; kernelspec is `python3`; no `%pip`/`!pip` code cells; no error outputs; no absolute paths, user names, or host names in any file; requirements.txt fully pinned and includes papermill and ipykernel; sizes (notebook ~120 KB, folder ~212 KB); output/ holds only small PNG and CSV files; no cache folders.
- Changed: nothing needed fixing. PLAN.md deleted.
- Note: the notebook's markdown was edited after the last papermill run (see Test runs). Code cells and outputs are unchanged.
