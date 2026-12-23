# UI Polish Pass — Spec

Small, additive polish on top of [#63](https://github.com/slandath/news/issues/63)
(Pure CSS conversion). This spec assumes #63 is done: one framework, same four
page templates. No redesign, no JavaScript, no change to the scraping or
caching behavior.

## Non-goals

- No new pages, routes, or endpoints, with one exception: if item 6
  self-hosts the stylesheet, its single content-hashed stylesheet route is
  allowed.
- No change to the error surfaces in `AGENTS.md` (status codes, plain-text
  400s, redirect behavior).
- No markup from feeds or articles ever reaches the templates unescaped;
  `templ.Raw` stays banned and all new text goes through `{ ... }`.

## Work items

### 1. Feed list readability (`internal/templates/feed.templ`)

The feed page is currently a flat wall of links with raw date strings. Keep
the same data, make it scannable:

- Render each item as a separated row (border or card-lite via Pure grids).
  The shipped redesign (`specs/ui-redesign-spec.md`, #67) already does this
  and its layout wins: title and date stack on phones and sit side by side
  from medium screens up. Do not change it to title-above-date.
- Show relative times ("3h ago") when the date parses, falling back to the
  raw `Published` string otherwise. `gofeed` already exposes
  `PublishedParsed`; the handler in `internal/app/app.go` (`handleFeed`) is
  the place to format, keeping templates dumb. Never render the literal
  `undefined`, per `AGENTS.md`.
- No description snippets: `AGENTS.md` forbids rendering `gofeed`
  `<description>` in any form, escaped or not, so items stay title + date.

### 2. Remove the dead `truncate` class (`internal/templates/feed.templ`)

The feed breadcrumb uses `class="truncate"`, which no loaded framework
defines, so it does nothing. Either implement it for real (scoped CSS:
`white-space: nowrap; overflow: hidden; text-overflow: ellipsis;` on that
crumb) or delete the class. Server-side `truncate()` already shortens the
text; the CSS is belt and suspenders for narrow screens.

### 3. Home page breadcrumb (`internal/templates/home.templ`)

A breadcrumb with a single self-link ("Home" pointing at the current page) is
decoration, not navigation. Remove it on the home page and keep the header
spacing consistent with the other pages (same section padding, no layout
shift).

### 4. One voice for branding

The tab title says "Tom's News" while the home hero says "News Feeds". Pick
one and use it in both places (and keep `<title>` per page meaningful:
feed/article pages already use their own titles — keep that).

### 5. Dark mode on all pages

Only the error page currently declares `color-scheme`. Add
`<meta name="color-scheme" content="light dark"/>` to every page and add a
small custom `prefers-color-scheme` block for background/text/link colors.
Pure CSS ships no dark theme, so this is the one hand-written CSS in the
project — keep it to variables and link colors, not a second design system.

### 6. Self-host the stylesheet (optional but recommended)

The pages currently pull CSS from a CDN on every load. Vendoring the Pure
modules and serving them locally (embedded with `go:embed`, following the
favicon pattern in `handleFavicon`) removes the third-party request and fits
the caching work already in the app. Because the response is
`Cache-Control: public, max-age=31536000, immutable`, the URL must change
whenever the bytes do: serve it at a content-hashed path such as
`/styles.<first 12 hex of sha256>.css`, computed once at startup from the
embedded bytes and passed to templates as a prebuilt href. Any other path,
including a stale hash, is 404. If vendored, pin the Pure version in a
comment and note the upgrade path.

## Acceptance criteria

- [ ] #63 merged first; this work builds on a single framework.
- [ ] `go tool templ generate` re-run; generated `*_templ.go` committed.
- [ ] `gofmt -l .`, `go tool templ fmt -fail .`, `go vet ./...` clean.
- [ ] `go test ./... -race` green; any changed rendering covered by template
      tests (existing tests don't pin framework classes, confirm that holds).
- [ ] Home, feed, article, and error pages checked at 390px and 1280px widths
      (screenshots in the PR).
- [ ] No new outbound requests on page load when CSS is self-hosted;
      otherwise only the two existing Pure links (`pure-min.css` and
      `grids-responsive-min.css`), with no others added.
- [ ] If self-hosted: the stylesheet URL carries a content hash, and a test
      proves a changed embed yields a different href.

## Verification

`go run .`, open `/`, `/feed?url=…`, an `/article?url=…`, and trigger a 502
page. Confirm: rows are separated with relative times, no self-only crumb on
home, branding reads consistently, dark mode follows the OS setting, and (if
item 6) the stylesheet comes from the app with a long cache header.
