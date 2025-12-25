# File Mapping

The `files` list in `metadata.yaml` lets you control which files get copied and what they're named in the user's project.

## Basic syntax

Under each item in `contents`, add a `files` list:

```yaml
contents:
  - type: template
    path: templates/my-template
    files:
      - source: template.gitignore
        target: .gitignore
```

## Two formats

**Object format** – for renaming files:

```yaml
files:
  - source: python.gitignore
    target: .gitignore
```

**String format** – when source and target are the same:

```yaml
files:
  - package.json
  - tsconfig.json
```

You can mix both formats in the same list.

## Full example

```yaml
contents:
  - type: template
    path: templates/config-files
    files:
      - source: template.gitignore
        target: .gitignore
      - source: template.env
        target: .env.example

  - type: workspace
    path: templates/node-starter
    files:
      - package.json
      - tsconfig.json
      - source: node.gitignore
        target: .gitignore
      - src/index.ts
      - src/utils.ts
```

## Subdirectories

Include the path for files in subdirectories:

```yaml
files:
  - source: src/main.tsx
    target: src/main.tsx
  - source: src/App.tsx
    target: src/App.tsx
```

## When to use file mapping

**Use it when you need to:**
- Rename files (e.g., `react.gitignore` → `.gitignore`)
- Document exactly which files the template includes
- Make the pack self-documenting

**Skip it when:**
- All files keep their original names
- The template is simple and obvious

If you omit `files`, ProjectHub copies everything from the template folder with original names.

## How it works

1. User selects a template in the wizard
2. ProjectHub reads the `files` list from `metadata.yaml`
3. Each file is copied from `source` to `target` in the project folder
4. Subdirectories are created automatically

---

**Next:** [[Pack-metadata-schema]] for the complete metadata reference
