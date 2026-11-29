# Patch marks on catalog cards: proposal

Branch `feat/catalog-patch-marks` in the fork (andrey-tut/dota2-mod-manager). Nothing has gone to
the upstream repository. Upstream asks for an issue before a change this size, so this page is
what that issue would be based on. Drop this folder before opening a pull request upstream.

## The problem

After a Dota patch, mods that put old copies of Valve's files back over new ones break things:
stale terrains lost their trees and blocked matchmaking (upstream issue #122), and an old HUD layout
stopped Dota at start after 7.42. The app already warns about this, but only for a mod that is
already installed (the "pre-patch" pill in My mods). The repository's CI already knows which catalog
mods every Dota build reached, but it only posts that to the "Dota updates" issue (#225), which no
player choosing a mod reads.

## What the branch does

- **CI** (`tools/ops/patch-impact.mjs`, one new step in `fingerprints.yml`, the job that already
  pushes to `catalog-data`): for every new Dota build it compares GameTracking-Dota2's pak01 listing
  with the build before it, matches the result against `mod-paths.json`, and commits
  `patch-impact.json`. The file lists, per build, the catalog mods it reached, with counts of
  changed and removed files and how many of them were Panorama layouts/scripts or models. It is
  incremental and keeps the last 60 builds that reached any mod. A failure leaves the old copy in
  place and does not fail the job. No new secrets or permissions.
- **App** (`crates/mm-core/src/catalog/patch_impact.rs`, channel `catalog:patchImpact`): fetches
  the file once a session and keeps a copy in userData. For each build, it compares the build's date
  with the catalog's own upload date for the mod (`meta.date`), and marks only mods uploaded
  *before* the build. When an author re-uploads, the mark clears as soon as the catalog has the new
  file. Offline, the app uses the kept copy. Offline with no copy, no card is marked and nothing is
  shown.
- **Three levels**, using the same file rule as `game_repair.rs::breaks_start`:
  - a changed Panorama layout or script: a warning "pre-patch" tag on the card;
  - a changed model: a neutral "pre-patch" tag;
  - anything else (styles, textures, sounds): no tag, only a line in the mod window.
- **Mod window**: says which build, what it changed, and both dates. **Tell the author** copies a
  ready-made English note and opens the catalog's Discord.
- Whole-map terrains keep the existing "old map" tag (`terrain_age.rs`), and the two tags never
  show together. An installed mod that already has the local pre-patch pill gets no second note.

## Screenshots (sandbox, real catalog, real GameTracking data for builds 6948 to 6997)

| | |
|---|---|
| ![Backgrounds, Russian](bg-grid-ru.jpg) | ![Mod window, layout level](bg-modal-ru.jpg) |
| ![Pudge search, English](heroes-en.jpg) | ![Mod window, model level, after Tell the author](hero-modal-en.jpg) |

## Numbers from the real data (2026-11-29)

Builds 6948 to 6997: 16 of 40 builds reached at least one catalog mod. The file is 30 KB. Of
2113 catalog mods, 444 were uploaded before a build that reached them:

| Level | Mods | Card tag | Mostly |
|---|---:|---|---|
| layout/script | 121 | warning | 111 menu backgrounds: build 6978 changed `panorama/layout/dashboard.vxml_c` |
| model | 212 | neutral | 178 hero mods: 6978 changed models such as `pudge.vmdl_c` |
| minor | 111 | none | styles, materials, particles |

## Decisions for the owner

1. **How much to show on cards.** 111 of 127 menu backgrounds get a warning. That follows the
   app's own rule (an old `dashboard.vxml_c` is a layout the game may not start with), but it
   is most of the category. If that is too loud, models could go to the window only (a
   one-line change in `patchTag`).
2. **Where reports go.** The brief suggested a prefilled GitHub issue. Upstream's issue chooser says
   broken mods belong to their authors in the catalog's Discord, not to the app's repository, so
   the button follows that: a copied note plus the Discord link, with no form and no telemetry.
3. **Upload date as a stand-in for build date.** `meta.date` is the catalog's commit date for the
   file. A commit that changes only metadata would clear a mark. That errs toward showing nothing,
   which is the safe direction.
4. **Rollout.** The app reads
   `raw.githubusercontent.com/dota2modmanager/dota2-mod-manager/catalog-data/patch-impact.json`.
   That file exists only after upstream merges the CI step and the fingerprint job runs. Until
   then the app gets a 404 and shows no marks. The first run looks back 12 builds and catches up 8
   per run (about 40 s each). The `catalog-data` branch README should list the new file.

## How it was checked

- `cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings`, `npm test`
  (0 failures), `npm run lint`, `check-i18n`, renderer `tsc`: all green.
  `npm run typecheck` still reports the 2 known failures it also has on clean `main`.
- New tests: 8 in `patch_impact.rs` (dates, levels, looks, unreadable rows, format) and 7 in
  `test/patch-impact.test.js` (CI diff kinds, build ordering, state round trip, card and window
  text, report note).
- Sandbox (`npm run sandbox:seed`, the app run against `sandbox/` with `--write-jail`), driven with
  `MM_SHOT`/`MM_EVAL`:
  - 111 of 127 background cards marked, matching the offline count;
  - the Russian and English windows show the right level;
  - the report copies the note and targets the catalog's Discord;
  - with no kept copy and a 404, there are no marks and no toast.
- Never run against a real Dota installation.
