# Timmy's Personal Website

A deliberately small static website: two cards centered over the unchanged
full-viewport generative p5.js animation. Wide screens place status on the left
and a wider Work card on the right; narrow screens place Work below status.

Work contains Daniel Barter et al. (2026), [Machine-learning decoders for
fusion-based quantum computing in real time](https://arxiv.org/abs/2611.13630).
This is the rendered page's one ordinary citation link; it makes no automatic
external requests. The page has no email addresses, social profiles, remote
fonts, analytics, or API calls.

Live at [timmy.sh](https://timmy.sh).

## Current development

Use the Node version recorded in `.nvmrc` and install the pinned npm dependency
graph:

```sh
npm ci
npm run dev
```

Available commands:

```sh
npm run check
npm run build
```

`check` runs strict TypeScript checking and a production build. `build` writes
the deployable site to the ignored `out/` directory.

## Project map

- `index.html`: document structure, status copy, and Work citation
- `src/main.ts`: page entry point and animation lifecycle
- `src/sketch.ts`: typed p5 animation
- `src/styles.css`: layout and presentation
- `docs/`: architecture and refresh documentation
- `AGENTS.md`: working conventions and project-specific context

## Status

The Nuxt implementation was replaced by a static TypeScript and Vite build. The
previous implementation remains recoverable at baseline commit `ee34c83`.

The site is hosted by Cloudflare Pages and deploys from `master` using:

- Root directory: `/`
- Build command: `npm run build`
- Build output directory: `out`
