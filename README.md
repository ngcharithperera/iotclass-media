# iotclass-media

Generated media for [IoTClass.org](https://iotclass.org): narration audio, character voice lines, captions and 3D character models.

**This repository holds binaries only as GitHub Release assets.** No audio, video or 3D files are committed to git history, and Git LFS is not used. The git tree also holds editable social video timelines, captions, upload copy, review results and manifests under `social-videos/`.

The social video metadata was recovered from the Box intake on 2026-12-10. `social-videos/READY-TO-POST-2026-11/ASSET-SHA256SUMS` indexes the 48 selected videos and thumbnails. They are published as the release [`social-ready-2026-11`](https://github.com/ngcharithperera/iotclass-media/releases/tag/social-ready-2026-11) (index `releases/social-ready-2026-11.json`, checksums verified after upload). Earlier per-module versions remain as source and review history; use `MANIFEST-v4.1.tsv` for the final selection.

## Role in the IoT Class ecosystem

- Public release store for generated media; [`iotclass`](https://github.com/ngcharithperera/iotclass) links to the Release assets through its media manifest (below).
- GitHub Pages: https://media.iotclass.org, served from the `gh-pages` branch (folder `/`, `CNAME` + `.nojekyll`). `main` holds only indexes and metadata. Never edit `gh-pages` from a docs change.
- How all IoT Class repos fit together: [`project-iotclass-org`](https://github.com/ngcharithperera/project-iotclass-org) (plan, decisions, REPO-MAP).
- Build/deploy: there is no build. Publish a batch with `gh release create <tag> <files>`, commit `releases/<tag>.json`, and verify sha256 after upload.

## How it links to the site

1. A GPU session generates files from source kept in a content repo (`iotclass-assets`, which now holds the characters formerly in `iotclass-characters`, or `iotclass-animated-lessons`).
2. The files are published here as a release, one tag per batch, e.g. `audio-mqtt-narration-v1`. Every file's sha256 and size are recorded before upload and checked after.
3. In [`iotclass`](https://github.com/ngcharithperera/iotclass), a `gpu/*` branch adds one row per file to `assets/data/media-manifest.json` (schema: `schemas/media-manifest.schema.json`, gate: `scripts/check-media-manifest.py`). Each row's `url` is `<tag>/<file>`, resolved against the manifest's `mediaBase` (`https://github.com/ngcharithperera/iotclass-media/releases/download/`).
4. The main IoTClass session reviews every row (listens, watches, checks licences) and sets `approved: true`. The site plays only approved rows.

## Layout

| Path | What |
|---|---|
| `README.md` | This file |
| `LICENSES.md` | Every model used, its version and licence, and whether IoTClass.org CIC may use its output |
| `releases/<tag>.json` | Index of one release: file names, sha256, bytes, mime, duration, model, settings, source repo and commit |

## Rules

- Only models whose licence allows use by IoTClass.org CIC (education, possibly commercial). No cloning of a real person's voice.
- Raw masters and anything irreplaceable also go to the founder's Box.
- Maximum 2 GB per release asset.
