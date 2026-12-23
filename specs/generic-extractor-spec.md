# Generic Extractor Fallback — Spec

> Status: not built. #70 was closed without implementation. Do not start
> this spec unless `specs/active.md` points here.

For [#70](https://github.com/slandath/news/issues/70). Builds on the current
`main`: #59 gates fetching on status (>= 400 is a fetch failure that
redirects), and the #62 cache only stores 2xx successes. A generic result
is rendered and cached only when it is usable (2xx, a non-blank title, and
at least one non-blank paragraph; see Design). The usability check runs
before both cache insertion and rendering, so an unusable 2xx page is never
cached and a later cache hit cannot render it. A 3xx the client did not
follow (e.g. a 304 with no `Location`) is unusable and redirects to the
source. Configured extraction keeps its current cache behavior unchanged.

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
  keep the `(title, paragraphs, statusCode, err)` shape. The one handler and
  cache change: on the generic path, the usability check gates the cache
  write, so the cache only ever holds usable generic results.
- `handleArticle` calls `Extract` when a config exists and `ExtractGeneric`
  otherwise. Error mapping is untouched: timeout → 504, anything else →
  302, including a fallback that yields nothing usable.
- Usable means a 2xx status, at least one non-blank body paragraph, and a
  non-blank title (blank means empty after `strings.TrimSpace`). Anything
  less redirects, preserving the #59 precedent that empty pages are not
  rendered.

## Prerequisite: pin the dial to the vetted address

Today `ssrf.DialPublicIP` resolves the host, checks every address, then
dials the hostname again (`internal/ssrf/ssrf.go`). A second DNS answer can
point at a private address. That window is accepted only because the
scraper fetches configured news outlets. The generic fallback fetches any
host a feed links to, so before it ships, `DialPublicIP` must dial one of
the addresses it just checked (`net.JoinHostPort(ip.String(), port)`), not
the hostname. TLS still verifies the right name: `http.Transport` takes
`ServerName` from the request URL, not the dial address. Add a test with a
stub resolver that answers public first and private second, proving the
second answer is never dialed.

## The cascade (first hit wins)

`texts()` returns every matched node's text, blank ones included. A step
"hits" only if at least one of its paragraphs is non-blank after
`strings.TrimSpace`; blank paragraphs are dropped from the result. So
`<article><p> </p></article><main><p>Story</p></main>` falls through to
step 2 and returns `Story`.

1. Paragraphs inside `<article>` (`article p`, text-only via the existing
   `texts()` helper, which is the structural guarantee that markup never
   reaches the templates).
2. Else paragraphs inside `<main>`.
3. Else the highest-scoring `div`/`section`, scored on its own direct `p`
   children only (not descendants), so a wrapper never outscores the story
   it contains just by also holding footer prose. Score is words in direct
   `p` children minus three per link inside them; pick the maximum, ties go
   to document order. Deterministic and explainable; no heavier heuristics.
4. Title from `meta[property="og:title"]` content, falling back to `<title>`,
   then the first `h1`.

## Fixture placement (read before implementing)

The new fixture must NOT go in `fixtures.Articles`: `TestConfigsAndFixturesPair`
enforces a strict 1:1 between that map and `Configs`, and the whole point of
the fallback is an outlet with no config. Add `testdata/generic-article.html`
(a typical CMS page with `<article>`, plus hostile `alert(1)` markup and an
`onerror` handler to prove stripping) and load it locally in the scrape
tests with inline expectations, following `fixtures_test.go`'s `loadFixture`
pattern.

## Tests

- Unit: each cascade step in isolation (article present; article absent but
  main present; neither, dense-div win; a story `div` nested in a wrapper
  that also holds footer paragraphs selects the story, not the wrapper;
  title chain `og:title` → `<title>`
  → `h1`; empty body and empty title each count as unusable; a blank-only
  `<article>` falls through to `<main>`).
- Cache: an unusable 2xx generic page is not cached, so a second request
  fetches again and still redirects.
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
- [ ] `DialPublicIP` dials a vetted IP, never re-resolves the hostname.
- [ ] `go tool templ generate` clean (no template changes expected, verify).
- [ ] `gofmt -l .`, `go tool templ fmt -fail .`, `go vet ./...` clean.
- [ ] `go test ./... -race` green, `go tool golangci-lint run ./...` 0 issues.
- [ ] README documents the extraction order (config → generic → redirect).

## Validation

Unit tests prove each cascade step offline with fixtures. Handler tests
prove the chain end to end with stub transports. As a final check,
exercise one real unconfigured article URL through a local run and confirm
a 200 with extracted text — then delete nothing, commit nothing extra.
