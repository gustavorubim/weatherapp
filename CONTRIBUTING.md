# Contributing to RadarVault

This repository is a local research utility. Contributions that improve reproducibility, documentation, tests, and small well-scoped fixes are welcome.

1. Open an issue to discuss significant changes; describe the observed problem, expected behavior, and a reproducible example.
2. Work from the default branch in a separate branch. Keep changes focused and avoid committing generated output, local paths, credentials, or large data/model files.
3. Run the applicable local checks before opening a pull request:

```sh
python -m pip install -r requirements.txt
python -m pytest -q tests/test_dedupe.py tests/test_catalog.py tests/test_frame_codec.py tests/test_cache_cli.py tests/test_wms_helpers.py tests/test_retention.py
```

4. In the pull request, explain the change, what was tested, what remains unverified, and any implications for data, models, or third-party materials. Link to source references when appropriate.

Use tiny synthetic fixtures, do not make live NOAA requests for routine tests, and keep archives out of PRs.

Do not treat experimental results as production guarantees. Preserve prior results and attribution rather than silently replacing them.
