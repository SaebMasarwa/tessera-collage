# Tessera

A step-by-step photo collage maker for print that runs entirely in your browser. Your photos are never uploaded anywhere.

**Live:** https://collage.photopassport.co (hosted on Cloudflare Pages; deploys automatically on every push to `main`)

## How it works

1. **Size** – pick a standard print size or enter a custom one. Inches show US sizes (4×6, 5×7, 6×8, 8×10, Letter, 8×12, 11×14, 12×12, Tabloid, 16×20, 20×30, 24×36); centimetres show metric sizes (9×13, 10×15, 13×18, 15×20, 20×25, 20×30, 30×30, 30×40, 50×70, A5, A4, A3). Switching units moves a standard size to the nearest standard size in the other system. Choose portrait or landscape and a resolution (72, 150 or 300 ppi, or a custom value).
2. **Photos** – add photos by choosing, dropping or pasting them, then choose **Grid** (even rows and columns) or **Collage** (freely placed, tilted and overlapping).
3. **Border and shadow** – set the photo border width (in inches or centimetres, matching the units you chose) and colour, the shadow strength, the background, and for grids the spacing and outer margin.
4. **Arrange and export** – photos are spread over the whole page. Each photo has its own zoom (50–400%), Fit and Fill buttons, and drag-to-reposition. Grids default to **Fill the page**, where cells take each photo's shape so the page is covered edge to edge, or you can switch to **Even cells**. Drag the lines between photos to make some photos bigger and their neighbours smaller (**Reset photo sizes** undoes it), change the row or column count, and swap photos by dragging one onto another (or with **Swap with…**). Collages spread the photos over the whole page, slightly overlapping, and let you move, resize (corners) and stretch (side handles: wider, narrower, taller or shorter) each frame, rotate and layer it; a photo you move or resize comes to the front; swapping moves the photos between frames, which stay in place. Add calligraphy stickers in **English, Arabic or Hebrew**: 22 English (Best Dad in the World, Happy Birthday, Just Married…), 23 Arabic (أفضل أب، عيد ميلاد سعيد، عيد مبارك، رمضان كريم…) and 22 Hebrew (אבא הכי טוב, יום הולדת שמח, מזל טוב, שנה טובה…). Choose from 12 English script fonts, 7 Arabic calligraphy styles (Ruqʿah, Naskh, Nastaʿlīq, Kufi and more) and 6 Hebrew faces (Gveret Levin handwriting, Playpen, Playpen bold, Fredoka, Rubik Bubbles, Rubik Wet Paint), in 19 colors (gold, rose gold, silver, copper, rainbow and solids) or any custom color, with a sticker edge whose thickness is set in cm or inches (it prints at exactly that thickness on every sticker) and any color: auto, white, black, gold, silver, rose gold, solid colors or a custom color. Write your own words in any of the three languages, or upload your own transparent PNG sticker. Export as JPG or PNG at full print resolution, with the ppi written into the file so print software picks up the right size.

## Emoji and icons

Step 4 also has **Emoji** and **Icons** sticker tabs next to **Words**:

- **Emoji:** about 80 emoji in groups (love, celebrations, family, smiles, nature and travel, holidays, school and wins), or type/paste any emoji. They use the device's own emoji and can get the same sticker edge as other stickers.
- **Icons:** 55 line icons (hearts, stars, crown, cake, camera, plane, paw print and more) in outline or filled style. They take the sticker color (gold, rose gold, any color) and edge. Icons are from [Lucide](https://lucide.dev) under the ISC license.

## Saving your work

- **Auto-save:** your collage (settings, photos, stickers) is saved automatically in this browser on this device. When you come back, Tessera asks whether to continue where you left off. Nothing is uploaded. Limits (also explained in the app under **How saving works**): it is kept only in that browser on that device, clearing browsing data or a private window removes it, Safari may delete it after about 7 days without a visit, and only one collage is kept at a time.
- **Save project / Open:** download the whole collage as one `.tessera` file (photos included) to keep it, move it to another device, or send it to someone to finish. Open it again with **Open**.
- **New:** clears the current collage and starts fresh.

## Keyboard shortcuts (step 4)

| Keys | Action |
| --- | --- |
| Ctrl+Z / Ctrl+Shift+Z | Undo / redo |
| Delete | Remove selected photo |
| Esc | Deselect |
| Shift while rotating | Snap to 15° |

## Running locally

It's a single static file. Open `index.html` in a browser, or serve the folder with any static server.
