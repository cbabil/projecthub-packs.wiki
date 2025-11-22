## Testing & quality checks

Use this lightweight checklist before publishing:

- ✅ `metadata.yaml` at pack root has `name` and `version`.
- ✅ Each template has its own `metadata.yaml` with `name`, `version`, `category`, `summary`.
- ✅ No duplicate template names inside the same pack.
- ✅ File paths inside templates are exactly what should be copied to a project.
- ✅ ZIP root contains `metadata.yaml` (not nested in an extra folder).
- ✅ Try installing locally via Settings → Packs using the ZIP URL.
- ✅ Open Templates sidebar and confirm categories and names render correctly.
- ✅ Optional: run `yamllint` or `yq` locally to catch syntax issues.

If something fails to appear in the UI, re-check:
- Folder layout (must be `templates/<category>/<template>/...`).
- YAML keys spelling.
- That the ZIP isn’t double-nested (common cause).
