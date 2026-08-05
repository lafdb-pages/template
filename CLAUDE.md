# CLAUDE.md

Context for working in this repo.

## What this is

This is a live site, connected to Cloudflare Pages. Pushing to `main`
deploys automatically — no manual step, no build trigger to run by hand.

## Stage: prototype, moving fast, on purpose

This site is being built quickly and may contain shortcuts that
wouldn't hold up in a mature production app — that's expected at this
stage, not a mistake to fix unprompted. Focus on what's being asked.

## Autodeploy

- Any push to `main` triggers a build and deploy automatically.
- Build command: `npm run build` (see `package.json`).
- Build output is served from the repo root (`.`).
- No separate "deploy" step exists or is needed — committing and pushing
  is the deploy action.
- A build normally takes well under a minute. If the site doesn't
  reflect a recent push after a few minutes, something in the build
  itself likely failed rather than the push not registering.

## Environment

- `SUPABASE_URL` and `SUPABASE_ANON_KEY` are available at build time
  automatically — no setup needed to use them, they're already injected.
- These are public/anon-scoped values, safe to reference in client-side
  code as normal for a Supabase frontend integration.

## What's already here

- `index.html` — starting page.
- `package.json` — build script.

Build on top of these directly rather than restructuring the project
layout unless asked to.
