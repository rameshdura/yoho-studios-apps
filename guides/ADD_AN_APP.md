# Add an app to the catalog

Use this checklist when Yoho Studios publishes another app.

## 1. Choose a stable app ID

Use a short lowercase kebab-case ID, such as `yoho-calendar`. Keep it stable across versions; it becomes the app's folder name and release-tag prefix.

## 2. Add the product guide

Create `apps/<app-id>/README.md` with:

- a plain-language description
- supported platforms and minimum OS versions
- the current download link and release notes link
- installation and first-run steps
- required permissions, what they enable, and where users can change them
- links to privacy information and support

Add small images under `apps/<app-id>/assets/` only when they help users identify or install the app.

## 3. Add a catalog entry

Add the app to `apps/catalog.json`. Keep its version, release tag, direct asset URLs, platform requirements, notarization status, and guide path aligned with its published release.

## 4. Publish the first release

Follow [RELEASING.md](RELEASING.md). Use a product-specific tag such as `<app-id>-v1.0`; do not use the repository-wide `latest` URL for app-specific download links because it follows the most recently published release of any app.
