# Release an app

This repository is the public distribution catalog. Keep source code in the app's development repository and publish installable files as GitHub Release assets so binary updates do not add to this repository's Git history.

## Release checklist

1. Build the intended production version and confirm the app's version and minimum OS requirement.
2. Sign macOS software with **Developer ID Application**, with hardened runtime and a secure timestamp.
3. Package the app in a DMG (or the platform's normal installer format). Use a clear, versioned filename such as `Yoho-Snap-1.1.dmg`.
4. Submit the finished installer to Apple's notary service. Review the result and staple the accepted ticket to the installer. Validate the staple and signature before publishing.
5. Create a Git tag using `<app-id>-v<version>`, for example `yoho-snap-v1.1`.
6. Create a GitHub Release for that tag. Use the app name and version as the release title, add user-facing changes and requirements, and attach the signed, notarized installer.
7. Update `apps/<app-id>/README.md` with the new version's direct asset link and release notes link.
8. Update the app's entry in `apps/catalog.json` with the new version, tag, asset URL, and verification status. Update the top-level app table in `README.md`.
9. Check the release page and download link in a browser while signed out, or in a private window, to confirm third parties can access the files.

## Naming and links

- Tags are product-scoped: `<app-id>-v<version>`.
- Installer names include the product and version.
- Use direct, version-pinned links in product guides and catalog entries:
  `https://github.com/rameshdura/yoho-studios-apps/releases/download/<tag>/<asset-filename>`
- Avoid a repository-wide `/releases/latest/download/` link when multiple apps share this repository; the latest release may belong to another app.
- Attach binaries to Releases rather than committing them under `apps/`.

## macOS verification

Before publishing a DMG, check that:

- the app and disk image have valid Developer ID signatures
- the notary submission status is **Accepted**
- `xcrun stapler validate <installer.dmg>` succeeds
- Gatekeeper accepts the image as **Notarized Developer ID**

Keep signing identities, app-specific passwords, API keys, and private keys out of the repository and release notes. Store credentials in Keychain or a protected secret manager.
