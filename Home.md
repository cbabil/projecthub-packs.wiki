## Welcome
ProjectHub Packs are ZIP-deliverable bundles of templates (and soon libraries) that users can install with one URL—no git required. This wiki shows you how to design, build, test, and publish packs so teams can spin up projects fast and consistently.

## TL;DR quick start
1) Copy `react-pack` or `python-pack` as a scaffold.  
2) Edit `metadata.yaml` (pack + each template), set `name`, `version`, `summary`, `category`, `releasedOn`.  
3) Drop your files under `templates/<category>/<template>/`.  
4) `zip -r ../my-pack.zip .` (ZIP root must contain `metadata.yaml`).  
5) Install via ProjectHub → Settings → Packs → paste the ZIP URL → **Install pack**.  

## Key concepts at a glance
- **Pack**: a top-level bundle with its own `metadata.yaml`, versioned via SemVer.
- **Template**: a ready-to-copy folder inside a pack, grouped by `category` (e.g., `workspaces`, `configuration`, or custom).
- **Installation**: replaceable—reinstalling a newer version overwrites the old pack with the same `name`.
- **Location**: packs live at `~/.projecthub/packs/<pack-name>/`.

## Recommended workflow
1. Design your pack (categories, templates, file layout).  
2. Fill out metadata (pack + template) and keep summaries concise.  
3. Package to ZIP and test-install locally.  
4. Publish the ZIP URL (GitHub Release or static host).  
5. Bump `version` and `releasedOn` for every change; re-publish.  

## Wiki map
- [[What are packs?]] — concept, folder layout, lifecycle.
- [[Pack metadata schema]] — required/optional fields in `metadata.yaml`.
- [[Authoring a pack]] — step‑by‑step to build, version, and package.
- [[Installing & updating packs]] — how end‑users add or refresh packs.
- [[Testing & quality checks]] — quick verification checklist.
- [[Contributing]] — proposing packs to the shared repo.
- [[Examples]] — reference layouts for python-pack and react-pack.
