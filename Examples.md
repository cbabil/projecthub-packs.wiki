## Examples

### python-pack (workspace + config)
```
python-pack/
  metadata.yaml
  templates/
    workspaces/
      python-workspace/
        metadata.yaml
        pyproject.toml
        src/main.py
        README.md
        .gitignore
    configuration/
      gitignore-python/
        metadata.yaml
        .gitignore
```

Key points:
- Category `workspaces` for the main starter; `configuration` for supporting files.
- `.gitignore` lives inside the template folder; it will be copied to the project root on apply.

### react-pack (workspace + config)
```
react-pack/
  metadata.yaml
  templates/
    workspaces/
      react-workspace/
        metadata.yaml
        package.json
        src/main.tsx
        src/App.tsx
        public/index.html
    configuration/
      gitignore-react/
        metadata.yaml
        .gitignore
```

Both packs demonstrate the recommended structure and metadata placement. Use them as scaffolds for new technologies: duplicate a pack, adjust metadata, replace template files, bump `version`, and republish.
