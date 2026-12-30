# Barbarian Spanish scan-based assets

This folder contains the approved Spanish patch kit based on retail hero-board scans and a Spanish replacement leaflet based on the new retail leaflet scans.

- `stickers/`: 19 editable sticker SVGs, the matching print/cut sheets, placement measurements, and background-restoration prompts.
- `leaflet.svg` and `leaflet_back.svg`: the Spanish replacement leaflet front and back, with editable text and linked artwork, at 4.5 × 8.5 inches.
- `art/leaflet.png` and `art/leaflet_back.png`: the text-free, dust-cleaned and smoothed leaflet backgrounds, 1350 × 2550 px at 300 dpi.
- `art/leaflet_front_scan.png` and `art/leaflet_back_scan.png`: untouched native-resolution English scan references.
- `art/`: also holds the ten restored sticker backgrounds and the approved sticker-sheet PNG.
- `fonts/`: the two rules-font resources referenced by the sticker SVGs. Title text links to `Shared/fonts/Gardablack/Gardablack.ttf`.
- `icons/`: the two status-token PNGs still referenced by the approved stickers.

Final individual transparent 300 dpi PNGs and the Cricut dimension guides are saved in
`STDT Outputs/Barbarian Spanish Board Stickers - 2026-11-26/`.

Artwork, fonts, and status icons remain linked using relative paths. Keep this folder
structure together when opening or rendering the SVGs. Use Chrome for consistent text rendering.

The older print-and-play cards, leaflet, ability references, page sheets, and their unused
artwork have been removed. Barbarian is not included in the playtest app.

Future full-card work will use new English retail scans, with editable Spanish text and
the original artwork, borders, and CP tags where applicable.

The leaflet titles use Gardablack; rules text uses the linked condensed bold and italic
fonts. The six die faces, large status emblems, and complexity dice remain in the artwork.
The complexity dice were moved right to clear the Spanish label. Back-panel rules were
set slightly smaller to fit the complete translation. Source preparation and ImageGen
restoration details are recorded in `leaflet_sources.json` and `leaflet_imagegen_prompts.txt`.

All Barbarian titles use **Gardablack**, including ability names, card titles, the hero name, era heading, and Ultimate heading. Keep titles editable and link the shared font; do not use Phosphate.
