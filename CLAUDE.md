# Pet Paradise research and findings page

Parallel Path's research leave-behind for Pet Paradise: how Pet Paradise
shows up in AI assistants and Google search, set against a year of
customer reviews. One scrolling page.

The look and the building blocks come from the Bonnie Plants research
page, which Michael Benjamin art-directed. The Parallel Path wordmark in
the top line and the P badge in the footer line come from the SafelyYou
research page. This repo is public and the page is served by GitHub
Pages, so nothing internal goes in it: no sheet IDs, no internal notes,
no file paths on the page.

## Files

```
index.html                 the page, a hero and five sections
assets/css/research.css    the Bonnie stylesheet, unchanged
assets/css/additions.css   every rule added for this page
assets/fonts/              IBM Plex, with its Open Font License
assets/img/                images, if any are added
assets/favicon.svg         the Parallel Path P, Cadet on light tabs, Linen on dark
.nojekyll                  tells GitHub Pages to serve the files as they are
```

Every path is relative and the fonts are in the folder, so the page runs
from GitHub Pages, from a Claude artifact or straight off disk, with no
build step. Keep it that way: no CDN, no Google Fonts, no absolute
addresses.

## Rules for changes

- Never edit `research.css`. Put any new rule in `additions.css`, written
  with the ground's own values (`--bg`, `--ink`, `--mark`, `--tile`) so it
  works on every ground.
- If Michael sends a newer `research.css`, drop it in as is, then check
  that every block on the page still renders.
- Every figure on the page comes from the two research sheets (the AI and
  search audit, and the review sentiment study). Don't add a number that
  isn't in them.
- Quotes come only from the review study's quote bank, attributed by
  source, resort and month. No reviewer names.

## How the page is built

```html
<div class="band ground-night hero"> top line, title, contents </div>
<main>
  <section class="band section ground-linen" id="markets">
    <div class="wrap">
      <header class="section-head"> number, title, lede </header>
      <div class="part"> ... </div>
    </div>
  </section>
  ...
</main>
<div class="band ground-night"> footer line </div>
```

- **Grounds.** `ground-linen` for most sections, `ground-slate` for the
  ones to stress (Overview, What customers say), `ground-night` for the
  hero and footer.
- **Two halves.** In a `.part`, `part-side` holds the headline and its
  short explanation, `part-main` holds the evidence, `part-wide` runs
  across both. Under 900 wide they stack.
- **Frame.** The top line and the footer line carry the same labels.
  Change them in both places.
- **Contents.** Every section has a row in the hero's `<nav class="toc">`.
  Numbers are written by hand in the contents and the section heads.
  Renumber both when sections move.

## Blocks

From the Bonnie page, unchanged: stat row (`.stats`), big number
(`.big-stat`), bars (`.bars`, where `--w` is the value itself, never
scaled), data table (`.data-table` in a `.table-wrap`), quotes
(`.quotes`), rows (`.rows`), panel (`.panel`) and tiles (`.tiles`).

Added in `additions.css`:

- **Heat table.** A `.data-table.heat` whose `td.v` cells fill with the
  accent in proportion to `--v` (0 to 100). Add `.hot` to a cell at 45 or
  over so its figure stays legible.
- **Bar groups.** A `<p class="bar-group small-heading">` inside `.bars`
  labels the pair of bars under it.
- **Note.** `.note` on a `body-small muted` paragraph under a table or bars.
- **Frame logos.** `.frame-logo` holds the wordmark or the badge as an
  inline `<svg><use></svg>`, from the symbols at the top of the body.
- **Tiles** grow with their text instead of keeping the deck's ratio.
- **Verdict strip.** `.verdicts` holds one `.verdict` per market: the
  market as a `small-heading`, a one- or two-word verdict in `display-6`,
  one line of proof in `body-small`. Six across, three under 1200 wide,
  one on a phone.
- **Findings.** `.findings` holds four `.finding` cards, two across: a
  big figure in `display-3 stat-num`, the finding in `display-5`, one line
  of proof in `body-small`. The overview's short version.
- **Data links.** `.data-links` holds two outlined `a.data-link` boxes,
  one per spreadsheet: a "Download the data" label, the sheet's name, what
  is in it, and "Open the spreadsheet". The whole box is the link.
- **Links.** `a.link` reads as an underlined label. `.links` sets a row of
  them. A link still marked `data-pending` has no address yet.

## Copy

- The page speaks to Pet Paradise directly: "your resorts", "you".
- "Competitors" means Dogtopia, Camp Bow Wow and Best Friends Pet Hotel
  combined. Say so where a figure uses it. Never "chains".
- Sentence case for every heading.
- Headlines state the finding in words and carry no numbers. Numbers go
  in the body, the stats and the tables.
- No em dashes or semicolons in running sentences. Italics only for
  quotes, which the stylesheet sets.
- The page keeps the Parallel Path description, "Welcome to a world where
  wellness wins.", and stays `noindex, nofollow`.

## Print

Print to PDF from the browser. `research.css` flattens every ground to
white. `additions.css` keeps the heat table's shading in gray.
