# North Browser — Releases & Updates

Official distribution repository for North Browser installers and component updates.

**Status:** Infrastructure setup. No production release or component update has been published yet.

## Distribution

- [Browser releases](https://github.com/itsheaven-dev/North-Releases/releases)
- [Component manifest example](manifests/components.example.json)
- [Release and signing policy](docs/release-policy.md)
- [Updater integration plan](docs/updater-integration.md)

## Architecture

North Browser will query a dedicated update endpoint. The endpoint will return update metadata compatible with North's Chromium component updater. GitHub Releases will host approved, signed release assets. The update endpoint is not deployed yet.

Browser binaries are built locally; the Chromium/Brave source tree is not stored in this distribution repository.

## Security

Never commit private signing keys, API keys, user data or unsigned production packages. Updates must pass signature verification using the public keys registered in North. Widevine must continue to use its authorized upstream distribution mechanism.

This repository does not grant rights to third-party software. License notices and any required corresponding source information must accompany distributed binaries.

## Availability

No installers are currently available. Do not treat example manifests as live update metadata.
