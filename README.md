# aVIary registry

The curated list of mods that [aVIary](https://github.com/CrumbleCode/aVIary) shows.

- `mods/<id>.json`: one file per mod, all its versions
- `builds.json`: the game builds aVIary knows
- `denylist.json`: ids that must never be listed
- `no-images.txt`: mods that stay without pictures
- `scout/queries.txt`: searches the weekly scout runs

Every pull request is validated (and the archives it touches are downloaded and checked). Nothing
reaches `main` without a curator's review. After a merge CI builds and signs `index.json` and pushes
it to the `published` branch, which is what the app reads.

Want a mod listed? See [CONTRIBUTING.md](CONTRIBUTING.md).

Not affiliated with Rockstar Games or Take-Two Interactive. Contains no game files.
