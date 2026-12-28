# Packaging for Windows

The [v0.1.1 release](https://github.com/FirstLight1/pokemon-card-merger/releases/tag/v0.1.1) reduced the executable from 432.9 MB to 272.1 MB (37.1%). The build excludes unused libraries and duplicate DLLs while keeping the original PyTorch detector. It includes `findCard.pt` and the reference database. The unused name detector and OCR models stay outside the executable.

On Windows, install dependencies with `uv sync`, then run:

```sh
uv run --with pyinstaller pyinstaller --clean --noconfirm pokemon-card-merger.spec
```

The standalone executable is written to `dist/PokemonCardMerger.exe`. Use a CPU-only PyTorch installation to avoid bundling unnecessary CUDA libraries. To check the packaged UI, detector inference, and reference matching, run `PokemonCardMerger.exe --smoke-test report.json` and inspect the report.

Keep the [icon assets](../assets) beside `ui.py`. Test a known front and back, a missing photo, manual naming and a duplicate output name on copies. Verify the source files remain when cleanup is disabled. Publish the exact tested executable with its SHA-256 checksum and runtime requirements.

The [early design proposal](history/plan.md) explored embedding matching. See [the README](../README.md) for the actual pipeline.
