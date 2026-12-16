# AI Agent Guidelines

RSS Feed Reader: lightweight stdlib `net/http` server (pure Go 1.27, no Node/TS). Fetches RSS/Atom from a hardcoded list, parses with `gofeed`, extracts article text via site-specific goquery selectors, strips all markup, renders with committed templ output. Endpoints: `/`, `/feed?url=`, `/article?url=` (optional `&feed=`), `/health`, `/favicon.ico`.

## Specs

- Specs live in `specs/<feature>.md` and are source of truth for scope and acceptance.
- Implement exactly what the active spec says; on conflict, spec wins over chat and prior code.
- If no spec is named, ask which one governs before building.

## Agent Routing

- Coordinator plans, workers execute: fan bulk/subagent work to Ember (`muse-ember-1.0`, low effort), keep coordination on Spark High.
- Escalate only on complexity: multi-file, ambiguous spec, or failing tests go to Spark High, then Wonder for architecture/hard debug.
- Never use Wonder for renames, single-file edits, or triage.

## Commands

- `go run .` — dev server on `http://localhost:3000`
- `go tool templ generate` after any `.templ` edit; generated `*_templ.go` files are committed, CI fails if stale
- `go test ./... -race` must be green for every code change; `gofmt -l .`, `go tool templ fmt -fail .`, `go vet ./...`, `go tool golangci-lint run ./...` must be quiet
- Tests run offline: stub `http.RoundTripper` serves `testdata/`; real `gofeed` parser and scraper run against fixtures — never mock them
- New scrape target ⇒ `configs.go` entry + `testdata/<site>.html` + `internal/fixtures` entry (all three; `TestConfigsAndFixturesPair` enforces it)
- Dependabot bump ⇒ re-run the whole suite (new linters surface findings); govulncheck reachable hits mean upgrade now

## Official references

- Go docs: `go.dev/doc`, Effective Go, `pkg.go.dev/std` (repo rules win); MCP: official `github.com/modelcontextprotocol/go-sdk`, `gopls` built-in MCP server, `pkg.go.dev` MCP endpoint.

## Non-negotiables
### XSS safety

- Never `templ.Raw`; `${}` escaping is the only line of defense
- Scraped text stays plain text (node `.Text()` only, never outer HTML); never render `gofeed` `<description>`; templates receive prebuilt hrefs and plain strings

### Error surface (deliberately mixed — don't unify)

- Contract lives in `internal/app/app_test.go` (every status/body asserted; CI fails on drift) — read the tests and `internal/app/errors.go` before touching error paths
- 400s are plain text from handlers (never the error template) except `POST /add`; 302s use hand-written `redirect()` (never `http.Redirect`); timeouts via `scrape.IsTimeout`, never string-match; `slog.Error` on every error path

### Feed data, URLs, and hosts

- `feeds.All` order is hardcoded display order — never sort; user entries append in persisted order
- Configured title overrides feed `<title>`; empty `?url=` falls back to `feeds.All[0]` (200); only configured feed URLs are fetchable; missing `pubDate` renders empty
- Lowercase hostname before the `Configs` lookup (keys have no `www.`); assert on decoded query values (`Encode` sorts to `feed=…&url=…`); `&amp;` in hrefs is correct

### Code conventions

- Errors returned explicitly, wrap `%w`, match with `errors.Is`; no `panic` outside `init`/startup; `ctx` first param
- Slice strings as `[]rune`; interfaces defined at the consumer (`app.Deps`); inject `*http.Client` so tests stub transports; sub-packages never import `app`

## Key files

- `main.go` — `PORT` (3000), routes, shutdown, favicon; `generate.go` — drives templ; `internal/app/` — handlers, middleware, href builders, error surfaces
- `internal/feeds/feeds.go` — hardcoded list in display order; `internal/rss/` — fetch/timeout wrapper; `internal/scrape/configs.go` — per-site selectors
- `internal/templates/` — `.templ` sources + committed output; `internal/fixtures/` + `testdata/` — hostile-payload expectations
