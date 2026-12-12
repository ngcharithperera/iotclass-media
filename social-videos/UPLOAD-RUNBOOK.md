# Social video upload runbook (founder desktop Codex)

Source of truth: `box:secondary/project-iotclass-org/social-videos/` (rclone remote `box`). Never delete anything in Box.

## 1. Read the manifest
`MANIFEST.tsv` at the Box root, one row per animation. Columns: module, animation_id, source_ref, check, box_path, file names, then for each platform `<platform>_uploaded` (no/yes) and `<platform>_url`. Platforms: youtube, youtube_shorts, tiktok, instagram_reels.
Upload only rows with `check=PASS` and the platform's `_uploaded=no`.

## 2. Fetch one bundle
`rclone copy box:secondary/project-iotclass-org/social-videos/<box_path> ./work/<animation_id>` (use your own rclone config; do not print or copy credentials).
A bundle holds: `<id>-16x9.mp4`, `<id>-9x16.mp4`, `<id>-16x9.srt`, `<id>-9x16.srt`, thumbnails, `upload.json`, `UPLOAD.md`, `timeline.json` (raw layer: frame text and timings), `check.json`.

## 3. Upload (paste from upload.json / UPLOAD.md; change no wording)
- YouTube: file `platforms.youtube.file` (16:9), title, description (already contains the iotclass.org chapter link), tags, playlist named in `playlist` (create it if missing), thumbnail `<id>-16x9-thumb.png`, language English, upload the `.srt` as captions, category Education.
- YouTube Shorts: the 9:16 file, title ends with #Shorts, same description and tags.
- TikTok and Instagram Reels: the 9:16 file, caption from `platforms.<name>.caption`.
- The videos have no narration yet; captions are burned in. Do not add music or claims.

## 4. Record the result
After each successful upload set, in `MANIFEST.tsv`, `<platform>_uploaded=yes` and `<platform>_url=<public URL>`. Also copy the URLs into the bundle's `upload.json` `uploaded` object.
Write back with `rclone copyto MANIFEST.tsv box:secondary/project-iotclass-org/social-videos/MANIFEST.tsv` (re-fetch it first, edit only your rows, so another session's rows are not lost).

## 5. If an upload fails
Leave `_uploaded=no`, add a line to `UPLOAD-LOG.txt` in the same folder (platform, time UTC, error). Do not retry more than twice.
