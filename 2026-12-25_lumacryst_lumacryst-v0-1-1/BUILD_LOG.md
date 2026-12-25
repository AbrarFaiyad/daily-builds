# BUILD_LOG

Pass 2 of 3 (implement). Follows PLAN.md. PLAN.md is left in place for the review pass.

## What I tried

1. **Checked the package source.** PyPI lists only `lumacryst` 0.1.0 (requires Python >= 3.12, license metadata BSD-3-Clause). The item cites v0.1.1, which exists only as a GitHub release tag.
2. **Installed 0.1.0** into a scratch venv outside this folder, with `ipykernel` and `papermill`. Installed without errors.
3. **Read the API.** Found the crystal builder `lumacryst.builders.crystals.build_bulk` and the RDF `lumacryst.analysis.md.rdf`.
4. **Prototype** (scratch script outside this folder):
   - `build_bulk("LiCl", "rocksalt", a=5.13)` returned a 2-atom primitive cell (edges about 3.63 Å). Added `cubic=True` to get the 8-atom conventional cell the plan expects.
   - The 2×2×2 supercell has 64 atoms (32 Li, 32 Cl) and 10.26 Å edges, matching the plan.
   - The RDF gave a first Li–Cl peak at 2.575 Å with height 12.9.
5. **Checked the v0.1.1 tag.** `pip install "lumacryst @ git+https://github.com/Lumacryst/lumacryst@v0.1.1" --no-deps` into a second scratch venv installed version 0.1.1. The builder and RDF imports load from that source. The 0.1.1 source also includes `io/lammps_inputs.py` and `io/ml_training.py`. I did not check the item's "within 3%" elastic-constant claim.
6. **Built requirements.txt** from `pip freeze` of the scratch venv: 91 lines, all `name==x.y.z`, including `papermill==2.7.0`, `ipykernel==7.4.0`, and `lumacryst==0.1.0`.
7. **Built the notebook** with a generator script (outside this folder) and ran it with `papermill demo.ipynb demo.ipynb` from the build folder, with the scratch venv's `bin` first on PATH and kernel `python3`.
8. **Checked the figure.** Viewed `output/licl_gr.png`. Peaks near 2.575, 4.4, and 5.7 Å.
9. **Filled the Results and Gotchas cells** from the real output, regenerated the notebook, and re-ran papermill.

## Deviations from PLAN.md

- **RDF implementation.** The plan called for a hand-written numpy g(r). I used the package's own `lumacryst.analysis.md.rdf` instead. It is the package's implementation, its normalization is documented in the module, and it is the code a reader will use. The plan's other checks still hold.
- **Formula string.** The plan expected `LiCl`. ASE prints `Cl4Li4`, so the notebook shows that output and explains it in the gotchas.
- **Pins.** The plan listed a few direct pins as predictions. The requirements file uses the full `pip freeze` instead, so transitive dependencies are pinned too. Versions that changed from the plan: `pymatgen-core==2026.10.31`, within the plan's `<2026.12` limit. Others match the plan's predictions (for example `numpy==2.5.5`, `matplotlib==3.11.2`, `ase==3.30.0`).
- **lumacryst version.** Kept `lumacryst==0.1.0` in requirements.txt, because a git URL cannot use the `name==x.y.z` format. The v0.1.1 check in step 5 is evidence that the calls also load on 0.1.1; the notebook's output is from 0.1.0.

## What failed and how I fixed it

- **Generator run with the system interpreter.** The first attempt failed with `ModuleNotFoundError: nbformat`. Fixed by running the generator with the scratch venv's Python.
- **Default rock-salt cell.** The first prototype gave 2 atoms, not 8. Fixed with `cubic=True`.
- **Notebook placeholders.** The first pass left "PLACEHOLDER" in the Results and Gotchas cells. Replaced them with the real output of the first run, then re-ran papermill.
- **No failing cells.** Both papermill runs exited 0 with no error outputs. The only warning was ipykernel's "running over TCP without encryption" message, which goes to papermill's log and not the notebook.

## Final verification

- Notebook: 20 cells (14 markdown, 6 code). All 6 code cells executed, 0 error outputs, 1 inline figure, about 53 KB.
- `output/`: `licl_gr.png` (600 × 400 px) and `licl_gr.csv` (120 data rows), about 25 KB total.
- Runtime: about 2 seconds of execution on CPU.
- **Fresh-venv check (done last):** a new venv created outside this folder, `pip install -r requirements.txt` exit 0, `pip check` reports no broken requirements. Then `papermill demo.ipynb demo.ipynb` from the build folder with that venv's `bin` first on PATH, kernel `python3`, exit 0, 0 error outputs. The printed values match the earlier run.
- Leak scan: the notebook, README, BUILD_LOG, and requirements contain no absolute paths, user or host names, or credentials. The only matches were the module path `lumacryst.builders`, the public GitHub URL, and the package name `asttokens`.

## Review (Pass 3 of 3)

Checked: file set and folder layout (no caches or checkpoints); kernelspec `python3`; cell order against the spec; executive summary is 103 words and identical in notebook and README; README section order and AI-generated notice; requirements.txt has every line pinned `name==x.y.z` and includes `papermill` and `ipykernel`; notebook has no error outputs, no `%pip`/`!pip` code cells (the words appear only in a markdown note), no absolute paths, user or host names, or credentials; sizes (notebook about 53 KB, output/ about 25 KB, one figure); output/ holds only one PNG and one CSV.

Changed: nothing needed fixing. Deleted PLAN.md as instructed.
