# Redesign (branch: redesign)

Athletic-style redesign of the Steele Mental Performance site.

- Logo: bold condensed "STEELE" with a forward-leaning bar, "MENTAL PERFORMANCE" underneath (logo 1, "Original").
- Fonts: Barlow Condensed (headings, logo) + Manrope (body), from Google Fonts.
- Color sets: the page has a switcher at the bottom (mockup only). Each set is a `:root[data-p="X"]` block of CSS variables at the top of `public/index.html`.
  - E: Navy & white · I: Navy, white & gold · H: Navy + light red · F: Royal blue & black · G: Black + sky blue · A: Jade, white & black · B: Jade + light red · C: Black + light red · D: White, light red & black
- To finish: pick one set, move its variables onto `:root`, delete the other sets, the `.picker` styles, the picker HTML and its script, then merge into `main` to go live.
- A matching partner site should reuse the same fonts, logo SVG and color variables.
