# Yoho Studios Apps

Official downloads, product guides, and release notes for apps from Yoho Studios.

## Apps

| App | Platform | Requirements | Download |
| --- | --- | --- | --- |
| [YOHO Snap](apps/yoho-snap/README.md) | macOS | macOS 15 or later | [YOHO Snap 1.0 DMG](https://github.com/rameshdura/yoho-studios-apps/releases/download/yoho-snap-v1.0/Yoho-Snap-1.0.dmg) |
| [CloseWin](apps/closewin/README.md) | macOS (Intel and Apple silicon) | macOS 15.8 or later | [CloseWin 1.0 DMG](https://github.com/rameshdura/yoho-studios-apps/releases/download/closewin-v1.0/CloseWin-1.0-universal-2026-10-16.dmg) |

All installers are published as assets on the app's GitHub Release. Download the DMG, open it, then drag the app to **Applications**. Read the app guide for setup and permissions.

## Repository layout

- `apps/<app-id>/README.md`: product overview, requirements, install and setup guide
- `apps/catalog.json`: machine-readable app and current release catalog
- `guides/ADD_AN_APP.md`: how to add a product
- `guides/RELEASING.md`: build, sign, notarize, and publish a release
- GitHub Releases: versioned installers and release notes; binary installers are kept out of Git history

## Downloads and trust

Download releases only from this repository. macOS apps distributed outside the Mac App Store should be signed with Developer ID and notarized. Each app guide lists its permissions and minimum OS version.
