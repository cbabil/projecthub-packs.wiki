## Pack metadata schema (`metadata.yaml` at pack root)

```yaml
name: react-pack            # required, unique folder-friendly name
version: 0.1.0              # required, SemVer
summary: React-focused assets including workspace and config templates
category: react             # optional high-level tech tag
releasedOn: 2025-11-20      # optional ISO date, shown as “Released On”
maintainer: you@example.com # optional contact
license: MIT                # optional
minAppVersion: 1.0.0        # optional; warn if ProjectHub is older
```

## Template metadata schema (`templates/<category>/<template>/metadata.yaml`)

```yaml
name: react-workspace
version: 0.1.0
summary: Starter React workspace with Vite + Vitest
category: workspaces        # drives grouping in UI (e.g., configuration, workspaces)
files:                      # optional explicit file list; all files are copied regardless
  - .gitignore
  - package.json
defaultLibraries: []        # optional, reserved for future library auto-select
```

**Required fields:** `name`, `version`.  
**Recommended:** `summary`, `category`, `releasedOn`.  
All other files inside a template folder are copied into the destination project when that template is selected.

→ Next: [[Authoring-a-pack]] for the step-by-step guide.
