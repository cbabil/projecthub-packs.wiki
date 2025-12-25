# Pack Examples

Use these as reference when creating your own packs.

## react-pack (v0.2.0)

Modern React + TypeScript workspace with Vite, ESLint 9, and Prettier.

### Structure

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
        ├── .prettierignore
        ├── index.html
        └── src/
            ├── main.tsx
            ├── App.tsx
            ├── index.css
            └── vite-env.d.ts
```

### metadata.yaml

```yaml
name: react-pack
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
      - source: eslint.config.js
        target: eslint.config.js
      - source: .prettierrc
        target: .prettierrc
      - source: .prettierignore
        target: .prettierignore
      - source: index.html
        target: index.html
      - source: src/main.tsx
        target: src/main.tsx
      - source: src/App.tsx
        target: src/App.tsx
      - source: src/index.css
        target: src/index.css
      - source: src/vite-env.d.ts
        target: src/vite-env.d.ts
version: 0.2.0
license: MIT
compatibility: "ProjectHub >=1.0"
maintainer: "ProjectHub Team <maintainers@projecthub.dev>"
tags: [react, typescript, vite, eslint, prettier]
```

---

## python-pack (v0.2.0)

Modern Python workspace with ruff, mypy, and pytest.

### Structure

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
        ├── src/
        │   ├── __init__.py
        │   └── py.typed
        └── tests/
            └── __init__.py
```

### metadata.yaml

```yaml
name: python-pack
technology: python
summary: Modern Python workspace with ruff, mypy, and pytest
contents:
  - type: template
    path: templates/python-gitignore
    files:
      - source: python.gitignore
        target: .gitignore
  - type: workspace
    path: templates/python-workspace
    files:
      - source: pyproject.toml
        target: pyproject.toml
      - source: Makefile
        target: Makefile
      - source: README.md
        target: README.md
      - source: src/__init__.py
        target: src/__init__.py
      - source: src/py.typed
        target: src/py.typed
      - source: tests/__init__.py
        target: tests/__init__.py
version: 0.2.0
license: MIT
compatibility: "ProjectHub >=1.0"
maintainer: "ProjectHub Team <maintainers@projecthub.dev>"
tags: [python, ruff, mypy, pytest]
```

---

## Creating your own pack

1. Copy one of these packs as a starting point
2. Update `metadata.yaml` with your pack details
3. Replace template files with your own
4. Bump the version
5. Test-install locally before publishing

---

**Next:** [[Home]] to return to the start
