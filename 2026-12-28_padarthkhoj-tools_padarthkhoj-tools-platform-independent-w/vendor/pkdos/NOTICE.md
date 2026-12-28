# Vendored code: pkdos 0.1.0

- **Source:** `tools/pkdos-cli/src/pkdos` in the Padarthkhoj Tools repository, commit `a68e543`
  (https://github.com/CoderOnTheRoad/padarthkhoj-tools).
- **Changes:** none. Only the Python package is copied. Tests, packaging files, and examples are omitted.
- **Why vendored:** `pkdos` is not published on PyPI, so it cannot be pinned as `name==x.y.z` in `requirements.txt`.
- **Licences:** the repository `LICENSE` (copied here as `LICENSE`) is GPL-3.0. The CLI's own
  `pyproject.toml` and `README.md` say MIT. The two statements differ, and this copy keeps both
  notices. Check the upstream repository before reusing the code.
