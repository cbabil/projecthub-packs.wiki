# Testing and Quality Checks

Run through this checklist before publishing a pack.

## Pre-publish checklist

### Metadata
- [ ] `metadata.yaml` exists at pack root
- [ ] Required fields present: `name`, `technology`, `summary`, `version`, `contents`
- [ ] `version` follows SemVer (e.g., `0.2.0`)
- [ ] All `path` entries point to existing folders under `templates/`

### Structure
- [ ] Pack folder contains: `metadata.yaml`, `README.md`, `LICENSE`, `templates/`
- [ ] No duplicate template names in the pack
- [ ] File paths are exactly what should be copied to projects

### ZIP packaging
- [ ] ZIP root contains `metadata.yaml` directly (not nested in extra folder)
- [ ] Run: `cd my-pack && zip -r ../my-pack.zip .`

### Local install test
- [ ] Install via Settings → Packs using `file:///path/to/pack.zip`
- [ ] Templates appear in the sidebar
- [ ] Create a test project and verify files are copied correctly

## Common issues

**Templates don't appear in the UI:**
- Check that `contents` in `metadata.yaml` lists all templates
- Verify `path` is relative to pack root (e.g., `templates/my-template`)
- Make sure the ZIP isn't double-nested

**YAML syntax errors:**
- Run `yamllint metadata.yaml` to catch issues
- Check for proper indentation (2 spaces)
- Ensure strings with special characters are quoted

**Files not copying correctly:**
- Verify `files` mappings have correct `source` and `target`
- Check that source files exist in the template folder

## Optional validation

```bash
# Check YAML syntax
yamllint metadata.yaml

# Verify ZIP structure
unzip -l my-pack.zip | head -20
```

The first line of `unzip -l` output should show `metadata.yaml` at the root, not inside a subfolder.

---

**Next:** [[Contributing]] for PR and release guidelines
