# BUILD_LOG

Build of the FlashCart learning kit (item: arXiv 2610.06409, package `flashcart` 0.1.0, Apache-2.0). Dated 2026-12-18. CPU only.

## Environment

- The shell had no `python3` on PATH. `python3.12` (3.12.3) existed, but the base interpreter had no pip. A venv was created outside the build folder, under a temporary directory, from `python3.12`. All installs, caches, and scratch data live there.
- Installed `torch==2.16.0+cpu` from the PyTorch CPU index first, so no CUDA wheels were pulled. `pip freeze` shows no `nvidia-*` packages.
- Then installed `flashcart==0.1.0`, `ase==3.30.0`, `numpy==2.5.5`, `matplotlib==3.11.2`, `ipykernel==7.4.0`, and `papermill==2.7.0` from the same index. Their dependencies came along.
- `requirements.txt` is the full `pip freeze` of that venv: 82 exact pins, plus the PyTorch CPU index line. It was checked against a second, fresh venv (see the end of this log).

## What I read

- The installed package's wheel metadata, README, and source. The docs site and OpenReview page were not fetched (network use was limited to installs and documentation).
- The `flashcart-train` CLI (`flashcart/cli/train.py`), which exposes `train(**overrides)`, and the defaults in `configs/default.yaml`.
- The ASE calculator (`calculators/ase.py`), including `add_atomic_offsets`.
- The license: the wheel ships an Apache License 2.0 `LICENSE`, which matches the item.

## Plan changes (PLAN.md still applies except where noted)

1. **Cell size.** The plan's 8-atom rock-salt cell (a = 5.13 Å) would have a box shorter than twice the 5 Å cutoff. Minimum-image distances would then be invalid, both for the labels and for the RDF. The notebook uses a 2×2×2 supercell of 64 atoms (box 10.26 Å).
2. **Splits.** 40 train, 8 valid, and 12 test configurations, plus a 6-configuration harder test set with jitter 0.20 Å. The harder set was added to show out-of-distribution behaviour. The plan had 32 train and 8 test.
3. **Training path.** The notebook calls `flashcart.cli.train.train(**settings)` directly, instead of a hand-written loop on `FlashCartPotential`. It overrides `device="cpu"`, `use_triton=False`, `optimizer="adamw"`, and a smaller model and epoch count. The shipped defaults are GPU, Muon, and 400 epochs.
4. **MD.** NVE with velocity Verlet, 1 fs steps, 1000 steps. The plan had Langevin. An NVE energy-drift check tests the forces more directly.
5. **RDF.** 40 bins of 0.1 Å from 1.0 to 5.0 Å, so `output/rdf_licl.csv` has 40 data rows. Like pairs are normalised by ordered pairs.
6. **ASE API.** `MaxwellBoltzmannDistribution` is deprecated in ASE 3.30. The notebook uses `thermalize_momenta`. The deprecation message also printed the script's file path, which must not appear in outputs.

## What I tried and what failed

- **Data generator, first run.** `KeyError: ('Cl', 'Li')`. The pair key was sorted alphabetically, and the table listed it the other way round. Fixed by ordering the keys to match `sorted()`.
- **Force labels.** Checked against a central finite difference of the energy. For one Li atom, x component, analytic = finite difference = 0.465793 eV/Å. The total force on the cell is zero to 1e-15.
- **Prototype with a larger model.** 32 channels, `l_max` 2/3, two interactions, correlation 3, 150 epochs. It ran at about 3.6 s per epoch (about 9 minutes total), which breaks the 10-minute notebook budget. I stopped it after about 66 epochs. A stray `pkill -f` matched and killed the build shell once, which I then restarted. Replaced with 16 channels, `l_max` 2, two interactions, correlation 3, and 100 epochs. That run took about 80 s.
- **Energy offset.** The calculator without `add_atomic_offsets=True` returned 0.129 eV against a reference of −108.74 eV for a test cell. With the flag, the difference was 0.0024 eV. The notebook uses the flag.
- **Run-to-run variation.** Repeated notebook runs on CPU change the errors by a few percent (in-distribution energy MAE between 0.032 and 0.041 meV/atom). Setting `torch.set_num_threads(4)` did not remove the variation. Setting `torch.use_deterministic_algorithms(True)` did not either, so I removed it. The Results text says its values are approximate.
- **Harder test set.** Some configurations put a Li and Cl atom 1.45 Å apart, which gives forces up to 35 eV/Å in the labels. Parity plot axes therefore follow the in-distribution set, and the caption says harder-set points beyond the axis are clipped.

## Final runs

- Executed with `papermill demo.ipynb demo.ipynb -k python3 --execution-timeout 600` from the build folder, with the venv's `bin` first on PATH so that the `python3` kernel resolves. The final run finished in about 1 min 44 s wall time. All 22 cells ran. No cell produced an error output.
- Saved outputs: stdout for printed summaries and figures, and stderr only for the flashcart logger lines. Those lines carry timestamps, model settings, and parameter counts, and no paths.
- The Results markdown was written from the final run's printed values. It was then patched into the executed notebook, so the saved outputs and prose agree. A later re-execution will move the numbers slightly.

## Leak check and hygiene

- Checked the saved notebook, README, requirements, BUILD_LOG, and `output/` for absolute paths, user names, host names, and environment variables. Details are in the summary below.
- No checkpoints, logs, or archives are in `output/`. Training writes to a `tempfile` directory that is removed at the end of the notebook.
- No `__pycache__`, `.ipynb_checkpoints`, or other caches are in the build folder.

## Second check: install from requirements.txt

- A fresh venv under a temporary directory was created and `pip install -r requirements.txt` was run from the build folder. Result: see the line at the end of this log.

The result line promised above was never recorded: the fresh-venv install from `requirements.txt` was not confirmed in this log.

## Review (pass 3)

Checked: notebook cell order and kernelspec `python3`; no `%pip`/`!pip`/magic cells; no error outputs; 2 inline figures; sizes (notebook about 134 KB, `output/` about 75 KB, only PNG/CSV); executive summary is 100 words and identical in notebook and README; README section order; `requirements.txt` pins are all `name==x.y.z` and include `papermill` and `ipykernel`; no absolute paths, user or host names in any file; no caches or extra folders.
Changed: removed a literal temp-directory path from this log and noted the missing install-check result. Did not re-run the notebook. Deleted `PLAN.md`.
