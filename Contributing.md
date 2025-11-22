## Contributing packs to the shared repo

1) Fork `projecthub-packs` (or your chosen packs repo).
2) Add your pack folder under the root (e.g., `python-pack/`, `react-pack/`), following the documented schema.
3) Include a short `README.md` inside your pack describing its contents.
4) Bump the pack `version` and update `releasedOn`.
5) Zip the pack for release and, if applicable, attach it to a GitHub Release so others get a stable URL.
6) Open a PR:
   - Describe the pack’s purpose and major files.
   - Note any required minimum ProjectHub version.
   - Link to the ZIP download URL.
7) Expect review for: correct structure, clear summaries, SemVer, and working install test.

### Style guidelines
- Keep names lowercase and hyphenated: `react-pack`, `gitignore-react`, `python-workspace`.
- Use concise summaries (<100 chars) for table display.
- Prefer stable URLs for ZIPs (GitHub Releases or a CDN over raw zip in the repo).
