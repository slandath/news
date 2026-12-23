# Add-Feed Form — Spec

> Status: implemented (#73, #75). Kept as the record of the design; do not
> rebuild it. This file describes the shipped behavior.

For [#69](https://github.com/slandath/news/issues/69). A user running the
server can add their own feed through a one-field form; no code edits, no
redeploys. Builds on the section grouping (News/Sports) and the feed cache,
both of which absorb user feeds with no changes.

## Storage

User feeds persist as JSON in a flat file, default `./user-feeds.json`,
overridable by a `FEEDS_FILE` env var (documented in README and
`.env.example`). Shape: `[{"title": ..., "url": ..., "section": ...}]`.

- `internal/feeds/store.go`: `LoadUserFeeds(path) ([]Feed, error)` and
  `SaveUserFeeds(path, feeds) error`. Missing file means an empty list, not
  an error; a corrupt file fails startup loudly rather than silently
  dropping feeds.
- `main.go` loads the file at startup and appends it to a copy of
  `feeds.All`; the store path travels in `app.Deps`. The app keeps two
  slices: `feeds` (everything, fetchable and listed) and `userFeeds` (the
  subset that gets saved). A successful add appends to both and rewrites
  the file.
- `feeds.All` and its tests stay exactly as they are — hardcoded feeds are
  untouched.

## Request flow

- `GET /add` renders the form: one required URL field, one section dropdown
  (News default, Sports other), and a slot for an error message.
- `POST /add` reads the form, trims the URL, and validates in order:
  1. Non-empty, `https://` only, matching the handler's existing URL rules.
  2. Section is News or Sports, else 400 (never trust the dropdown). An
     omitted or empty `section` defaults to News before this check, so it
     is accepted; any other value is rejected.
  3. Not already listed, compared against all feeds with `sameFeedURL`:
     scheme and host match case-insensitively, a default port (`:443`,
     `:80`) matches a bare host, an empty path matches `/`, and userinfo and
     query must match exactly (unparsable URLs fall back to an exact string
     match). So `https://example.com:443/port.xml` duplicates
     `https://example.com/port.xml`. A duplicate re-renders the form noting
     it already exists; nothing is saved. The check runs again under the
     write lock at save time, so concurrent adds cannot both land.
  4. Fetch and parse with the app's existing parser (timeout and UA apply):
     unreachable or unparsable re-renders the form with a plain-language
     error; nothing is saved or cached. A parsed feed with an empty title
     is rejected the same way.
- Success takes the feed's own `<title>` as the display title, appends with
  the chosen section, saves the file, and answers `303 See Other` to the
  new feed's `/feed` page.

Validation and fetch failures (steps 1–4, plus the feed-count cap) re-render
the form with status 400 and the message inline. That is the one place a 400
carries HTML instead of plain text — justified by form UX, and recorded in
the `AGENTS.md` error-surface rule ("400s are plain text … except
`POST /add`"). A failure to save the store file is a server fault, not a bad
submission: it logs `save user feeds` and answers 500 with the standard
error page, and nothing is added in memory.

## Grouping fix this requires

`handleHome` currently opens a new section whenever the title differs from
the previous feed, so a user-added News feed landing after Sports would
split News in two. Change grouping to merge by section title (first-seen
order still decides News-before-Sports). Existing home tests still pass;
add one with interleaved sections proving the merge.

## Concurrency

Adds happen at request time, so `App.feeds`/`userFeeds` move behind a
`sync.RWMutex`: write lock on add, read locks in `handleHome`,
`configuredFeed`, and the article breadcrumb lookup. Handlers already run
concurrently; this just makes the new mutation safe.

## Tests (all offline, stub transports)

- `GET /add` renders the form with both section options and no error slot
  filled.
- `POST` with a stub-served feed URL: 303 to the new feed page, feed on
  home under the right section, second identical POST reports the
  duplicate, nothing saved twice.
- `POST` with a bad URL, an unreachable feed (stub transport error), an
  unparsable body, and an empty title: each 400s with a readable message
  and no state change.
- Persistence: add with a `t.TempDir()` store path, reload the file with
  `feeds.LoadUserFeeds`, compare.
- `feeds` package: round-trip test for the store helpers (missing file →
  empty, corrupt file → error).

## Non-goals

- No editing or deleting feeds.
- No change to article extraction: a new feed's domain follows the existing
  site-config rules (redirect as today) until the generic extractor (#70)
  lands.
- No auth on the form (single-operator server; note it, don't build it).

## Acceptance criteria

- [ ] Form reachable from home; one required field; section defaults News.
- [ ] Valid add → 303 to the new feed page; feed listed and fetchable at
      once, cached like the rest.
- [ ] Every validation and fetch failure above → 400 + message, nothing
      saved; a store write failure → 500 error page, nothing added.
- [ ] Restart with the store file keeps user feeds (covered by the
      persistence test, plus one real restart check).
- [ ] `go tool templ generate` re-run; output committed.
- [ ] `gofmt -l .`, `go tool templ fmt -fail .`, `go vet ./...` clean.
- [ ] `go test ./... -race` green, `go tool golangci-lint run ./...` 0 issues.
- [ ] README documents the flow and `FEEDS_FILE`; `.env.example` lists it;
      the `AGENTS.md` error-surface rule names `POST /add` as the one HTML
      400.
