# South of the Sump Fest

Website: https://southofthesumpfest.github.io/

## Editing the site

1. Edit `index.md`, which holds all the page content.
2. Commit to `main`. You can do this on GitHub with the pencil icon.
3. Wait a minute or so, then refresh the site.

Each `## Heading` in `index.md` becomes its own block on the page. The text above the first heading goes under the main picture.

## Settings in `_config.yml`

- `title` and `description`: the site title and tagline.
- `zine_style`: the theme people see first, `xerox`, `clean`, `flyer` or `mashup`.
- `theme_picker`: `true` shows the small theme menu at the top of the page. Set it to `false` when you've settled on a theme.
- `themes`: the themes in that menu.
- `hero_labels`: the black labels on the main picture.
- `nav`: the menu. If you rename a heading in `index.md`, update its `to` here as well. "Games and Schedule" becomes `games-and-schedule`.

## Comparing themes

Link straight to a theme by adding its id to the address:

- https://southofthesumpfest.github.io/?theme=xerox
- https://southofthesumpfest.github.io/?theme=clean
- https://southofthesumpfest.github.io/?theme=flyer
- https://southofthesumpfest.github.io/?theme=mashup

To add a theme, copy `_sass/_clean.scss` to a new file such as `_sass/_neon.scss`, change `.style-clean` inside it to `.style-neon`, add `@import "neon";` above the `print` line in `assets/css/style.scss`, and add it to `themes` in `_config.yml`. The layout is shared, so a theme only sets colours, fonts and decoration.

## Where the theme lives

- `_layouts/default.html`: page structure
- `_sass/`: `_base.scss` is the shared layout, `_clean.scss`, `_xerox.scss`, `_flyer.scss` and `_mashup.scss` are the themes (Mashup is built from parts of Xerox and Flyer), `_print.scss` is the printed flyer
- `_includes/hero-art.svg`: the main picture
- `assets/textures/`: the flyer theme's flames, crumpled paper and ink burst
- `assets/fonts/`: Manufacturing Consent (SIL Open Font License) and Special Elite (Apache License), with their licences
