# Southern Indiana Lore v1.1.0

> **DRAFT. Do not publish yet.** The size, hash and commit below are placeholders until the signed APK is built, and this
> version has not been tried on a phone. See [RELEASING.md](RELEASING.md) for how to build, sign and check it, then fill
> in the blanks, try the update on a phone, and delete this box.

Six new places to visit, two better-sourced entries, and updated app libraries.

## Download

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| `SouthernIndianaLore-1.1.0-release.apk` | (fill in) | (fill in) |

Requires Android 7.0 or newer. The APK is signed by **Alex Shade Productions** with the same key as v1.0.0 and v1.0.1, so
it installs over them. The signer certificate's SHA-256 must be
`42aa4c27c07c3afbf4e98e048d37f5e3febe061d6a34532d1fb99cecab761a41`. To check your download, compare its SHA-256 with the
table above:

```powershell
# Windows PowerShell
Get-FileHash .\SouthernIndianaLore-1.1.0-release.apk -Algorithm SHA256
```

```bash
# Linux or macOS
sha256sum SouthernIndianaLore-1.1.0-release.apk
```

The [v1.0.0 notes](RELEASE_NOTES_v1.0.0.md) also show how to check the signer with `apksigner`.

## What changed in the Android app

- **Lore pack 1.13.0: six new sites, for 58 in 18 counties.**
  - *West Baden Springs Hotel*, *Lincoln Boyhood National Memorial*, *Angel Mounds* and *Lanier Mansion*: **Official
    Source** for their confirmed national designations.
  - *Grouseland* and *Pigeon Roost Memorial*: **Plausible**, because sources disagree on some details.
- **Two entries that were Unverified are now Plausible.**
  - *Milltown Blue River Bridge*: a second source confirms the 1862 covered bridge and the 1913 truss.
  - *Greenville Mineral Springs & Lost Resort* is now **Greenville & the Fire of 1908**, rewritten around the town's
    historical marker. The resort story had no source and is kept only as a labeled local telling.
- Two entries are still Unverified: *Falling Run Phantom Trestle* and *Twelve Mile Island Steamboat Wrecks*.
- Updated libraries (Jetpack Compose and Room). Screens may look or behave slightly differently from v1.0.1.
- Full details: [VERIFICATION_LOG.md](VERIFICATION_LOG.md).

## The web atlas (separate from this download)

The [web atlas](https://wommper1.github.io/southern-indiana-lore/) is published on its own and is not part of the APK.
Since v1.0.1 it has gained a street map that can be saved for offline use, driving tours, saved sites and visit notes,
narrator voices, sharing and QR codes, and a plainer layout. See [CHANGELOG.md](../CHANGELOG.md). Those features are not
in the Android app.

## Updating from v1.0.1

Install the new APK over the old one. When the lore pack changes, the app replaces only its own sites and is built to
leave your journal entries and custom sites alone. That comes from reading the code; **updating to this version has not
been tested on a phone**. Export a dossier first if you want a backup; the app does not back up your data.

## Known limitations

The history is only partly confirmed (most entries are Plausible, and two are Unverified), the map is a minimal schematic
that draws rivers and roads only around Floyd and Clark counties, there is no backup of your notes and recordings, the
Archivist is a keyword lookup and not an AI, and battery savers can silence background tours. Earlier versions were tried
by the owner on one real phone (Samsung Galaxy S25 Ultra); this version has not been.

## About this build

- Version 1.1.0 (version code 3), lore pack 1.13.0, application ID unchanged.
- Built on (date) from commit (fill in).
- Android Gradle Plugin 9.1.1, Gradle 9.9.3, JDK 25.0.2 (Android Studio runtime), compile SDK 37, target SDK 36, minimum SDK 24.
- 64 automated tests passed (unit and Robolectric); Android lint reported no errors (98 warnings, 4 hints).
- Not minified.
