# BUILD_LOG

Short record of the build for the BayBE 0.16.0 learning kit. Pass 2 of 3 (implement).

## Environment and install

- No `python3` was on PATH. A system `python3.12` was present and satisfies baybe 0.16.0's `>=3.11,<3.16`. I used it to create a venv outside the build folder.
- A dry run of `pip install baybe==0.16.0` resolved, but its default `torch` pulled CUDA wheels and NVIDIA packages. The kit is CPU-only, so I installed `torch==2.16.0+cpu` from the PyTorch CPU index first, then installed the rest of the pins.
- `requirements.txt` lists every installed package as `name==x.y.z` (93 packages). Its first line is `--extra-index-url https://download.pytorch.org/whl/cpu`, so `pip install -r requirements.txt` picks the CPU torch build.
- Verification: a fresh venv built only from `requirements.txt` installed cleanly, and `pip check` reported no broken requirements.

## Probing the 0.16.0 API

I wrote a throwaway script outside the build folder before the notebook. It hit four API problems:

1. `NumericalTarget("y", mode="MAX")` emits a `DeprecationWarning`. Fixed: `NumericalTarget("y", minimize=False)`. The `from_modern_interface` helper also warns, so I used the plain constructor.
2. `searchspace.discrete.exp_rep` emits a `DeprecationWarning`. Fixed: `searchspace.discrete.get_candidates()`.
3. `campaign.n_batches_done` raises `DeprecationError` in 0.16.0. Fixed: `campaign.n_batches`.
4. Running the notebook with warnings visible would print file paths into the saved outputs. Fixed: the notebook sets `warnings.simplefilter("error", DeprecationWarning)`, so deprecated calls fail loudly instead.

## Reproducibility

- First full notebook build: seeded NumPy and torch directly. Two runs gave different early batches (iteration 1 best-so-far was 0.0355 in one run and 0.1378 in another). The final best value was the same.
- Fix: `active_settings.random_seed = 0` from `baybe.settings`. This seeds BayBE's random draws. Two back-to-back runs then produced identical printed output, and the fresh-venv run matched them too.

## Release-note check

- I fetched the 0.16.0 GitHub release page and the changelog. Both confirm the four headline features: lazy search-space construction, RGPE and NAIVE transfer-learning modes, symmetries, and `LLMRecommender`.
- The source item says lazy-compatible recommenders are not yet implemented. I could not confirm this. I read the first 100,000 of about 173,000 characters of the changelog and found no such statement. The notebook records it as unverified rather than repeating it as fact.

## Notebook execution

- Final run: `papermill demo.ipynb demo.ipynb` from the build folder, kernel `python3`, using the venv's ipykernel. All 23 cells ran, with zero error outputs. It took about 5 seconds, well under the 10-minute limit.
- The only warning-like line is papermill's log message about the kernel's TCP transport. It goes to papermill's console, not into the notebook.
- The saved notebook has no `PENDING` placeholders, no tracebacks, and no absolute paths or machine identifiers. The figure is 600 x 400 px (6 x 4 inches at 100 dpi). `output/` holds `convergence.png` (about 25 KB) and `measurements.csv` (24 rows).

## Known limits (also stated in the notebook)

- The objective is a synthetic Gaussian peak, not a real chemical or tribological quantity.
- The peak lies exactly on the 11 x 11 grid, so the loop reaches it quickly.
- The demo does not exercise transfer learning, symmetries, or the LLM recommender. It makes no performance claims.
- I did not write any `.ipynb_checkpoints` or `__pycache__` folders in the build folder. The venvs and scratch files live outside the build folder.

## Pass 3: review

Checked against PLAN.md and the task rules: cell order and kernelspec `python3`; executive summary is 99 words and identical in notebook and README; no `%pip`/`!pip` cells; no tracebacks, absolute paths or machine names in any file; every requirement pinned `name==x.y.z` with `papermill` and `ipykernel` present; one inline figure; notebook 57 KB, whole folder about 100 KB; `output/` holds only a PNG and a CSV; no stray caches or checkpoint folders.
Changes: none were needed to the kit files. I deleted PLAN.md. I did not re-run the notebook in this pass (no `python3` on PATH; the pass 2 run stands).
