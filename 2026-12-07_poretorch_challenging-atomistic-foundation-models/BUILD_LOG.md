# Build log

Build of the PoreTorch learning kit (pass 2, implementation). CPU only.

## What was done

1. **Environment.** No `python3` on PATH; Python 3.12.3 was used to create a venv outside the build folder. `uv` was not present.
2. **Package source.** PoreTorch was cloned outside the build folder at commit `2ed8130e1b52c20b0ab659e8592fe7bb093e93bb` to read the API. The pyproject version is 0.1.0.
3. **Install.** `pip install -r requirements.txt` in the scratch venv completed on the first attempt. Installed versions were checked with `importlib.metadata`: torch 2.15.0+cpu, poretorch 0.1.0, ase 3.30.0, numpy 2.5.5, scipy 1.18.1, matplotlib 3.11.2, tqdm 4.70.1, papermill 2.7.0, ipykernel 7.4.0, nbformat 5.11.1. `torch.cuda.is_available()` is False.
4. **Structure exploration.** Scratch scripts lived outside the build folder. They placed carbon atoms at random with a minimum separation and ran `psd` with several box sizes, separations and probes.
5. **Notebook.** Generated with nbformat, then executed with `papermill demo.ipynb demo.ipynb -k python3 --execution-timeout 600`, from inside the build folder with relative paths. Three executions were made, the last after the final edits. All 23 cells ran with no error outputs. Wall time was about 60 s.
6. **Checks.** No absolute paths or user or host names in the notebook. No `%pip` or `!pip` cells. Notebook size is about 64 KB. The output folder holds one PNG (about 27 KB) and one CSV (229 bytes).

## What failed and how it was fixed

- **PoreTorch is not on PyPI.** `pip index versions poretorch` found nothing, and the README says `pip install PoreTorch`. The requirement is pinned to the git commit instead of `name==x.y.z`. This is documented in the README and in the notebook.
- **First structure gave no N2 voids.** The plan's box was 12 Å with 150 atoms and a 1.8 Å minimum separation. That gives 1.73 g/cm³. The N2 probe (1.657 Å) finds zero voxels, and the geometric void has porosity 0.029.
- **Scan of box sizes.** 150 atoms with a 2.0 Å minimum separation were tried at 12, 13, 14, 15, 16 and 17 Å. The N2 probe was empty at 12–16 Å. At 17 Å it found only 148 voxels, a near-empty result. A 16 Å box (0.73 g/cm³) gives a well-populated geometric PSD, so it was used.
- **Plan deviation: main PSD probe.** The plan's main PSD used the N2 probe. With no accessible voxels, the main analysis uses the geometric void (probe radius 0). The notebook still runs N2 and reports that it finds nothing, so this result is visible.
- **Plan deviation: box and separation.** The plan allowed for 12 Å or 13 Å boxes. The final structure is 150 atoms in 16 Å with a 2.0 Å minimum separation. This is the box-enlargement fallback from the plan, with a larger separation as well.
- **`plot_psd(path=...)` saves at 300 dpi.** Checked in `poretorch/plotting.py`. The notebook passes its own axes and calls `savefig(dpi=100)`.
- **Log axis labels overlapped.** The first figure used a log x-axis over a 0–3 Å range, and the tick labels collided. The notebook now uses `log_x=False`.
- **Grid sensitivity.** The median moves from 1.45 Å (0.3 Å grid) to 1.22 Å (0.5 Å grid). This is reported in the notebook as a gotcha, not hidden.
- **Notebook-writing bug.** The first attempt at a word-count check in the build helper had a bug (it treated a list as a string). It was a check-script error only. The notebook was not affected.

## What was not done

- No comparison with the paper's MACE-MH-1 results, DFT data, or experiments. The structure is synthetic.
- No machine-learning potential and no MD were run.
- The PoreTorch test suite was not run (pytest is not installed in the scratch venv).
- No GPU run was attempted. `device="cpu"` is set explicitly in the notebook.
- The numbers in the notebook were produced on this machine. They are reproducible from the fixed seed on the pinned versions.

## Review (pass 3)

Checked against PLAN.md and the task rules:
- Executive summary is 100 words and identical in the notebook and README.
- Cell order matches the spec. Kernelspec is `python3`. There are no `%pip` or `!pip` cells, no error outputs, and one inline figure.
- No absolute paths, user or host names, or credentials in any file or notebook output.
- Sizes are fine: notebook about 62 KB, output/ holds one PNG and one CSV, and there are no stray caches or folders.
- requirements.txt includes papermill and ipykernel. The only unpinned-by-version line is poretorch, which is pinned to a git commit because it is not on PyPI. This is documented.
- I did not re-run the notebook in this pass.

Changes: none to the kit content. I deleted PLAN.md.
