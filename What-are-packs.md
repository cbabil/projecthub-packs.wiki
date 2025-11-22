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


### Lifecycle (flow)
1) Author pack locally.  
2) Create a branch in `projecthub-packs`, add your pack folder, open a PR for review (structure, metadata, SemVer, install test).  
3) After merge, cut a release and attach the pack ZIP (or publish manually) to provide a stable download URL.  
4) Users install via ProjectHub → Settings → Packs → paste the release ZIP URL → **Install pack**.  
5) Update cycle: bump `version` and `releasedOn`, repeat steps 2–4; reinstalling replaces the existing pack.  

Workflow diagram (Mermaid):
```mermaid
%%{init: {'flowchart': {'curve': 'basis'}, 'theme': 'dark', 'themeVariables': {'fontSize': '16px'}}}%%
flowchart TB
    A[Author locally] --> B[Branch & PR in projecthub-packs]
    B --> C[Review & Approve]
    C --> D[Merge to main]
    D --> E[Release with pack ZIP asset]
    E --> F[User installs via Settings → Packs → ZIP URL]
    F --> G[Reinstall with newer ZIP to update]
```

Packs are versioned. Users can reinstall a newer ZIP to upgrade; the newer version replaces the existing pack folder.


→ Next: [[Pack-metadata-schema]] for required and optional fields.
