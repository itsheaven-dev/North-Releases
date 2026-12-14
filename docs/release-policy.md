# Release and signing policy

## Before publication

1. Build the approved version locally from a recorded source revision.
2. Record component ID, version, target platform, signing public key identity, asset size and SHA-256.
3. Sign North-owned component packages using the format and key expected by North's component installer (CRX3 where applicable). Keep private signing keys offline.
4. Verify the signed package using the browser's normal verification path. Never disable signature or identity verification.
5. Publish validated assets to a versioned GitHub Release. Do not replace already published assets in place.
6. Publish update metadata only after the assets are available and verified.
7. Test on an isolated profile, including tampered packages, incorrect signatures, failed downloads and interrupted updates.

Browser installers need a separate authenticated update and code-signing process. A SHA-256 checksum alone is not proof of authenticity. Do not publish third-party binaries without checking distribution rights, notices and source obligations. Keep Widevine on its authorized upstream path.

## Access

Public repository assets are publicly downloadable, including prereleases. Use a separate authenticated distribution channel if a closed alpha requires restricted access. Restrict repository write access and protect release credentials. Never store secrets here.
