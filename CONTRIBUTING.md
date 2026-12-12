# Adding a mod to aVIary

aVIary shows players only mods a curator has looked at. This file says what gets in and how.

## The easy way

Open an issue with the **Submit a mod** form. A bot drafts the entry as a pull request; a curator
checks it, tries it, fills in what the bot cannot know and merges it. Authors are never contacted by
the bot; curators may ask questions in the pull request.

## Admission rules

A mod is listed only if all of these hold:

1. **Open source.** The code is in a public GitHub repository and the release is built from it.
2. **Licence.** An OSI licence (MIT, GPL, Apache, ...) or written permission to link the download.
3. **A plain `.zip` on a GitHub release.** No external hosts, no passwords, no `.rar`/`.7z`, no
   installers. aVIary downloads exactly that file and checks its SHA-256.
4. **No game files**, nothing extracted from the game, no cracks or DRM work-arounds.
5. **Nothing aVIary has to run.** No `install.bat`, `.ps1` or setup `.exe`; aVIary only copies files.
   Programs a player starts themselves are not placed by aVIary.
6. **Offline / single-player only.** No cheats for online play, no tools to harm other players.
7. **No malware signs.** New accounts with sudden stars, obfuscated loaders, telemetry without
   consent or code that downloads more code are refused.

## The entry

One file `mods/<id>.json` per mod. `registry-tools validate .` checks it; CI runs the same on every
pull request and downloads the archives the pull request changes.

| Field | What it is |
| --- | --- |
| `id` | lowercase, `a-z0-9-`, same as the file name |
| `kind` | `mod`, or `framework` for loaders other mods need (VISE, ViceHook) |
| `summary`, `how_to_use` | short, plain language, `en` required, `nl` welcome |
| `requires` | ids of helpers it needs, with an optional `min` version |
| `claims.files` | files only one enabled mod may own, e.g. `{exe}/xinput1_4.dll` |
| `versions[].asset` | GitHub release download URL, `sha256`, `size` |
| `versions[].install` | `from` glob in the zip -> `to` under `{mods}/` or `{exe}/` |
| `versions[].builds` | per build: `works`, `untested` or `broken` |
| `versions[].reviewed` | curator handle and date |

`{mods}` is the build's mods folder, `{exe}` the folder with the game program. Builds that keep the
game program in the game folder (Darner, VIctory) do not accept `{exe}` files at all.

## Removing a mod

A mod is marked `available: false` (or removed) when its repo or release disappears, its licence
changes, or a problem is found. Ids go on `denylist.json` when a mod must never come back.

## Publishing

On merge, CI builds `index.json`, signs it with the aVIary key (a repository secret) and pushes it to
the `published` branch. The app trusts nothing that is not signed with that key.
