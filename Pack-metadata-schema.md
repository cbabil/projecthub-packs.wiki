# Pack Metadata Schema

Every pack needs a `metadata.yaml` file at its root. This file tells ProjectHub what's in the pack and how to install it.

## Required fields

| Field | Description |
|-------|-------------|
| `name` | Pack folder name (kebab-case, e.g., `react-pack`) |
| `technology` | Display tag for filtering (e.g., `react`, `python`) |
| `summary` | Brief description shown in the UI |
| `version` | SemVer version (e.g., `0.2.0`) |
| `contents` | List of templates/workspaces in the pack |

## Recommended fields

| Field | Description |
|-------|-------------|
| `category` | Pack category for filtering: `Frontend`, `Backend`, `Fullstack`, `Configuration`, or `Other` |
| `license` | License type (MIT, Apache-2.0) |
| `compatibility` | ProjectHub version requirement |
| `maintainer` | Contact name and email |
| `tags` | Keywords for search/filtering |
| `releasedOn` | Release date (shown in UI) |

## Example

```yaml
name: react-pack
category: Frontend
technology: react
summary: Modern React + TypeScript workspace with Vite, ESLint, and Prettier
contents:
  - type: template
    path: templates/react-gitignore
    files:
      - source: react.gitignore
        target: .gitignore
  - type: workspace
    path: templates/react-workspace
    files:
      - source: package.json
        target: package.json
      - source: tsconfig.json
        target: tsconfig.json
      - source: vite.config.ts
        target: vite.config.ts
version: 0.2.0
license: MIT
compatibility: "ProjectHub >=1.0"
maintainer: "ProjectHub Team <maintainers@projecthub.dev>"
tags: [react, typescript, vite, eslint, prettier]
```

## Contents structure

Each item in `contents` needs:

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | Either `template` or `workspace` |
| `path` | Yes | Folder path relative to pack root |
| `files` | No | Source→target file mappings |

**Types:**
- `template` – Single-file or small config drops (gitignore, eslintrc)
- `workspace` – Full starter projects with multiple files

**Paths:**
- Must be relative to the pack root
- Must point to folders under `templates/`
- Must exist in the ZIP when published

## File mappings

The `files` list lets you rename files during install. See [[File-Mapping]] for full syntax.

```yaml
files:
  - source: react.gitignore    # File in template folder
    target: .gitignore          # Name in user's project
```

If you omit `files`, ProjectHub copies all files from the template folder with their original names.

## Release manifest

When you publish a release, the workflow generates `packs-manifest.json` automatically. This manifest lets ProjectHub show pack details without downloading ZIPs.

```json
{
  "version": "v0.2.0",
  "packs": [
    {
      "id": "react-pack",
      "name": "React Pack",
      "description": "Modern React + TypeScript workspace...",
      "version": "0.2.0",
      "technology": "react",
      "license": "MIT",
      "zip": "react-pack.zip",
      "checksum": "sha256:..."
    }
  ]
}
```

Don't edit the manifest by hand—keep your `metadata.yaml` accurate and the workflow handles the rest.

---

**Next:** [[Authoring-a-pack]] for step-by-step instructions
