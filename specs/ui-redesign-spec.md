# UI Redesign — Spec

> Status: implemented (#67). Kept as the record of the design; do not
> rebuild it. This file describes the shipped behavior.

Restyle on top of [#66](https://github.com/slandath/news/pull/66) (Pure CSS
conversion). Merge #66 first; this spec replaces its flat banner/white/green
look and its breadcrumb navigation. No behavior changes: same four pages,
same routes, same data, no JavaScript.

Related local notes: `ui-polish-spec.md` (relative dates, dark mode,
self-hosted CSS) still applies, but re-read its items against the palette
and navigation below before implementing them.

## Complaints addressed

- White + green color scheme goes away entirely.
- No breadcrumb trails and no "Home" list item on any page.

## Color scheme — "Harbor"

Flat colors only, no gradients. Light theme; the dark-mode follow-up in the
polish spec should re-derive these tokens rather than invent new ones.

| Token   | Value     | Use                                    |
| ------- | --------- | -------------------------------------- |
| ink     | `#1c2733` | Body text (dark slate, never gray)     |
| mist    | `#e9edf1` | Page background (pale slate)           |
| card    | `#ffffff` | Feed rows and article surface          |
| line    | `#d9e0e8` | Row dividers and card borders           |
| navy    | `#15324c` | Header bar background                  |
| amber   | `#c98a12` | Active section marker, sparingly       |
| link    | `#0b5cad` | Body links                             |

Body text is near-black slate on white surfaces; muted dates may use
`#5a6b7c` (never lighter). Banner green, Bulma leftovers, and Pico grays
are all gone.

## Navigation (all pages)

One shared header, no trails:

```html
<header class="topbar">
  <nav class="wrap pure-menu pure-menu-horizontal topnav" aria-label="Site">
    <a href="/" class="pure-menu-heading pure-menu-link">Tom's News</a>
    <ul class="pure-menu-list">
      <li class="pure-menu-item pure-menu-selected">
        <span class="pure-menu-link" aria-current="page">SECTION LABEL</span>
      </li>
      <li class="pure-menu-item nav-add">
        <a href="/add" class="pure-menu-link">Add a feed</a>
      </li>
    </ul>
  </nav>
</header>
```

- The header's `nav` is the one navigation landmark, labeled "Site" for
  screen readers. The brand heading is the only home link; there is no
  "Home" menu item and no breadcrumb trail anywhere.
- `SECTION LABEL` is plain text (`span`, not a link): `Feeds`, the feed
  title, `Article`, `Error`, or `Add a feed`. It carries
  `aria-current="page"`.
- The `Add a feed` link (`/add`, added by #75) sits at the right of the bar
  on every page except the add page itself, where the label already names
  it. It is the in-app route to the form that `specs/add-feed-spec.md`
  requires.
- The selected item gets an amber underline via one custom rule; no other
  menu chrome. Pure dropdowns are out of scope (they need JavaScript, and
  this app ships none).

## Layout — Pure grids (responsive)

Pull in the responsive grid file alongside the base stylesheet, same two
links on every page:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/purecss@3.1.0/build/pure-min.css"/>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/purecss@3.1.0/build/grids-responsive-min.css"/>
```

Per the Pure docs, plain `pure-u-*` units are unresponsive; the `pure-u-1
pure-u-md-*` pattern stacks on phones and splits on medium screens and up.

- **Home**: white cards (`.feed-card`, border `line`, radius 6px, padding
  `1em 1.25em`), one per feed, title link at 1.1em. Cards stack full width
  on all sizes; no grid needed.
- **Feed**: rows (`.feed-item`, `card` surface, bottom border `line`) in a
  `pure-g`: title `pure-u-1 pure-u-md-3-4`, date `pure-u-1 pure-u-md-1-4`
  right-aligned on desktop via `pure-u-md-*` only. This layout takes
  precedence over the polish spec's earlier "title above date": they stack
  on phones and sit side by side from medium screens up. Dates use the
  relative format from the polish spec when available, raw `Published`
  otherwise.
- **Article**: narrow measure (max-width 44em, `card` surface, padding),
  title, one meta line (`From {Feed}` link where a feed is known — a single
  contextual link, not a trail), paragraphs at 1.6 line-height, and the
  outbound link as `<a class="pure-button">Source</a>` instead of a bare
  text link.
- **Error**: centered card with the status title, message, and
  `<a class="pure-button pure-button-primary" href="/">Back to feeds</a>`.
  Keep `role="banner"`/`role="main"` and the `color-scheme: light` meta.

## Shared style partial

Extend the existing `SiteStyle` partial in place (still the only custom
CSS): palette tokens, `.topbar`/`.topnav` (navy bar, white brand, amber
selected underline), `.wrap` widths, `.feed-card`, `.feed-item` + `.pubdate`,
`.para`, `.truncate` (already defined), and `.pure-button` color tuning only
if Pure's default blue clashes with `link` — otherwise leave Pure's buttons
alone.

## Non-goals

- No dark mode in this pass (polish spec item, re-derive from these tokens).
- No relative dates in this pass (polish spec item; layout reserves the slot).
- No self-hosted CSS in this pass (polish spec item; link URLs stay CDN).
- No JavaScript, no dropdowns, no new routes, no markup from feeds/articles
  reaching templates unescaped (`templ.Raw` stays banned).

## Acceptance criteria

- [ ] #66 merged first; this builds on its templates and `SiteStyle`.
- [ ] No breadcrumb trail, no "Home" menu item, no green, no white page
      background without the mist surround. Check the markup and CSS the
      templates emit: in `internal/templates/*.templ`, outside `//` and
      `<!-- -->` comments, `breadcrumb`, `is-primary`, `Bulma`, and `pico`
      (case ignored) appear nowhere. Specs, generated `*_templ.go`, Go
      comments, test messages, and feed or article text are out of scope.
- [ ] The same two stylesheet links on all four pages.
- [ ] `go tool templ generate` re-run; generated output committed.
- [ ] `gofmt -l .`, `go tool templ fmt -fail .`, `go vet ./...` clean.
- [ ] `go test ./... -race` green; rendering tests updated for new classes
      where they pin markup (escaping assertions must stay verbatim).
- [ ] Screenshots at 390px and 1280px attached to the PR: header, feed
      rows, article measure, error card.
