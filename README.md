# Flag Composer

Procedural flags for countries that never existed. One `index.html`, no dependencies, no
build step, no network calls.

## What it does

- **31 layouts** grouped in the picker as Horizontal (2–5), Vertical (2–5) and Other (incl. hoist triangle and bands, diagonal band sinister, quarters and canton, rays, cross and pale) —
  every stripe flag also exposes a size slider per part, so 1/3 can become 3:1:2;
  diagonal split and diagonal stripes, diagonal band, quarters, Y-pall, fly triangle,
  wide centre pale, inset border, cross and canton, gyronny, Nordic and centred crosses,
  canton, chevron, hoist triangle, central disc, bicolor with emblem, saltire.
- **37 emblems** drawn as SVG: star, star cluster, sun, crescent, crescent-and-star, disc,
  diamond, mountain, tree, crown, waves, flower, lightning, abstract mark, compass, anchor,
  shield, key, book, gear, flame, bird, fish, tower, crossed spears, branch, hexagon, spiral,
  and none. Each one is coloured against the surface it actually sits on — a disc, a bar, a canton.
- **39 palettes**, picked from a dropdown, built the way real flags are: one field, one metal, distinct accents — plus
  a few that no real ministry would approve (Neon Marsh, Rose Quartz, Sakura, Volcanic). Adjacent regions are checked for contrast, emblems are coloured against whatever
  is actually behind them, and a flag never repeats a colour.
- **Seven ratios** — 2:1, 4:3, 3:2, 1:1, 3:4, 2:3, 1:2. Every layout, emblem and export follows the chosen shape.
- **Locks** for layout, colours, symbol, ratio and detail: unlocked properties regenerate around them.
- **Point editor**: the pen button turns the flag into draggable SVG nodes (rectangles, polygons and straight-line paths); edits are stored on the flag and travel in share links. Curved paths, circles and lines stay as generated.
- **One scroll**: the page is the only scrolling surface — palettes wrap instead of scrolling sideways.
- **History** of the last 30 flags with previous/next, and a favourites gallery stored in
  `localStorage` that restores every setting.
- **Exports**: high-resolution PNG (2400×1600, rendered from the same SVG through canvas),
  SVG, share link, and native sharing with the PNG attached where the browser supports it.
- Country names are generated from syllables and travel with the flag, so a shared or
  restored flag keeps its name.

## Keyboard

- `Space` — new flag (ignored while a form control has focus)
- `←` `→` — walk the history
- `Esc` — close the gallery

## Share links

The whole configuration is packed into the URL hash:

```
#flag=<base64url of {layout, symbol, palette, colors, complexity, name, style}>
```

Opening the link rebuilds the exact same flag, emblem placement and name.

## Deploy

Upload `index.html` to Netlify Drop. That is the entire project.
