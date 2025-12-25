# Contributing to ProjectHub Packs

We welcome new packs. Follow this guide to contribute.

## Before you start

- Read through the [[Examples]] to understand pack structure
- Use kebab-case for folder and file names
- Contribute complete packs (not standalone templates)

## Pack requirements

Every pack needs:

```
my-pack/
├── metadata.yaml    # Required: pack configuration
├── README.md        # Required: documentation
├── LICENSE          # Required: MIT or Apache-2.0 preferred
└── templates/       # Required: your templates
```

## metadata.yaml format

```yaml
name: my-pack
technology: node
summary: Description of what this pack provides
contents:
  - type: template
    path: templates/my-template
  - type: workspace
    path: templates/my-workspace
version: 0.1.0
license: MIT
maintainer: "Your Name <email@example.com>"
tags: [node, config]
```

Required fields: `name`, `technology`, `summary`, `contents`, `version`

## Pull request process

1. **Fork and branch** the projecthub-packs repo
2. **Add your pack** under `packs/<pack-name>/`
3. **Test locally** – zip and install via Settings → Packs
4. **Open a PR** with:
   - What the pack contains
   - Version number
   - Screenshot or description of your test install
5. **Address review feedback**
6. **Merge and release** – maintainers create the release with ZIP assets

## Quality gates

PRs must pass:

- **Metadata lint** (hard gate) – validates `metadata.yaml` structure
- **Link/spell checks** (soft gate) – fix unless there's a good reason not to

## Updating existing packs

1. Bump `version` in `metadata.yaml`
2. Update `releasedOn` if you use it
3. Update the README if contents changed
4. Open a PR with the changes

## Issue templates

Use these when opening issues:

- **New pack request** – propose a new pack idea
- **Bug** – report problems with existing packs
- **Doc fix** – suggest wiki or README improvements

## Style guidelines

- Keep READMEs concise: purpose, contents, usage, compatibility
- Use MIT or Apache-2.0 licenses
- Keep metadata in sync with actual files

## Code of Conduct

By participating, you agree to follow our [Code of Conduct](../CODE_OF_CONDUCT.md).

---

**Next:** [[Examples]] for pack structure reference
