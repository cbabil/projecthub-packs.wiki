# Installing and Updating Packs

## Browsing Packs

Click **Marketplace** in ProjectHub's sidebar to browse available packs:

- Card gallery shows all packs from enabled marketplaces
- **Category filter chips** let you narrow by type: Frontend, Backend, Fullstack, Configuration
- Each card displays pack name, source (Official or marketplace name), description, and version
- Hover over the **info icon** on any card to see full details (technology, category, license, release date)
- Use the search bar to filter by name or description
- Click **Refresh** to fetch the latest packs

## Marketplaces

Packs come from **marketplaces**. ProjectHub supports multiple marketplaces:

- **Official Marketplace** – Built-in, contains `react-pack` and `python-pack`
- **Custom Marketplaces** – Add your team's or community pack sources

### Add a marketplace

1. Open **Settings** → **Marketplace** tab
2. In the input field below the marketplace list, enter:
   - GitHub shorthand: `owner/repo` (e.g., `acme/projecthub-packs`)
   - Or full URL: `https://github.com/owner/repo/releases/latest`
3. Click **Add**

The marketplace's packs will appear in the Marketplace gallery.

### Remove a marketplace

Click the **trash icon** next to a custom marketplace in Settings. The Official marketplace cannot be removed.

### Marketplace config file

Marketplace sources are stored in `~/.projecthub/marketplace/metadata.yml`:

```yaml
version: 1
marketplaces:
  - id: official
    name: ProjectHub Official
    url: https://github.com/cbabil/projecthub-packs/releases/latest
    isOfficial: true
    enabled: true
```

## Install a pack

1. Click **Marketplace** in the sidebar
2. Find the pack you want (use category filters or search)
3. Hover over the **info icon** to review pack details
4. Click the **download icon** on the pack card

The pack installs to `~/.projecthub/packs/<pack-name>/` and its templates appear in the wizard immediately.

## Update a pack

1. Go to the **Marketplace** page
2. Click **Refresh** to check for updates
3. Packs with updates show version info in amber (e.g., `v0.1.1 → v0.2.1`)
4. Click the download icon to update

The new version completely replaces the old one.

## Remove a pack

Click the **trash icon** on the pack card. This deletes the pack folder from your computer.

## Manual install (advanced)

If you have a pack ZIP file locally:

1. Create `~/.projecthub/packs/` if it doesn't exist
2. Unzip the pack so you have `~/.projecthub/packs/<pack-name>/metadata.yaml`
3. Click **Refresh** in the Marketplace page (or restart ProjectHub)

Make sure the ZIP root contains `metadata.yaml` directly—not nested in an extra folder.

## Troubleshooting

**Pack not appearing after install:**
- Click **Refresh** in the Marketplace page
- Restart the app
- Check that `metadata.yaml` exists in the pack folder

**"Some marketplaces failed to load" error:**
- GitHub rate limit reached—wait a few minutes and try again
- Check Settings → Marketplace for specific error details
- Verify your internet connection

**Marketplace error:**
- If one marketplace fails, others continue to work
- Check the Settings → Marketplace tab for error details

---

**Next:** [[Testing-and-quality-checks]] for validation before publishing
