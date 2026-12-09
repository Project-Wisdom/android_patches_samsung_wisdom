# Wisdom DerpFest 17 patches

Compatibility and optimization patches for Samsung SM-P205 (`wisdom`, Linux 5.10),
based on the DerpFest 17 manifest (`b9d2d885`, synced 2026-12-08; legacy Linux
4.4.302 patches are preserved on branch `17-4.4.302`). `manifest.json` records
each project's base commit, patch SHA-256 and file count (22 projects).

Sync the Project-Wisdom `17` sources with `repo sync --recurse-submodules`.
Each patched project must be clean and at its recorded base commit.
From this repository, check and apply:

```sh
python3 apply.py --check /path/to/derpfest17
python3 apply.py --apply /path/to/derpfest17
```

Use `--project <path>` to select projects. When upstream changes, rebase
the affected patches and update `manifest.json` before applying them.
