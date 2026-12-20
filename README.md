# South of the Sump Fest

Website: https://southofthesumpfest.github.io/

## Editing the site

1. Edit `index.md`, which holds all the page content.
2. Commit to `main`. You can do this on GitHub with the pencil icon.
3. Wait a minute or so, then refresh the site.

Each `## Heading` in `index.md` becomes its own block on the page. The text above the first heading goes under the main picture. On wide screens the blocks are placed by their order: the third sits under the first, the second goes beside them, the fourth is full width, and the fifth is wide with the sixth and seventh stacked beside it.

## Settings in `_config.yml`

- `title` and `description`: the site title and tagline.
- `hero_labels`: optional black labels on the main picture. `[]` means none.
- `nav`: the menu. If you rename a heading in `index.md`, update its `to` here as well. "Games and Schedule" becomes `games-and-schedule`.

## Where the theme lives

- `_layouts/default.html`: page structure
- `_sass/`: `_base.scss` is the fonts and layout, `_mashup.scss` is the look (torn paper, colours, title), `_print.scss` is the printed flyer
- `_includes/hero-art.svg`: the red textured background of the main picture
- `assets/images/sots-logo.webp`: the logo on top of it, cropped and shrunk from `SotS_logo_flat.png`
- `assets/images/qr-code.png`: the QR code in the Discord block. It holds the invite link, so make a new one if the invite changes.
- `assets/fonts/`: Blackmoor for the title and headings, and Special Elite (Apache License) for the text
