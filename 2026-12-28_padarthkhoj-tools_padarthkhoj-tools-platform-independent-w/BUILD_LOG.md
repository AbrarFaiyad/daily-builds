# Build log

## What the kit is built on

- Source: Padarthkhoj Tools, commit `a68e543`, cloned for inspection to a scratch folder under the system temp directory (not kept in the build folder).
- The only Python code is the `pkdos` 0.1.0 PDOS command-line tool (`tools/pkdos-cli`). The web application is not Python and is not run here.
- `pkdos` is not on PyPI, so it cannot be pinned. Its `src/pkdos` package is vendored unchanged into `vendor/pkdos/` with `NOTICE.md` and the repository `LICENSE`.

## What I tried

1. Read `PLAN.md` and checked the existing clone and the `pkdos` sources (`commands/sum.py`, `analysis/summation.py`, `io/pdos_reader.py`, `commands/summary.py`) against the plan.
2. Created a virtual environment under the system temp directory with `/usr/bin/python3.12` and installed the planned pins: `numpy==2.5.5`, `pandas==3.1.2`, `rich==15.0.0`, `tqdm==4.70.2`, `matplotlib==3.11.2`, `papermill==2.7.0`, `ipykernel==7.4.0`, `nbformat==5.11.1`, `nbclient==0.11.0`. All installed. `requirements.txt` is `pip freeze` of that venv (67 pins, including the transitive closure).
3. Probed `pkdos` against a header-row file in the layout of the bundled multi-orbital example. The d-orbital sum returned the `pz_up` values in the `dz2` column. This is a real column-position bug and is shown in the notebook's gotchas section.
4. Wrote the notebook with a generator script kept outside the build folder, then ran it with papermill from inside the build folder.

## What failed and how it was fixed

- **First papermill run failed** at the p-orbital sum: `ValueError: Could not locate energy and ldos_up columns`. Cause: the synthetic files were written with `%e` exponent notation. `read_pdos_file` treats the first data line as a header when a token (such as `-4.00e+00`) is not a plain number, so the file was read as a header. I confirmed this with three small files (exponent, fixed-point, plain). Fix: write the synthetic files in fixed-point notation (`%.12f`). The error text contains a full path, so the gotcha cell reproduces only the exception type.
- No other failures. The second run completed with exit code 0 and no error outputs.

## Deviations from the plan

- Figures: the plan called for `matplotlib.use("Agg")`. I did not force Agg, because that suppresses the inline display the plan asked for. The default inline backend works headless under papermill, and the figure is both saved and shown.
- Headerless input files: the plan said to use a header matching the bundled example. The header-row layout triggers the d-column bug, so the demo writes headerless files in the layout the code expects. The bug is reproduced separately in the gotchas section.
- Results and gotchas text: the plan put these in pass 3. I wrote them in this pass from the real outputs, so that the notebook is complete. The review pass can change them.
- Added one code cell to the gotchas section. It reproduces the two reader bugs with small temporary files and prints only what is needed.

## Checks run on the final build

- `papermill demo.ipynb demo.ipynb --execution-timeout 600` from the build folder with the venv kept outside the build folder: exit 0, 25 cells, no error outputs, no traceback text, kernel `python3`.
- Runtime: a few seconds on CPU. No GPU or CUDA is used.
- No pip or bang cells in the notebook. The install step is a markdown cell.
- Output sizes: `demo.ipynb` about 88 KB; `output/pdos_fe_mos2.png` 38 KB (600 x 400 px); `output/pdos_sum_d.csv` 16 KB, 201 rows.
- The figure was viewed and matches the printed values (S p near -2 eV, Mo d near +1.2 eV, Fe d peak at +0.35 eV).
- Scan for absolute paths and machine details in the deliverables: done in the review pass, none found.

## Not done

- The accepted journal article could not be accessed, so no accuracy or productivity claims are made.
- The gotcha about header-row files has not been reported to the upstream maintainers.
- The two licence statements (GPL-3.0 in `LICENSE`, MIT in the CLI `pyproject.toml`) are reported, not resolved.

## Review note (pass 3)

Checked against the plan and the task rules:
- Executive summary: 94 words, identical in the first notebook cell and README.md.
- Notebook cell order, `python3` kernelspec, no `%pip`/`!pip` cells, one inline figure, no error outputs.
- Re-ran the notebook with papermill from a venv under the system temp folder (about 2 s, no errors).
- requirements.txt: all 67 lines pinned `name==x.y.z`, includes `papermill` and `ipykernel`.
- Sizes: notebook about 88 KB, output/ holds one PNG and one CSV, whole folder about 240 KB.
- Scanned notebook, README, log, requirements, vendor and CSV for absolute paths, user and host names: none found. No `__pycache__` or `.ipynb_checkpoints`.

Changed: fixed a vague line in this log. No other changes were needed. PLAN.md deleted.
