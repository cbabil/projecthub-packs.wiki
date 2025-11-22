## Authoring a pack (step-by-step)

1) **Create the folders**
```
react-pack/
  metadata.yaml
  templates/
    workspaces/
      react-workspace/
        metadata.yaml
        ...files...
    configuration/
      gitignore-react/
        metadata.yaml
        .gitignore
```

2) **Write pack metadata** in `react-pack/metadata.yaml` using the schema.

3) **Add templates**
   - Each template gets its own folder and `metadata.yaml`.
   - Put the files exactly as you want them copied into the user’s project (subfolders are preserved).
   - Set `category` to control grouping in the UI (`workspaces`, `configuration`, or a custom value).

4) **Versioning**
   - Use SemVer (e.g., 0.1.0). Bump when contents change.
   - Update `releasedOn` when publishing.

5) **Quick local validation**
   - Ensure required fields exist (name, version) in both pack and template metadata.
   - Check there are no duplicate template names inside the pack.
   - Optional: run `yamllint` if you use it locally.

6) **Package**
```
cd react-pack
zip -r ../react-pack.zip .
```
   - The ZIP root should contain `metadata.yaml`, `templates/`, etc. (no extra top-level folder).

7) **Test install**
   - In ProjectHub: Settings → Packs → paste file URL (`file:///.../react-pack.zip`) or host URL → Install pack.
   - Verify templates appear under Templates sidebar grouped by category.

8) **Publish**
   - Host the ZIP (GitHub releases, static file host, S3, etc.).
   - Share the URL; users can reinstall to update.
