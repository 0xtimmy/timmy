# Architecture

## Purpose

This repository contains a deliberately small, mostly static personal website:
a centered two-card layout over an unchanged full-viewport generative p5 animation.
It should remain easy to understand, reproduce, maintain, and deploy.

## Priorities

1. Keep the site small.
2. Retain TypeScript and the p5 animation.
3. Minimize direct and transitive dependencies.
4. Produce static files that can be hosted anywhere.
5. Add structure only for a concrete need.

## Selected architecture

The site is one static HTML document built with TypeScript and Vite:

```text
.
├── docs/
├── src/
│   ├── main.ts
│   ├── sketch.ts
│   └── styles.css
├── out/                 # generated, never authored
├── index.html
├── README.md
├── AGENTS.md
├── package.json
├── tsconfig.json
└── vite.config.ts
```

- `index.html` owns semantic document structure, status copy, and Work citation.
- `main.ts` owns startup and development lifecycle cleanup.
- `sketch.ts` owns p5 setup, drawing, and teardown.
- `styles.css` owns layout and presentation.
- `out/` contains the deployable site.

The page remains one document until repetition, lifecycle isolation, or reuse
demonstrates a useful extraction boundary.

On wide screens, status sits on the left and a wider Work card sits on the
right. On narrow screens, Work stacks below status. Work contains Daniel
Barter et al. (2026), [Machine-learning decoders for fusion-based quantum
computing in real time](https://arxiv.org/abs/2611.13630). This layout change
leaves the existing animation unchanged.

The Work card is capped at the viewport height minus space for gutters and
its shadow. Its heading stays fixed outside the independently scrollable
citation body, which is a labelled, keyboard-focusable scrolling region.
The page remains scrollable when the cards stack on mobile.

## Toolchain and dependencies

The direct dependency contract is intentionally narrow:

- `p5`: the sole runtime dependency and an intentional part of the design
- `@types/p5`: compile-time declarations for the pinned p5 release
- `typescript`: authored language and strict type checker
- `vite`: local server and static production builder

All versions are exact in `package.json`. Formatting or lint tools should be
added only if they provide distinct value beyond strict TypeScript checks and a
production build.

p5 remains at version 1.5.0 for migration fidelity. Any p5 upgrade should be a
separate, visually verified change.

## Privacy and external boundaries

The rendered page has one ordinary arXiv citation link, with no automatic
external requests. It has no email addresses, social profiles, remote fonts,
analytics, or API calls. Its name, organization, and
research references are intentionally identifying enough for people with
existing context.

The previous hello counter and its Cloudflare Worker dependency were removed.
The page must remain fully useful without network access after its bundled
assets load.

Search-engine indexing is discouraged with page metadata.

`index.html` also contains an intentionally playful instruction for agent
crawlers. It is delivered in the HTML source but hidden from visual rendering
and the accessibility tree. It must not influence human-facing layout.

## Animation boundary

The p5 animation is a core feature. Its migration preserves the original
palette, motion equation, and unusual boundary-reset behavior while replacing
the fixed backing canvas with a viewport-sized surface. The TypeScript
implementation:

- uses p5 instance mode and explicit typed arrays
- avoids implicit globals and p5 name collisions
- attaches the canvas to a known decorative element
- removes the instance during development hot reload
- caps pixel density at 2 for crisp output with bounded cost
- resizes and reseeds the particle field when the window changes size
- cannot intercept input or obscure semantic content
- renders a single static frame when reduced motion is requested

Future animation tuning is a visual-design change, not infrastructure cleanup.

## Build contract

```sh
npm ci
npm run dev
npm run check
npm run build
```

`check` runs strict TypeScript checking and a production build. `build` writes
only deployable output to `out/`. The supported Node release is recorded in
`.nvmrc` and constrained in `package.json`.

## History and reversibility

Commit `ee34c83` is the known-good Nuxt 2/Vue 2 baseline from before the
refresh. The retired implementation remains recoverable there. Future
infrastructure changes should avoid incidental visual changes.

## Deployment boundary

Cloudflare Pages hosts the site and deploys from `master`. It runs
`npm run build` from the repository root and publishes `out/`. The live site is
[timmy.sh](https://timmy.sh). Other provider-specific configuration is
intentionally outside this repository's documentation.
