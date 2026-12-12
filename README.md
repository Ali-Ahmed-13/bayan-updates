# Bayan Academy updates

Public home for the update file and the manifest of the school program (أكاديمية بيان).
It holds no source code: only the update asset and `manifest.json`, which the program reads
at start-up to learn whether a newer version exists.

## The manifest

`manifest.json` always describes the newest published version:

```json
{
  "version": "0.18.21",
  "notes": "what changed, in Arabic",
  "published": "2026-12-20",
  "asset": {
    "name": "BayanUpdate-0.18.21.zip",
    "url": "https://github.com/Ali-Ahmed-13/bayan-updates/releases/download/v0.18.21/BayanUpdate-0.18.21.zip",
    "size": 60620374,
    "sha256": "…64 hex characters…"
  }
}
```

The program refuses an update whose size or SHA-256 does not match, and refuses a manifest
that carries no hash at all.

## Publishing a release

1. In the app repository, run `build-payload.ps1` (it stages the payload and writes
   `dist/BayanUpdate-<version>.zip` and `dist/RELEASE-NOTES-<version>.md`).
2. Run `publish-update.ps1 -Token <github token>` from the app repository: it creates the
   release `v<version>` here, uploads the zip, and rewrites `manifest.json` with the new
   version, size and hash.
3. Nothing else: the school's program picks the manifest up on its next start.
