# rachelvmadrigal.com

My personal site. See what I've done, what I'm up to, and what I'm looking for. 

## Files

```
index.html                  the homepage
hire.html                   resume-style page for hiring managers
projects/this-site.html     case study: how this site is built
assets/css/styles.css       all styling, shared by every page
assets/fonts/               self-hosted webfonts, plus their licenses
assets/img/                 hero photo, site icons
```

## The pages

| Page      | URL                        | Purpose                              |
| --------- | -------------------------- | ------------------------------------ |
| Home      | `/`                        | the personal homepage                |
| Hire      | `/hire.html`               | resume-style page for recruiters     |
| This site | `/projects/this-site.html` | case study of how this site is built |

They're ordinary pages linked with ordinary `<a href>` tags. The homepage's nav
links (`#ship`, `#now`, `#about`) jump to sections within it; from the other
pages those same links point back at `/#ship` and friends.

Each page carries its own copy of the `<nav>` block and `<head>`. If you
change one, change the others — that duplication is the price of having no
build step, and with three pages it's a fair trade.

Future project case studies go in `projects/` alongside `this-site.html`.
There's deliberately no `/projects.html` index page or "Projects" nav link
yet: one project makes a thin portfolio. Add both once there are two or
three pages in the folder.

`index.html` has one small `<script>` in its head: the hire page used to live
at `/#hire`, so anyone still holding that old link gets redirected to
`/hire.html`. It's safe to delete once those links have aged out.

## Icons

`assets/img/icon.svg` is the real site icon — a pink circle, so it stays sharp
at any size. Two fallbacks sit beside it because not every platform takes an
SVG icon:

| File                  | Used by                                        |
| --------------------- | ---------------------------------------------- |
| `icon.svg`            | browser tabs, everywhere modern                |
| `favicon-32.png`      | older browsers that ignore SVG favicons        |
| `apple-touch-icon.png`| iOS "Add to Home Screen" (never uses SVG)      |

If you change the mark, change all three. The pink is `#ff4fa3`, the same
`--pink` used throughout `styles.css`.

## Editing

- **Colors** — every color is a CSS custom property in `:root` at the top of
  `styles.css`. Change it once there. Dark mode redefines the same names in
  `@media (prefers-color-scheme: dark)`, so both themes stay in sync.
- **Copy** — plain text in the HTML, grouped under commented section headers
  (`Hero`, `Selected work`, `Now`, `About`, `Contact`).
- **Adding a card** — copy an existing `<article class="card">` block in
  `index.html`. The colored header uses `top-a` / `top-b` / `top-c` for the
  three color variants.
- **Adding a third page** — copy `hire.html`, keep the `<head>` and `<nav>`
  blocks, replace the content between them and `</body>`.

## Fonts

All three are self-hosted in `assets/fonts/` rather than loaded from Google
Fonts, so the site makes no third-party requests and nothing breaks if an
external service goes down.

| Font            | Used for            | License |
| --------------- | ------------------- | ------- |
| Fraunces        | headings            | [OFL 1.1](assets/fonts/OFL-Fraunces.txt) — © The Fraunces Project Authors |
| Instrument Sans | body copy           | [OFL 1.1](assets/fonts/OFL-InstrumentSans.txt) — © The Instrument Sans Project Authors |
| La Belle Aurore | the handwritten accent | [OFL 1.1](assets/fonts/OFL-LaBelleAurore.txt) — © Kimberly Geswein |

The SIL Open Font License allows redistributing these files with the site; the
license text has to travel with them, which is what those `.txt` files are for.
Keep them next to the fonts.

## Running it locally

The pages use absolute asset paths (`/assets/...`), so serve the folder rather
than opening the files directly:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying

Upload the whole folder. Both `.html` files sit at the root, so `hire.html`
becomes `yoursite.com/hire.html`.
