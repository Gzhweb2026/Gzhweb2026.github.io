# Zhou Gu — Publications and Patents

Open `index.html` in a browser. It is the single HTML page; no build or redirect is required.

- `index.html`: English profile, publication list, patents, and year filters.
- `styles.css`: shared warm ivory and brown colors and page layout.
- `img/guzhou.jpg`: profile photograph.
- `img/calligraphy-cutout.png`: transparent calligraphy embedded directly on the page, displayed up to 96 px tall.
- The original calligraphy JPEG in `img/` is retained as the source for future edits.
- `publications/`: the PDF and citation files linked by the publication list.

All 139 publication and patent entries are retained. Two papers without local PDF/citation files retain their publisher HTML links. The Chinese article's English title and journal name follow the [publisher's original paper](https://dds.sciengine.com/cfs/files/pdfs/1674-7267/E97D2D9677474B67864FA28B76EC6A29-mark.pdf#page=1). Patent titles and names are translated or transliterated from the existing page; listed statuses are carried over from that page.

The calligraphy was processed with the built-in `image_gen` tool. The PNG has an alpha channel; the page uses an SVG viewport to hide surplus transparent margins without altering the PNG or the source JPEG.

## Image-editing prompt

Use case: background-extraction. Asset type: transparent PNG cutout for a personal academic website. Input image 1 is the EDIT TARGET: the supplied wide horizontal Chinese calligraphy photograph. Remove ONLY the tan/gold paper and textile background, discoloration, lighting and paper texture. Preserve the existing seven Chinese brush-written characters EXACTLY as drawn, with their distinctive original strokes, irregular edges, ink texture, positions, horizontal order, proportions and spacing. The phrase reads right-to-left 一蓑烟雨任平生 (left-to-right visible glyph order 生平任雨烟蓑一). Preserve the small red rectangular seal at the far left as well. This is a faithful extraction, not a redraw or typographic replacement. Keep all of the original calligraphy and seal visible; no cropping of strokes; no additional writing, letters or ornaments. Output a wide horizontal RGBA image with a genuinely transparent alpha background, close framing with a small transparent margin around all content. The extracted ink should remain dark brown-black and the seal muted red. No tan paper remnants or beige halos. No white background, no shadows, no border.

## GitHub Pages

The intended repository is `Gzhweb2026/Gzhweb2026.github.io`, serving `https://gzhweb2026.github.io/`.

The organization `Gzhweb2026` must exist before publication. In the repository's Settings > Pages, choose **GitHub Actions** as the source. The included `.github/workflows/deploy-pages.yml` publishes the site on pushes to `main` and can also be run manually. It uploads only the webpage, stylesheet, two displayed images, and publication downloads.

