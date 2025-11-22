## What are packs?

Packs are zipped bundles of reusable assets (templates, libraries, configs) that ProjectHub can install without git. They live locally in `~/.projecthub/packs/<pack-name>/`.

### Why packs?
- Ship curated starter content without requiring git.
- Keep templates grouped by technology or purpose (e.g., `react-pack`, `python-pack`).
- Allow users to add/remove/update content from Settings → Packs with a single URL.

### High-level structure (example: current `python-pack`)
```
python-pack/
  metadata.yaml          # pack metadata incl. contents list
  README.md
  LICENSE
  templates/
    python-workspace/    # workspace starter
      pyproject.toml
      src/__init__.py
      tests/__init__.py
    python-gitignore/    # configuration snippet
      python.gitignore
```

Notes:
- The pack `metadata.yaml` lists entries under `contents` with `type` (template/workspace) and `path`.
- Per-template `metadata.yaml` is optional today; the example pack keeps metadata centralized in the pack root.
- The layout is flexible enough to add more template folders alongside these. Add them to `contents` when you include new ones.


### Lifecycle
1) Author pack locally → 2) Package as ZIP → 3) Distribute URL → 4) User installs via Settings → Packs → “Install pack”.

Packs are versioned. Users can reinstall a newer ZIP to upgrade; the newer version replaces the existing pack folder.


→ Next: [[Pack-metadata-schema]] for required and optional fields.