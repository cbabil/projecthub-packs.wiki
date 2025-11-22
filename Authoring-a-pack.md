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

8) **Publish (recommended flow)**
   - Create a branch in `projecthub-packs` (or your shared packs repo) and commit the pack folder changes with a SemVer bump and updated `releasedOn`.
   - Open a PR and include: summary of changes, pack version bump, and proof of a local install test.
   - After the PR merges, create a Release tagged with the new version (e.g., `python-pack-0.2.0`) and attach the pack ZIP as an asset (or let CI build/attach it).
   - Use the Release asset URL as the canonical install link. Users paste this ZIP URL in Settings → Packs; reinstalling a newer ZIP upgrades the pack.
