# azzlyrics
Curated lyrics database for Azz Music (https://arbazx1407.github.io/azzmusic/).
Served read-only via GitHub Pages: https://arbazx1407.github.io/azzlyrics/db/index.json

## Format
- db/index.json : [{s: slug, t: title, a: artist, d: duration sec, sy: 1 synced}]
- db/<slug>.json: {title, artist, album, dur, lrc (LRC synced), txt (plain), src, added}
- slug = norm(title)+"-"+norm(artist), norm = lowercase alphanumeric only, 48 char cap.

## Contributing
Paste a track JSON (same shape) in chat or PR it; keeper commits after review.
App-side, manual picks can be copied as contribution JSON via the "READY — COPY" chip.
