# South of the Sump Fest

Website: https://southofthesumpfest.github.io/

## Editing the site

1. Edit `index.md`, which holds all the page content.
2. Commit to `main`. You can do this on GitHub with the pencil icon.
3. Wait a minute or so, then refresh the site.

Each `## Heading` in `index.md` becomes its own block on the page. The text above the first heading goes under the main picture. On wide screens the blocks are placed by their order: the third sits under the first, the second goes beside them, the fourth is full width, and the fifth is wide with the sixth and seventh stacked beside it.

## Settings in `_config.yml`

- `title` and `description`: the site title and tagline.
- `zine_style`: the theme people see first, `xerox`, `clean`, `flyer` or `mashup`.
- `theme_picker`: `true` shows the small theme and font menus at the top of the page. Set it to `false` when you've settled on a look.
- `heading_font`: the font people see first for the title and section headings. `theme` keeps each theme's own lettering.
- `heading_fonts`: the fonts in that menu. To add one, put a `.woff2` file in `assets/fonts/` and add it to this list.
- `themes`: the themes in that menu.
- `hero_labels`: optional black labels on the main picture. `[]` means none.
- `nav`: the menu. If you rename a heading in `index.md`, update its `to` here as well. "Games and Schedule" becomes `games-and-schedule`.

## Comparing themes

Link straight to a theme by adding its id to the address:

- https://southofthesumpfest.github.io/?theme=xerox
- https://southofthesumpfest.github.io/?theme=clean
- https://southofthesumpfest.github.io/?theme=flyer
- https://southofthesumpfest.github.io/?theme=mashup

Add a heading font the same way, with an id from `heading_fonts`: `?theme=clean&font=mason`.

To add a theme, copy `_sass/_clean.scss` to a new file such as `_sass/_neon.scss`, change `.style-clean` inside it to `.style-neon`, add `@import "neon";` above the `print` line in `assets/css/style.scss`, and add it to `themes` in `_config.yml`. The layout is shared, so a theme only sets colours, fonts and decoration.

## Where the theme lives

- `_layouts/default.html`: page structure
- `_sass/`: `_base.scss` is the shared layout, `_clean.scss`, `_xerox.scss`, `_flyer.scss` and `_mashup.scss` are the themes (Mashup is built from parts of Xerox and Flyer), `_print.scss` is the printed flyer
- `_includes/hero-art.svg`: the red textured background of the main picture
- `assets/images/sots-logo.webp`: the logo on top of it, cropped and shrunk from `SotS_logo_flat.png`
- `assets/images/qr-code.png`: the QR code in the Discord block. It holds the invite link, so make a new one if the invite changes.
- `assets/textures/`: the flyer theme's flames, crumpled paper and ink burst
- `assets/fonts/`: Manufacturing Consent (SIL Open Font License) and Special Elite (Apache License), with their licences
