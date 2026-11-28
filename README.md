# Cosy Pattern Checker

Sister apps (header, open in a new tab): [Cosy Tile Pattern Maker](https://smile-tile.vercel.app) and [Cosy Vector Sketchpad](https://cosy-vector-sketchpad.vercel.app).

A small, offline pattern checker for Coolcatch tiles.

Open `index.html` in Safari or Chrome (double-click is fine), or use the live site once it is published. Drop a folder of SVG, PNG, JPG or WEBP tiles to:

- see each file’s real size (including SVG width/height and viewBox)
- flag tiles that are not square, or are square but smaller than 2000×2000
- preview a 3×3 repeat, zoom, and inspect the seam where four tiles meet
- get an automatic edge-match score
- export PNG files at 2000×2000 (or any size you type), one at a time or as a zip

Nothing is uploaded. The app has no server and no external scripts.

For Etsy, sell a PNG as the main file (2000×2000 or larger) and add the SVG as a bonus for Cricut and design software.

## Split into pieces

Open the **Split into pieces** tab when a converted SVG is too busy (for example a sheet of snowflakes made of many overlapping colour paths).

1. Drop or open the SVG.
2. Check the thumbnail grid (adjust **Merge distance** and **Minimum size** if needed) and click to include or skip pieces.
3. **Export selected** downloads a zip: each piece is a cropped SVG plus a transparent PNG (longest side 2000 px), ready for the tile maker.

A solid full-page background is ignored. Repeating-pattern tiles that use a single rectangle filled with a `<pattern>` can't be split into motifs.
