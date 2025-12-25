# What Are Packs?

Packs are zipped bundles of templates and workspaces that ProjectHub can install directly. They live in `~/.projecthub/packs/<pack-name>/` on your computer.

## Why use packs?

- **One-click install** – No git clone, no manual copying
- **Grouped by technology** – React templates in one pack, Python in another
- **Easy updates** – Reinstall a newer version to upgrade

## Pack structure

Every pack follows this layout:

```
<pack-name>/
├── metadata.yaml      # Pack configuration
├── README.md          # Documentation
├── LICENSE            # License file
└── templates/
    ├── <template-1>/
    │   └── ...files
    └── <template-2>/
        └── ...files
```

## Current packs

### react-pack (v0.2.0)

Modern React + TypeScript development setup:

```
react-pack/
├── metadata.yaml
├── README.md
├── LICENSE
└── templates/
    ├── react-gitignore/
    │   └── react.gitignore
    └── react-workspace/
        ├── package.json
        ├── tsconfig.json
        ├── vite.config.ts
        ├── eslint.config.js
        ├── .prettierrc
        ├── index.html
        └── src/
            ├── main.tsx
            ├── App.tsx
            ├── index.css
            └── vite-env.d.ts
```

**Includes:** Vite 6, React 18.3, TypeScript 5.6, ESLint 9 (flat config), Prettier

### python-pack (v0.2.0)

Modern Python project setup:

```
python-pack/
├── metadata.yaml
├── README.md
├── LICENSE
└── templates/
    ├── python-gitignore/
    │   └── python.gitignore
    └── python-workspace/
        ├── pyproject.toml
        ├── Makefile
        ├── README.md
        └── src/
            ├── __init__.py
            └── py.typed
        └── tests/
            └── __init__.py
```

**Includes:** Python 3.11+, ruff (linting + formatting), mypy (type checking), pytest

## How packs work

1. **Author** creates a pack with templates
2. **Publish** as a GitHub release with ZIP assets and a `packs-manifest.json`
3. **Users** add the marketplace or use the official one
4. **Install** packs via Settings → Packs
5. **Update** by reinstalling a newer version (same pack name)

## Marketplaces

A **marketplace** is a GitHub repository (or URL) that hosts packs. ProjectHub supports multiple marketplaces:

- **Official Marketplace** – Built-in, always available
- **Custom Marketplaces** – Add your team's private packs or community sources

Users add marketplaces in Settings → Packs using:
- GitHub shorthand: `owner/repo`
- Full URL: `https://github.com/owner/repo/releases/latest`

To create your own marketplace, see [[Authoring-a-pack]].

```mermaid
flowchart LR
    A[Create pack] --> B[Publish release]
    B --> C[User installs]
    C --> D[Templates available]
    D --> E[Reinstall to update]
```

Packs are versioned with SemVer. When you reinstall, the new version replaces the old one completely.

---

**Next:** [[Pack-metadata-schema]] for the metadata format
