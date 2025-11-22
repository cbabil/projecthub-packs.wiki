## What are packs?

Packs are zipped bundles of reusable assets (templates, libraries, configs) that ProjectHub can install without git. They live locally in `~/.projecthub/packs/<pack-name>/`.

### Why packs?
- Ship curated starter content without requiring git.
- Keep templates grouped by technology or purpose (e.g., `react-pack`, `python-pack`).
- Allow users to add/remove/update content from Settings → Packs with a single URL.

### High-level structure
```
<pack-name>/
  metadata.yaml          # required metadata for the pack
  templates/
    <category>/
      <template-name>/
        metadata.yaml    # required for each template
        files...         # anything to copy into a project
  libraries/             # reserved for future library assets (optional today)
```

### Lifecycle
1) Author pack locally → 2) Package as ZIP → 3) Distribute URL → 4) User installs via Settings → Packs → “Install pack”.

Packs are versioned. Users can reinstall a newer ZIP to upgrade; the newer version replaces the existing pack folder.
