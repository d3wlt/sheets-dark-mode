# Google Dark Mode: Sheets, Docs, Slides, Search Console, Analytics

Chrome/Brave extension that puts Google Sheets, Google Docs, Google Slides, Google Search Console (`search.google.com`) and Google Analytics (`analytics.google.com`) in dark mode: the cell grid, document page or slide, toolbar, menus, dialogs and sidebars.

## Install

1. Open `brave://extensions` (or `chrome://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and pick this folder.
4. Reload any open Sheets, Docs, Slides, Search Console and Analytics tabs.

After updating the folder (for example with `git pull`), click the reload icon on the extension's card in `brave://extensions`, then reload the open tabs of those sites.

Click the toolbar icon to turn it on or off (the badge shows `OFF` while it is off). The setting applies to every matching tab right away.

## How it works

Sheets draws the grid, Docs the document page and Slides the slide on a `<canvas>`, so normal dark-theme CSS can't reach them. The extension inverts the whole page (`invert(0.9) hue-rotate(180deg)`) and then flips back the things that must keep their real colors: photos, avatars, the app logo, Search Console's country flags and the color picker swatches.

## Known trade-offs

- Cell fill, text and highlight colors show as their dark-mode equivalents: a light yellow fill turns dark olive, red text stays red. The color picker shows the real colors in Sheets (not yet checked in Docs or Slides).
- Images inside cells (`IMAGE()`), images in a Doc and images on a slide are part of the canvas, so they come out inverted: a photo of a whiteboard shows as dark brown. Turn the extension off to see them as they are. Charts are inverted too, which gives them a dark background (not yet checked on a real chart).
- A slide's own background and theme colors are inverted, so a white slide shows dark and a dark slide shows light.
- Search Console's flags are matched by Google's generated class name (`.Fy0Xbe`). If Google renames it, the flags come out inverted again and the class in `dark.css` needs updating.
