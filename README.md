# ETS2 Ultimate Manifest

This public repository contains release metadata only. The private application source remains in `gaming-hunter/ETS2-Ultimate`.

## Files

- `manifest.json` — current manifest document.
- `manifest.schema.json` — JSON Schema Draft 2020-12 for validating the document.

## Initial state

The three entries (`truck-protection`, `infinite-fuel`, and `ultimate-physics`) are intentionally `pending`. No version, download URL, supported ETS2 version, or SHA-256 value has been invented. The application must show that release metadata is not published and must not offer download/update actions for pending entries.

## Publishing a release

Change a mod to `published` only after the release data has been verified. Populate `latestRelease` with:

- `version`: the real release version (SemVer, for example `1.2.3`).
- `releasedAt`: the actual release time as an ISO 8601 date-time.
- `supportedGameVersions`: ETS2 versions actually tested or explicitly declared compatible.
- `package.fileName`: the actual `.scs` or `.zip` package filename.
- `package.url`: a stable HTTPS download URL.
- `package.sha256`: SHA-256 of the exact downloadable bytes (64 hexadecimal characters).
- `package.sizeBytes`: exact file size in bytes.
- `changelogUrl`: optional HTTPS release notes URL.

Use `previousReleases` for known earlier releases. Use `fallbackDownload` only when a real alternate mirror exists and is byte-identical to the primary package (same SHA-256 and size). Do not fabricate a fallback URL.

PowerShell SHA-256 example:

```powershell
Get-FileHash ".\YourModPackage.scs" -Algorithm SHA256
(Get-Item ".\YourModPackage.scs").Length
```

Use immutable/versioned release asset URLs. Do not silently replace bytes behind an existing version URL.

## Security notes

- Never put GitHub tokens, signing private keys, license secrets, or customer identifiers in this repository.
- A package SHA-256 verifies package bytes against the manifest value; it does **not** authenticate the manifest itself.
- Before enabling production downloads or updates, the application must verify an authenticated manifest signature using a public key pinned in the application. The signing private key must remain outside GitHub and outside the application binary.
- Until signature verification is implemented and tested, treat this repository as development metadata only and keep downloads/updates disabled.
