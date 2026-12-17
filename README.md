# Vanessas Hörecke

A simple German page with individual audio downloads and printable QR codes.

Recordings are stored in `dist/audio/` and listed in `dist/config.js`:

- `nikolaus felix.m4a` — Nikolaus Felix
- `nikholaus d.m4a` — Nikolaus D
- `weinachten in schweden.m4a` — Weihnachten in Schweden
- `weihnachten in lappland.m4a` — Weihnachten in Lappland
- `schweden_neu.m4a` — Weihnachten in Schweden (neu)
- `lappland_neu.m4a` — Weihnachten in Lappland (neu)

Each recording has a matching card in `dist/index.html`. Its download and QR code become available when the audio file exists. QR codes link directly to the audio files.

To publish an update, commit and push the changes; GitHub Pages uses `.github/workflows/pages.yml` to deploy `dist/`.

To preview locally, run `python -m http.server 8000 --directory dist` from this folder and visit http://localhost:8000.

The page opens with the latest Christmas recordings. The recording selector also offers the earlier Nikolaus recordings or all recordings, with Christmas first.
