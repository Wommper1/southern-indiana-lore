# Changelog

All notable changes are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/), and the
app follows [Semantic Versioning](https://semver.org/). The lore pack has its own version, in
`app/src/main/assets/lorepacks/southern_indiana/pack_manifest.json`.

## [Unreleased]

## [1.1.0] - 2026-12-23

App version 1.1.0 (version code 3), lore pack 1.13.0. The **Android app** and the **web atlas** are listed separately:
the web atlas is published from `main` on its own and is not part of the APK.

### Android app

#### Changed (lore pack 1.13.0, also in the web atlas)

- Rechecked the four Unverified entries. **Milltown Blue River Bridge** is now Plausible: a second source confirms the
  1862 covered bridge and the 1913 pony truss (rehabilitated 1977). **Greenville** is renamed "Greenville & the Fire of
  1908" and rewritten around its historical marker (founded 1816; most of the town burned March 26, 1908); the
  unsupported mineral-springs resort story is kept only as a labeled local telling. Twelve Mile Island and Falling Run
  stay Unverified. See `docs/VERIFICATION_LOG.md`, fourth round.

#### Added (lore pack 1.13.0, also in the web atlas)

- Six new sites, bringing the pack to 58 sites in 18 counties: West Baden Springs Hotel (Orange), Lincoln Boyhood
  National Memorial (Spencer, a new county), Angel Mounds (Vanderburgh), Grouseland (Knox), Pigeon Roost Memorial
  (Scott) and Lanier Mansion (Jefferson). Four carry Official Source for confirmed national designations; Grouseland
  and Pigeon Roost are Plausible because sources disagree on details.

#### Changed (app and build)

- The map's Greenville jump button, and the version shown on screen and in dossier and GPX exports, are updated.
- Libraries updated: Jetpack Compose BOM 2024.09.00 to 2026.11.01 and Room 2.7.0 to 2.8.5. Because of this the app is now
  compiled against Android API 37; it still targets API 36 and still runs on API 24 (Android 7.0) and newer.
- Build and test tools updated: Gradle 9.5.0 to 9.9.3, Robolectric 4.16.1 to 4.17, Roborazzi 1.59.0 to 1.81.0.

#### Fixed

- The Library's "no results" message said there were 52 entries; it now says 58.

### Web atlas

#### Added

- Three driving tours include the six new sites.
- Street map: OpenStreetMap data (packaged by Protomaps) drawn on the device with MapLibre, served from the atlas's
  own address, with "Save map for offline". Built at deploy time by `scripts/build_basemap.sh`; the schematic map
  remains as a fallback.
- Driving tours: five routes with a next-stop panel, directions hand-off, arrival detection while open, a simulated
  drive, GPX 1.1 download, and the route on the map.
- My expedition (Mine tab): saved sites, visits with a passport and county stamps, private notes and photos, and a
  backup file to download and restore. Stored in the visitor's own browser only.
- Six narrator personas for read-aloud, ported from the Android app; the trust level is always spoken.
- Share sheet / copy link and printable QR codes for sites and tours; "Suggest a correction" and a new
  "Suggest a site" issue form.
- Install banner (with iPhone Add to Home Screen steps) and a "new version ready" banner.

#### Changed

- Easier for everyone: a welcome screen on the first visit with three big choices (near me, a driving tour, browse);
  a plain-English Help tab (home screen install steps, location, privacy, labels, tours, backups); site pages lead
  with big Directions, Read it to me and Save buttons and fold background and sources into "More details"; everyday
  wording throughout ("How sure are we?", "Try a pretend drive", "Send to a GPS device"); and a Larger text switch
  remembered on the device. Tabs are now Places, Map, Tours, Near me, Saved and Help. Trust label names and the
  history headings are unchanged, so they still match the Android app.

- iPhone and Android: backups, GPX tours and QR codes open the share sheet on iPhone and iPad ("Save to Files"),
  where downloads are unreliable, especially from the Home Screen; photos that the fast decoder cannot read use a
  fallback; and the screen stays on while Near me or a tour is following you, where the browser allows it.

- The privacy rule "no browser storage" is now "browser storage only for the visitor's own journal, in one module,
  never holding a position"; tests enforce it. The About page says what is kept and how to delete it.
- `scripts/serve_site.py` supports HTTP range requests.

### Repository

- A new "Suggest a site" issue form, a project case study, and Dependabot now groups GitHub Actions updates.
- Windows checkouts no longer report `gradlew.bat` as changed or fail the atlas data check over line endings.

## [1.0.1] - 2026-10-21

### Added

- Web atlas (`site/`): a free, offline-capable website version of the lore pack for people who cannot install the
  Android app, with the same trust badges and wording, a schematic SVG map with no tile servers, a foreground-only
  Near me mode, and no trackers. Published with GitHub Pages at <https://wommper1.github.io/southern-indiana-lore/>; see
  `docs/WEB_ATLAS.md`.
- `scripts/build_site_data.py` (regenerates the web atlas data from the pack) and `scripts/serve_site.py` (local preview).
- `Web atlas CI` workflow: runs the web atlas tests and the data-drift check on pull requests that touch the atlas, the pack, or
  the badge definitions.

### Fixed

- Three missing apostrophes in the lore pack text ("Indiana's" twice, "Morgan's forces"; pack 1.11.1).
- The Morgan's Raid trail text said "2,400 cavalrymen" and "Harrison County Home Guard"; it now says about 1,800 men and the local Indiana
  Legion militia, matching the Battle of Corydon entry.

### Changed

- Lore pack 1.12.1: the era line no longer shows exact dates for entries no source supports (Falling Run, Silver Hills, Twelve Mile Island,
  Greenville, the poor farm). Lore pack 1.12.0: the last six entries were fact-checked, so all 52 have now been checked against public sources. Salem (Morgan's Raid)
  is now Plausible, with the $1,000 mill ransom confirmed by the state marker; Falling Run and Twelve Mile Island are now Unverified because
  nothing supported them; the others were corrected and kept their labels. See `docs/VERIFICATION_LOG.md`.
  The released v1.0.0 APK still has the older text; the next app build picks all of this up.

## [1.0.0] - 2026-10-18

First release. App version 1.0.0, lore pack 1.11.0.

### Added

- Offline-first Android app: a location-aware field companion for 52 southern Indiana history and folklore sites
  across 17 counties, with proximity alerts, narration, a field journal, an oral-history tape deck, and dossier
  and GPX export.
- Built-in route simulation (Tour tab, Desk & Tabletop Mode) so the app can be demonstrated without driving.
- Confidence badges on every site, from Official Source to Unverified and Folk Legend.
- `docs/VERIFICATION_LOG.md`: what has been fact-checked, every correction and its basis, and what is still
  unchecked.
- Guard tests that keep the public claims true: no network, camera or wake-lock permission, no cloud backup, valid
  pack hashes, and honest confidence labels.
- `scripts/update_pack_manifest.py` to regenerate the lore pack hashes after editing it.
- MIT license for the code and artwork, CC BY-SA 4.0 for the lore pack, and third-party notices.
- Contributing guide, issue and pull request templates, Dependabot, and Android lint in CI.

### Changed

- The app no longer declares `INTERNET`, `CAMERA`, or `WAKE_LOCK`, and Android backup and device transfer are off.
- The map draws entirely on the device; the earlier prototype's tile download is gone. The base map is a minimal
  schematic.
- The "Gemini Archivist" is now the Offline Archivist, described honestly as a keyword lookup over hand-written text.
- The photo attach buttons are labeled "Gallery" (there is no camera capture).
- The detail screen says "Documented archival history" only for entries that earned it; everything else reads
  "History (not fully verified)".
- The emergency fallback data always loads as Unverified, and a database entity no longer defaults to a verified
  label.

### Fixed

- Lore pack corrections from a fact-check of 46 of 52 entries, including Saint Meinrad's archabbey year, New Harmony's
  sale price, Medora Covered Bridge's cost, Beck's Mill's National Register year, the Constitution Elm's height,
  Tulip Trestle's rankings, the Hindostan Falls story, the Duncan Tunnel's length and history, the Freeman Field court-martial outcome, the Jasper depot (a 2005 replica, not a restored 1904 building), and three dollar
  amounts that had lost their leading characters. Entries whose claims were not supported are labeled Unverified; most checked entries are Plausible. See the
  verification log.
- The pack's line endings are pinned so its SHA-256 hashes hold on every checkout, including Windows clones.

### Removed

- 23 unused dependency entries (Firebase, Retrofit, Moshi, CameraX, MapLibre and others) and the unused Google
  Services plugin settings from the Gradle version catalog.

### Known issues

See "Known limitations" in the README. In short: it has been tried on one real phone (a Samsung Galaxy S25 Ultra) and other devices are untested, 6 of 52 entries are unchecked and most of the rest are only Plausible, the map is minimal, and there is no backup of your notes and recordings.
