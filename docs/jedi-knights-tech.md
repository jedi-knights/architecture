# jedi-knights.tech

Hugo-based marketing / landing site for the Jedi Knights portfolio.

- **Repo:** [`jedi-knights/jedi-knights.tech`](https://github.com/jedi-knights/jedi-knights.tech)
- **Static site generator:** [Hugo](https://gohugo.io/)
- **Theme:** [Ananke](https://themes.gohugo.io/themes/gohugo-theme-ananke/) (git submodule)
- **Deploy:** Fly.io — `jk-apex` serves the compiled `public/` dir
  as a static container (`caddy:alpine`), reachable at
  `jk-apex.internal:8080` over 6PN. The gateway
  (`jk-api-gateway`) routes everything that is not `/portal/*` to it
  once the apex path-mount lands. See
  [`portal-on-apex.md`](portal-on-apex.md).

## Why it exists in this portfolio

The portfolio repos live on GitHub and are discoverable to someone
already looking at the org page. `jedi-knights.tech` is the surface for
the people who aren't — product landing copy for shipped tools
(Holocron, astromech, Archivist once it launches), org identity, and
the long-form posts that don't fit in a README.

It's deliberately a Hugo site rather than a full web app: no backend,
no auth, no runtime deploy pipeline. Marketing copy is a `git push`
away; failure modes are "forgot to commit" rather than
"forgot to run migrations."

## Shape at a glance

```
jedi-knights.tech/
├── content/
│   ├── en/              # localized pages
│   └── posts/           # blog / announcement entries
├── themes/
│   └── gohugo-theme-ananke/   # git submodule
├── layouts/             # per-type overrides of theme templates
├── assets/              # images, favicon, CSS overrides
├── config.toml          # legacy config
├── hugo.toml            # current Hugo config
└── .github/workflows/   # ci.yml: Hugo build + fly deploy (jk-apex)
```

Local preview:

```bash
hugo server -D        # watches content/, rebuilds on save
```

## Portfolio conventions it does *not* inherit

Because this is a static Hugo site with no runtime, several fleet
conventions don't apply:

- **No OpenTelemetry.** No runtime to instrument.
- **No audit events.** No user-facing operations on this surface.
- **No `go-platform` dependency.** Not a Go service.
- **No Conventional Commits requirement in the strict fleet sense** —
  the repo itself uses `semantic-release` for its CHANGELOG, but that
  is scoped to the site, not the fleet.

What it *does* share:

- **Convention-driven content directory shape** so cross-posting from
  Markdown in sibling repos stays mechanical.
- **Markdown + Hugo shortcodes only** — no site-specific JavaScript
  framework, consistent with the architecture repo's "pure Markdown"
  convention.

## Related trajectories

- [`portal-on-apex.md`](portal-on-apex.md) — proposed subpath mount of
  the portal (`/login`, `/signup`, `/account`) under this site's
  apex, plus a shared theme bundle so both surfaces share colors and
  chrome. Design draft, not scheduled.

## Reference

- Hugo docs: [`gohugo.io`](https://gohugo.io/)
- Theme docs: [Ananke](https://themes.gohugo.io/themes/gohugo-theme-ananke/)
