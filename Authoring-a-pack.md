# Authoring a Pack

Follow these steps to create and publish your own pack.

## 1. Create the folder structure

Start with this layout:

```
my-pack/
├── metadata.yaml
├── README.md
├── LICENSE
└── templates/
    └── my-template/
        └── ...your files
```

Or copy an existing pack (`react-pack` or `python-pack`) and modify it.

## 2. Write the metadata

Create `metadata.yaml` at the pack root:

```yaml
name: my-pack
technology: node
summary: My custom templates for Node.js projects
contents:
  - type: template
    path: templates/my-template
    files:
      - source: myconfig.json
        target: config.json
version: 0.1.0
license: MIT
maintainer: "Your Name <you@example.com>"
tags: [node, config]
```

See [[Pack-metadata-schema]] for all available fields.

## 3. Add your templates

Put template files under `templates/<template-name>/`. Each template gets its own folder.

- Use `type: template` for single-file or small config drops
- Use `type: workspace` for full starter projects

List every template in `contents` with its `path` relative to the pack root.

## 4. Test locally

Package and install to verify everything works:

```bash
cd my-pack
zip -r ../my-pack.zip .
```

In ProjectHub:
1. Go to **Settings** → **Packs**
2. Use a local file URL: `file:///path/to/my-pack.zip`
3. Verify templates appear in the project wizard

## 5. Publish

**Option A: GitHub release (recommended)**

1. Fork or branch the `projecthub-packs` repo
2. Add your pack under `packs/my-pack/`
3. Open a PR with:
   - Summary of what the pack contains
   - Version number
   - Proof you tested the install locally
4. After merge, create a release with the pack ZIP attached

**Option B: Self-host**

1. Host your pack ZIP on any web server
2. Share the direct download URL
3. Users paste the URL in Settings → Packs

## Version updates

When you update a pack:

1. Bump the `version` in `metadata.yaml`
2. Update `releasedOn` if you use it
3. Create a new release with the updated ZIP

Users reinstall to get the new version—it replaces the old one.

## Checklist

Before publishing, verify:

- [ ] `metadata.yaml` has all required fields (`name`, `technology`, `summary`, `version`, `contents`)
- [ ] All `path` entries in `contents` point to existing folders
- [ ] ZIP root contains `metadata.yaml` (not nested)
- [ ] Local test install works
- [ ] Templates appear in the wizard

---

## Creating Your Own Marketplace

A **marketplace** is a GitHub repository that hosts multiple packs. Users can add your marketplace to ProjectHub and browse all your packs.

### Marketplace structure

Your marketplace repository needs:

```
my-marketplace/
├── packs/
│   ├── pack-a/
│   │   ├── metadata.yaml
│   │   ├── README.md
│   │   ├── LICENSE
│   │   └── templates/
│   └── pack-b/
│       └── ...
└── README.md
```

### Publishing as a marketplace

1. **Create GitHub releases** with:
   - One ZIP file per pack (e.g., `pack-a.zip`, `pack-b.zip`)
   - A `packs-manifest.json` file listing all packs

2. **Generate `packs-manifest.json`**:

```json
{
  "packs": [
    {
      "name": "pack-a",
      "description": "Description of pack A",
      "version": "1.0.0",
      "technology": "node",
      "license": "MIT",
      "filename": "pack-a.zip",
      "checksum": "sha256:abc123..."
    },
    {
      "name": "pack-b",
      "description": "Description of pack B",
      "version": "1.0.0",
      "technology": "python",
      "license": "MIT",
      "filename": "pack-b.zip",
      "checksum": "sha256:def456..."
    }
  ]
}
```

3. **Attach to release**: Upload the manifest and all pack ZIPs to a GitHub release.

### How users add your marketplace

Users add your marketplace in ProjectHub:

1. Open **Settings** → **Packs**
2. Enter `owner/repo` (e.g., `acme/projecthub-packs`)
3. Click **Add**

Your packs appear alongside packs from other marketplaces, with a **Source** column showing where each pack comes from.

### Manifest generation tips

Generate checksums with:

```bash
shasum -a 256 pack-a.zip
# Output: abc123...  pack-a.zip
```

Consider automating manifest generation in CI/CD when you create releases.

---

**Next:** [[Installing-and-updating-packs]] to see how users install your pack
