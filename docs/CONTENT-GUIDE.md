# Content guide

How to add or edit site content without touching component code. All of
it lives in `data/`.

## Adding or editing a project (`data/projects.js`)

`PROJECTS` is an ordered array — it's the grid order on the home page.
(The hero slides are videos listed in `components/Hero.js` and don't use
project data; see `COMPONENTS.md`.)

Each entry:

```js
{
  id: 'kramer',                 // unique, used as React key + PROJECTS lookup in nav
  title: 'Restaurant Kramer - Light That Fire',
  type: 'Hospitality',          // shown as the small label on the tile + detail meta row
  place: 'Berlin-Neukölln, DE',
  year: '2026',
  splats: '2M',                 // shown in the detail page's spec row
  area: '160 m²',
  capture: '3 hr · 677 Photos',
  url: 'https://gospl.io/tours/space_kramer/',  // omit entirely for "coming soon" projects
  img: `${BASE}/assets/projects/kramer.jpg`,     // tile + detail background
  lead: 'Mixology and Fine Dining cooked over open fire in Neukölln,',
  body: [
    'First paragraph...',
    'Second paragraph, can include [markdown-style links](https://example.com).',
  ],
}
```

- **`url` is the switch that turns a project from "static preview" to
  "live tour."** Leave it out (don't set it to `''` or `null` — omit the
  key) to get the "Coming soon" badge and no tour button/iframe; see
  `components/Detail.js` and the Solar Eclipse Tempelhof entry for a
  worked "coming soon" example, including putting "COMING SOON!" in the
  `title` itself (there's no separate "status" field — the convention is
  to say it in the title).
- **`hidden: true` takes a project off the site without deleting it.**
  `data/projects.js` defines `ALL_PROJECTS` and exports
  `PROJECTS = ALL_PROJECTS.filter((p) => !p.hidden)`, so hidden entries
  vanish from the grid and "Tours live" count. Leave a short
  comment on the flag (e.g. `// on hold`).
- **`splats`, `area` and `capture` are optional.** `components/Detail.js`
  skips any spec that is missing instead of rendering an empty value.
- **`img` must be prefixed with `${BASE}`** (the module-level
  `const BASE = process.env.NEXT_PUBLIC_BASEPATH || ''`) — a bare
  `/assets/...` path breaks on the GitHub Pages preview. Drop the actual
  file in `public/assets/projects/`.
- **`body` is an array of paragraphs**, not a single string with `\n` —
  each entry renders as its own `<p>`. Inline links use
  `[visible text](https://...)` and are parsed by `components/Detail.js`'s
  `renderBodyLinks`; only `http(s)://` URLs match.
- Removing a project's `url` later (e.g. a tour goes offline) is enough
  by itself to flip it back to "coming soon" styling — no other field
  needs to change, and `data/stats.js`'s "tours live" count updates
  automatically (see below).

## Stats (`data/stats.js`)

```js
export const STATS = [
  { value: '74M+', label: 'Splats rendered' },
  { value: `${PROJECTS.filter((p) => p.url).length}+`, label: 'Tours live' },
  { value: '3+', label: 'Countries' },
]
```

Only the middle entry is derived; the other two are hand-maintained
strings and won't update themselves — if total splat count or country
count changes, edit those literals directly.

## Process steps (`data/process.js`)

Four `{ num, title, body }` entries rendered as the numbered columns
under "About GoSPL". `num` is a display string (`'01'`, `'02'`, ...), not
used for sorting — array order is display order. Adding or removing a
step changes the grid's column count in CSS too (`.process` is
`grid-template-columns: repeat(4,1fr)` on desktop) — see
`components/ProcessSteps.js` / `DESIGN-SYSTEM.md`'s breakpoint table if
you change the count away from 4.

## Founders & locations (`data/team.js`)

`FOUNDERS` entries are `{ id, name, splat, img }`. `splat` is a PLAY tour
URL (`https://gospl.io/tours/team_<name>/`, content in
`content/team_<name>/` in the PLAY repo) that is embedded live as an iframe on desktop
(≥821px, mounted only once the card scrolls near the viewport). `img` is a
still of the same framing (`public/assets/team/<id>.jpg`, portrait 4:5),
shown on mobile as a link to `splat`. Stills are on a white background to match the live tour, and `.founder-media` uses `--paper` (white) so the card blends with the embed while it loads. If the still is missing, the card
shows the person's initials.

Contact cards live at `public/hannes.vcf`, `public/nik.vcf` and
`public/ivan.vcf` (vCard 3.0, photo embedded as base64), served at
`/hannes.vcf`, `/nik.vcf` and `/ivan.vcf` (Ivan's added in PR #27). The phone-wallpaper QR codes link to them, so edit contact
details in place and keep the filenames — see `FEATURE-REGISTRY.md`.
iOS only imports the photo if every line is folded to ≤75 octets
(RFC 2426: continuation lines start with a space) and the photo is small
(~300 px), so keep both when regenerating a card (PR #26).

`LOCATIONS` entries are `{ id, label, name, place, url, body }` and are
rendered as the "Where to find us" columns.

## Legal / static pages

`app/imprint/`, `app/impressum/`, `app/privacy-policy/`,
`app/datenschutz/`, `app/accessibility/`, `app/barrierefreiheit/` are
plain JSX, not data-driven — edit the page file directly. Each
English/German pair cross-links to its counterpart (`legal-lang` link) —
**update both files together**, since nothing enforces the pairing in
code; a change made to only one side leaves the language switcher
pointing at stale content on the other. `.legal-updated` timestamps
("Last updated: ...") are hand-typed strings — bump them when the
content actually changes, since nothing does this automatically.
