# carebridge-docs

Living documentation for [CareBridge](https://github.com/blamechris/carebridge) — a healthcare platform with an AI oversight layer that catches cross-specialty clinical gaps.

Built with [Quartz 4](https://quartz.jzhao.xyz/) over an Obsidian vault (`content/`). Deployed to GitHub Pages and served at **https://www.blamechris.com/carebridge-docs/**.

## Local development

```bash
npm ci
npx quartz build --serve   # preview at http://localhost:8080
```

## Deploy

Push to `main` — the GitHub Actions workflow builds and publishes to the `gh-pages` branch automatically.

## Source of truth

The authoritative details live in the main [CareBridge repo](https://github.com/blamechris/carebridge) (`README.md`, `CLAUDE.md`, and `docs/`). This wiki mirrors them; see `CLAUDE.md` for the sync protocol.
