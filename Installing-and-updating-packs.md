## Installing and updating packs

### From the UI (recommended)
1) Open **Settings → Packs**.
2) Enter the ZIP URL (e.g., `https://example.com/react-pack.zip` or `file:///Users/you/react-pack.zip`).
3) Click **Install pack**.
   - If the pack name already exists, it is replaced by the new version.
4) The table shows Name, Category, Version, Released On, and actions (install/update, delete).

### Manual install (fallback)
1) Create `~/.projecthub/packs` if it doesn’t exist.
2) Unzip into that folder so you have `~/.projecthub/packs/<pack-name>/metadata.yaml`.
3) Restart the app (or use the Packs tab refresh if available).

### Updating
- Reinstall the pack with a newer ZIP (same `name`, higher `version`).
- Old folder is overwritten.

### Removing
- Use the trash icon in the Packs table, or delete the folder `~/.projecthub/packs/<pack-name>/` manually.
