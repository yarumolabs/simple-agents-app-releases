# AGENTS.md — simple-agents-app-releases

> Read this before changing the public desktop release repository.

## Identity

This is the public binary destination for the Simple Agents Tauri desktop app.
It is not the TUI release repository and contains no private Tauri/Core source.

## Release ownership

**Policy effective and last verified: 2026-08-16.** Releases are owned by
`yarumolabs/simple-agents-tauri-app` and dispatched only through:

```bash
cd /path/to/simple-agents-tauri-app
npm run release -- --dry-run
npm run release
```

Never call `gh release create`, `gh release upload`, `gh release edit`, or the
Tauri workflow directly unless the human explicitly authorizes a recovery.
Never delete drafts, tags, releases, or assets speculatively.

## Required contract

Every published latest release must have exactly one macOS ARM64 `.dmg` and
signed `.app.tar.gz`, one signed Linux x64 `.deb`, one Windows x64 NSIS `.exe`
and signed `.nsis.zip`, plus `latest.json` with all three platform keys.

The source workflow creates a draft first and publishes only after strict
verification. A failed draft remains diagnostic state and is not latest.

## Actions cost

This repository has no GitHub Actions workflows. A documentation push consumes
no Actions minutes. Builds are charged to the private Tauri source repository
only after its guarded release CLI intentionally dispatches a workflow.

## Safe repository work

Before documentation changes:

```bash
git pull --rebase origin main
```

Never force-push. Preserve the binary-only role and keep this file and README
aligned with `simple-agents-tauri-app/docs/RELEASE.md`.
