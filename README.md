# South of the Sump Fest

Website: https://southofthesumpfest.github.io/

## Editing the site

1. Edit `index.md`, which holds all the page content.
2. Commit to `main`. You can do this on GitHub with the pencil icon.
3. Wait a minute or so, then refresh the site.

Each `## Heading` in `index.md` becomes its own block on the page. The text above the first heading goes under the main picture.

## Settings in `_config.yml`

- `title` and `description`: the site title and tagline.
- `zine_style`: `clean` for the white magazine look, `xerox` for the photocopied look.
- `hero_labels`: the black labels on the main picture.
- `nav`: the menu. If you rename a heading in `index.md`, update its `to` here as well. "Games and Schedule" becomes `games-and-schedule`.

## Where the theme lives

- `_layouts/default.html`: page structure
- `_sass/`: `_base.scss` is shared, `_clean.scss` and `_xerox.scss` are the two looks, `_print.scss` is the printed flyer
- `_includes/hero-art.svg`: the main picture
- `assets/fonts/`: Manufacturing Consent (SIL Open Font License) and Special Elite (Apache License), with their licences
