# Tessera

A step-by-step photo collage maker for print that runs entirely in your browser. Your photos are never uploaded anywhere.

**Live:** https://collage.photopassport.co (hosted on Cloudflare Pages; deploys automatically on every push to `main`)

## How it works

1. **Size** – pick a standard print size or enter a custom one. Inches show US sizes (4×6, 5×7, 6×8, 8×10, Letter, 8×12, 11×14, 12×12, Tabloid, 16×20, 20×30, 24×36); centimetres show metric sizes (9×13, 10×15, 13×18, 15×20, 20×25, 20×30, 30×30, 30×40, 50×70, A5, A4, A3). Switching units moves a standard size to the nearest standard size in the other system. Choose portrait or landscape and a resolution (72, 150 or 300 ppi, or a custom value).
2. **Photos** – add photos by choosing, dropping or pasting them, then choose **Grid** (even rows and columns) or **Collage** (freely placed, tilted and overlapping).
3. **Border and shadow** – set the photo border width (in inches or centimetres, matching the units you chose) and colour, the shadow strength, the background, and for grids the spacing and outer margin.
4. **Arrange and export** – photos are spread over the whole page. Each photo has its own zoom (50–400%), Fit and Fill buttons, and drag-to-reposition. Grids default to **Fill the page**, where cells take each photo's shape so the page is covered edge to edge, or you can switch to **Even cells**. Change the row or column count and swap photos. Collages spread the photos over the whole page, slightly overlapping, and let you move, resize, rotate and layer each one. Add calligraphy stickers (Best Dad in the World, Best Mom in the World, Happy Birthday, Just Married, Welcome Little One and more) in gold, rose gold, white, black, navy or burgundy, write your own words in six script styles, or upload your own transparent PNG sticker. Export as JPG or PNG at full print resolution, with the ppi written into the file so print software picks up the right size.

## Keyboard shortcuts (step 4)

| Keys | Action |
| --- | --- |
| Ctrl+Z / Ctrl+Shift+Z | Undo / redo |
| Delete | Remove selected photo |
| Esc | Deselect |
| Shift while rotating | Snap to 15° |

## Running locally

It's a single static file. Open `index.html` in a browser, or serve the folder with any static server.
