# Pokémon Card Merger

Turn a folder of front and back photographs into named, side-by-side PNGs. The Windows app suggests a name from each front photo. Review the pairs, correct any mistakes and export the ones you want.

[Download for Windows](https://github.com/FirstLight1/pokemon-card-merger/releases/latest) · [Watch the review steps](docs/images/review.mp4) · [View the exported PNG](docs/images/Daybreak_01.png)

![A manually named demo card in the review workspace, ready to export](docs/images/review.png)

*The walkthrough uses a fictional card and manual naming. It shows review and export, without testing the recognition model.*

## First batch

> [!IMPORTANT]
> **Delete input photos after successful export** is checked by default. It permanently deletes eligible originals. Start with copies and uncheck it to keep your photographs.

1. Download `PokemonCardMerger.exe` from [Releases](https://github.com/FirstLight1/pokemon-card-merger/releases). Compare `Get-FileHash .\PokemonCardMerger.exe -Algorithm SHA256` with the release's `SHA256SUMS.txt`. The executable is unsigned, so Windows may show a SmartScreen warning. No separate Python or GPU installation is required.
2. Put photos in numeric order, alternating front and back. For example, `01.jpg` and `02.jpg` form the first pair, followed by `03.jpg` and `04.jpg`. Supported formats include JPEG, PNG, WebP, BMP and TIFF.
3. Choose that folder. Complete readable pairs with recognized names can be confirmed automatically. Look through the queue, particularly after a missing photo. Swap sides, replace a back, skip a pair or edit the name and confirm again.
4. Choose a **different output folder**, check the deletion option and export. Inspect the results before closing. Review progress only lasts for this session.

Exports use full-resolution, orientation-corrected images aligned at the top. Shorter sides get white padding. Names preserve Japanese characters. An existing `Daybreak_01.png` results in `Daybreak_01_1.png`. Failed or skipped pairs and replacement photos outside the input folder are retained.

## How names are suggested

```mermaid
flowchart LR
    A[Ordered photos] --> B[Front and back pairs]
    B --> C[YOLO front crop]
    C --> D[Local image hash lookup]
    D --> E[Review or rename]
    B --> E
    E --> F[Full resolution PNG]
```

The [detector](recognize_image.py) uses `findCard.pt`. The [worker](recognition_backend.py) caches the reference hashes supplied by [TCG Card Recognizer](https://github.com/FirstLight1/tcg-card-recognizer). The nearest candidate can be wrong, especially for similar printings. If recognition is unavailable, enter a name manually. Export uses the displayed name. For packaged app errors check `%LOCALAPPDATA%\PokemonCardMerger\app.log`.

## Development

Use Git, Python 3.12 and [uv](https://docs.astral.sh/uv/).

```sh
git clone https://github.com/FirstLight1/pokemon-card-merger.git
cd pokemon-card-merger
uv sync --locked
uv run ui.py
uv run python -m unittest discover -s tests -v
```

On headless Linux set `QT_QPA_PLATFORM=offscreen` for tests. The UI tests use fixtures. A release still needs a packaged detector smoke test.

[Windows packaging](docs/build.md) · [Release history](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Report a security issue](SECURITY.md)
