# Generic Extractor Fallback — Spec

For [#70](https://github.com/slandath/news/issues/70). Builds on the current
`main`: #59 gates fetching on status (>= 400 is a fetch failure that
redirects), and the #62 cache only stores 2xx successes, so fallback results
flow through unchanged — anything extracted here is 2xx-derived and cached
like a configured result.

## Current behavior

`handleArticle` (`internal/app/app.go`) lowercases the host, strips `www.`,
and looks it up in `scrape.Configs`. On a hit it calls `Extract`, which
returns title, paragraphs, status, and error (`internal/scrape/scrape.go`):
timeouts become 504 via `scrape.IsTimeout`, other errors 302 back to the
source. On a config miss the handler redirects without fetching anything.

## Design

Invert the miss path into a chain: site config first, generic extractor
second, redirect last. Concretely:

- Refactor the fetch half of `Extract` into an unexported helper, e.g.
  `fetchDocument`, that builds the request, sets the User-Agent, enforces
  the >= 400 gate, reads the capped body, and parses the document. `Extract`
  keeps its signature and applies the configured selectors; a new
  `ExtractGeneric` shares the helper and applies the cascade below. Both
  keep the `(title, paragraphs, statusCode, err)` shape so the handler and
  cache logic do not change.
- `handleArticle` calls `Extract` when a config exists and `ExtractGeneric`
  otherwise. Error mapping is untouched: timeout → 504, anything else →
  302, including a fallback that yields nothing usable.
- Usable means at least one body paragraph and a non-empty title. Anything
  less redirects, preserving the #59 precedent that empty pages are not
  rendered.

## The cascade (first hit wins)

1. Paragraphs inside `<article>` (`article p`, text-only via the existing
   `texts()` helper, which is the structural guarantee that markup never
   reaches the templates).
2. Else paragraphs inside `<main>`.
3. Else the highest text-density `div`/`section`: score each candidate as
   words minus three per link, pick the maximum, ties go to document order.
   Deterministic and explainable; no heavier heuristics.
4. Title from `meta[property="og:title"]` content, falling back to `<title>`,
   then the first `h1`.

## Fixture placement (read before implementing)

The new fixture must NOT go in `fixtures.Articles`: `TestConfigsAndPairs`
enforces a strict 1:1 between that map and `Configs`, and the whole point of
the fallback is an outlet with no config. Add `testdata/generic-article.html`
(a typical CMS page with `<article>`, plus hostile `alert(1)` markup and an
`onerror` handler to prove stripping) and load it locally in the scrape
tests with inline expectations, following `fixtures_test.go`'s `loadFixture`
pattern.

## Tests

- Unit: each cascade step in isolation (article present; article absent but
  main present; neither, dense-div win; title chain `og:title` → `<title>`
  → `h1`; empty body and empty title each count as unusable).
- Handler: an unconfigured domain with an extractable body renders 200; an
  unextractable one still 302s. Existing redirect-path tests keep passing;
  the unconfigured-domain test that asserts a no-fetch redirect must now
  assert an attempted fetch instead.
- Pairing and selector-sync tests are untouched; no config is added.

## Non-goals

- No headless browser, no paywall handling, no video-page extraction.
- The optional zero-paragraph rule declined in #59 stays declined.
- No template changes, no config-format changes, no feed-list changes.
- No `templ.Raw`, no markup in extraction output — the text-only invariant
  in `AGENTS.md` holds for the new code path too.

## Acceptance criteria

- [ ] `ExtractGeneric` shares the fetch gate with `Extract` (UA header,
      >= 400 rejection, 10 MiB cap) — no duplicated request logic.
- [ ] Handler order is config → generic → redirect; timeouts still 504.
- [ ] `go tool templ generate` clean (no template changes expected, verify).
- [ ] `gofmt -l .`, `go tool templ fmt -fail .`, `go vet ./...` clean.
- [ ] `go test ./... -race` green, `golangci-lint run ./...` 0 issues.
- [ ] README documents the extraction order (config → generic → redirect).

## Validation

Unit tests prove each cascade step offline with fixtures. Handler tests
prove the chain end to end with stub transports. As a final check,
exercise one real unconfigured article URL through a local run and confirm
a 200 with extracted text — then delete nothing, commit nothing extra.
