# ProjectHub Packs

Packs are ready-to-install bundles of templates and workspaces for ProjectHub. Install them with one click from the Marketplace—no git required.

This is the **official marketplace**—it's built into ProjectHub by default. You can also [[Authoring-a-pack#creating-your-own-marketplace|create your own marketplace]] to host private or team packs.

## Get started

1. **[[Installing-and-updating-packs|Install a pack]]** from the Marketplace in the sidebar
2. **[[What-are-packs|Learn how packs work]]** and what's inside them
3. **[[Authoring-a-pack|Create your own pack]]** or marketplace to share templates

## Available packs

| Pack | Category | Version | What's inside |
|------|----------|---------|---------------|
| **react-pack** | Frontend | 0.2.1 | React + TypeScript + Vite workspace, gitignore |
| **python-pack** | Backend | 0.2.1 | Python 3.11+ workspace with ruff, mypy, pytest |

## Quick start for contributors

1. Copy an existing pack as a starting point
2. Edit `metadata.yaml` with your pack details
3. Add templates under `templates/`
4. Zip and test-install locally
5. Open a PR to the projecthub-packs repo

## Learn more

- [[Pack-metadata-schema|Metadata schema]] – Required and optional fields
- [[File-Mapping|File mapping]] – Rename files during install
- [[Examples|Pack examples]] – Current pack structures
- [[Testing-and-quality-checks|Testing]] – Validate before publishing
- [[Contributing|Contributing guide]] – PR and release process
