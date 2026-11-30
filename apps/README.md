# App directory

Each published product gets a stable, lowercase ID and its own folder:

```
apps/
  <app-id>/
    README.md       # user-facing product and installation guide
    assets/         # optional small product images or screenshots
  catalog.json      # machine-readable release index
```

Publish installers as assets attached to GitHub Releases rather than committing binaries here. Use a separate release tag per product and version, following `<app-id>-v<version>` (for example, `yoho-snap-v1.0`). Keep the product guide and catalog entry current whenever a new version is published.
