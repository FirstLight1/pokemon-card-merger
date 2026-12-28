# Contributing to Pokémon Card Merger

Start with [the setup guide](README.md). For an issue, include the Windows version, release or source revision, file types and photo order. Use the smallest reproducible example. Report sensitive problems privately using [the security guide](SECURITY.md).

## Before a pull request

Use copies of fictional photos. Check pairing, manual names, duplicate outputs and source preservation. For a build change include the packaged smoke report.

```sh
python -m unittest discover -s tests -v
```

Keep the change focused, describe what you tested and note anything you could not verify. Update the relevant example or screenshot when behavior changes.
