# Image Editor

A fast, single-file image editor that runs entirely in the browser. No installs, no external libraries, no uploads.

## Run it

Open `image-editor.html` in any modern browser (Chrome, Firefox, Safari, Edge).

## Features

- **Layers:** every shape, text and picture is its own layer. Show or hide, rename, reorder, duplicate, merge, change opacity.
- **Move, resize, rotate:** drag any object, resize with the handles, rotate with the round handle or the Angle box.
- **Paint:** brush, eraser, fill bucket, color picker.
- **Add:** text (nine fonts, bold, italic), line, arrow, rectangle, square, ellipse, circle, inserted images.
- **Select pixels:** rectangle, square, ellipse, circle. Move, copy, cut, delete or crop to a selection.
- **Crop tool:** free or fixed shapes (1:1, 4:3, 3:2, 16:9, 9:16) with a thirds grid.
- **Filters:** grayscale, sepia, invert, brightness, contrast, blur.
- **Image tools:** rotate, flip, scale, zoom.
- **Files:** open an image, paste one from the clipboard, save as PNG with transparency.

## Shortcuts

| Action | Keys |
| --- | --- |
| Undo | Ctrl+Z |
| Redo | Ctrl+Y or Ctrl+Shift+Z |
| Copy / Cut / Paste | Ctrl+C / Ctrl+X / Ctrl+V |
| Duplicate layer | Ctrl+D |
| Select all | Ctrl+A |
| Delete | Del |
| Nudge a selected object | Arrow keys (Shift for 10 px) |
| Zoom | Ctrl+Scroll |

Use Cmd instead of Ctrl on a Mac.

## Files

- `image-editor.html`: the whole app (HTML, CSS and JavaScript).
- `icon.svg`: the app icon.
- `manifest.webmanifest`: lets browsers install it as an app when served over HTTP.
