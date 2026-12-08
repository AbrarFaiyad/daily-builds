# BUILD_LOG

Short record of the build of this learning kit (SKMD, arXiv 2606.04100).

## What I did

1. **Environment.** `python3` was not on PATH, but a Python 3.12 interpreter was available. I created a virtual environment outside the build folder and installed the pinned stack: numpy 2.5.5, scipy 1.18.1, matplotlib 3.11.2, papermill 2.7.0, ipykernel 7.4.0, nbclient 0.11.0. All installed on the first try.
2. **requirements.txt.** Written from `pip freeze` of that environment (64 pins, including transitive packages). Every line is `name==x.y.z`.
3. **Source check.** Shallow-cloned `skmd-examples` and `skmd-lammps` outside the build folder to confirm facts:
   - `skmd-examples` is MIT. `skmd-lammps` is GPL-2.0, not MIT as the item's license field implies. The notebook states both.
   - The Müller–Brown constants match the repository's `potentials.py`.
   - The bias formula and repulsion sign match `utils/kernels.py` and `utils/simulators.py`: the force is a score term plus a kernel-gradient term, with median-distance bandwidth.
   - The `skmd` package is not on PyPI (a 404 at build time), so the demo re-implements the bias in numpy.
4. **Prototype.** Ran the sampler in a scratch script outside the build folder (α = 0 and α = 1, one seed). It took about 0.1 s and stayed finite. The notebook was then written from the same code. I did not tune α, the surrogate length scale, the ridge, or the step size.
5. **Notebook.** Generated with a builder script outside the build folder, then executed with papermill from inside the build folder (`papermill demo.ipynb demo.ipynb -k python3 --execution-timeout 600`). Final run: 29 cells, no error outputs, about 2 s of execution, 2 inline figures.

## What failed and how I fixed it

- **Repulsion probe sign (caught before the first run).** My first draft of the probe used the opposite difference convention from the loop. I caught it on re-reading the code and corrected it to `labeled - x`.
- **Machine details in the notebook (caught after the first full draft).** The setup cell printed the Python version, and the gotchas text mentioned the build machine's PATH and a temporary directory. Both break the rule against machine details in files, so I removed them. A grep for path-like tokens (absolute directories, usernames, hosts) now returns nothing.
- **Cell order (caught on review).** The Limitations, adaptation, and source sections had been merged into one markdown cell, and the Results summary sat after the figure cells. I split and moved them so the order matches the spec (9 logical sections, last cell is the source/license cell).
- **Basin-count cell (added after the first run).** The flat plain-Langevin learning curve needed a measured explanation, so I added a cell that counts selected points per minimum. Output: A 80/0/0, B 20/39/21.

## Decisions I made (the plan left these open)

- β = 1 is applied to the potential divided by 20 (`U = V/20`), so a 300-step Langevin round is a usable exploration length. The factor is not from the package.
- The Stein bias uses the labeled set, per the plan. The repository's `skmd` code uses visited-configuration history; the notebook says so.
- The kernel bandwidth is recomputed once per round (median pairwise distance), not per step.
- The CSV and table include round 0 (the shared initial fit, budget 20), so they have 9 rows, not 8. Rounds 1–8 are the selection rounds.
- Kernel amplitude α = 1 was fixed before any run. The only runs were the prototype (α in {0, 1}) and the notebook.

## Results and limits

- Final notebook output (one seed): energy test RMSE at budget 100 is 1.4049 for plain Langevin and 0.2798 for the Stein sampler. Initial RMSE is 1.6793 at budget 20.
- The result is one seed on a toy potential with exact labels. It does not test the paper's MACE experiments, molten salts, or electrochemical interfaces.
- Not done: no MACE, no LAMMPS, no GPU, no repository torch scripts, no alanine or silicon runs, no multi-seed statistics.

## Files

`demo.ipynb`, `README.md`, `requirements.txt`, `output/` (CSV and two PNGs), `BUILD_LOG.md`, and `PLAN.md` (left for the review pass).

## Review pass

Checked against PLAN.md and the task rules:
- Executive summary: 103 words, identical in the notebook and README.
- Cell order, kernelspec `python3`, no `%pip`/`!pip` cells.
- requirements.txt: all lines `name==x.y.z`, includes papermill and ipykernel.
- Notebook size (about 144 KB), 2 inline figures, output/ has only a CSV and two small PNGs.
- No absolute paths, user or host names, or tracebacks in any file; no cache folders in the build folder.
- Re-ran `papermill demo.ipynb demo.ipynb -k python3` from inside the folder: it completed with no error outputs.

Changes: none were needed to the notebook, README or requirements. I removed PLAN.md as instructed.
