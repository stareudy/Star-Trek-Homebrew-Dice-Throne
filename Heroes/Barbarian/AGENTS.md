# Barbarian title typography

Use Gardablack for all titles in the Barbarian project, including hero-board abilities, cards, sticker titles, hero names, era headings, and Ultimate headings. Keep titles editable and link `Shared/fonts/Gardablack/Gardablack.ttf` using the appropriate relative path. Do not use Phosphate. Preserve existing sticker dimensions and cut contours when changing typography.

## Retail card scan preparation

Before adding Spanish text to any future Barbarian card, prepare and inspect the scanned artwork meticulously:

- Straighten rotation and skew so all four outer card edges are square to the canvas.
- Remove the small upper-right production/version note (for example, `MYTHIC 01 v1`) from every translated card, including its entire black tab or box. Use ImageGen to restore the art and continue the surrounding frame through that area.
- Use ImageGen to remove the tiny print-dot grid, halftone, moiré, paper/ink texture, scanner artifacts, dust, and lint while preserving the intended artwork, borders, CP tags, die faces, and icons.
- Crop precisely to the outer black card border. Remove isolated protrusions and jagged scan artifacts by trimming down to the straight border line; do not retain those protrusions as the crop boundary.
- Keep the card interior and straight black edges fully opaque. Transparency belongs only outside the clean rounded corner contour; no checkerboard fringe or transparent strips may remain along the top, bottom, or sides. Zero RGB wherever alpha is zero.
- Use the approved individual-card print size of 2.25 × 3.5 inches, 675 × 1050 pixels at 300 dpi.
- Inspect a fresh preview of the saved PNG at full size and close-ups of every edge and corner. Show transparency against a bright neon background. Verify tight alpha bounds, straight opaque edges, and clean rounded corners before adding Spanish text.
