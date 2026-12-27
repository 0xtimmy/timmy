# Website Refresh Plan

## Goal

Replace the old application framework with a reproducible static TypeScript
site while retaining the p5 animation and presenting a deliberately sparse,
link-free status page.

## Guardrails

- Retain TypeScript and p5.
- Do not introduce abstractions or dependencies without a concrete use.
- Keep authored files under version control and generated output under `out/`.
- Keep provider-specific operational details outside the repository.
- Keep the Nuxt baseline recoverable at commit `ee34c83`.

## Phase 0 — Baseline

- [x] Confirm the worktree was clean before refresh work.
- [x] Record baseline commit `ee34c83`.
- [x] Inventory the current implementation and direct dependencies.
- [x] Confirm the local Node and npm versions.
- [x] Identify Cloudflare Pages as the host and `master` as its production
  branch.
- [x] Record the public deployment contract.

## Phase 1 — Static toolchain

- [x] Configure TypeScript and Vite.
- [x] Direct production output to `out/`.
- [x] Pin p5 and all development dependencies exactly.
- [x] Provide only `dev`, `check`, and `build` scripts.
- [x] Verify a clean `npm ci` and production build.
- [x] Pin the supported Node release.

Result: four direct packages replace the Nuxt, Vue, Webpack, Tailwind, Babel,
ESLint, and Prettier dependency graph.

## Phase 2 — Holding page and animation

- [x] Replace the old biography and project roster with a sparse status notice.
- [x] Remove hyperlinks, email addresses, social profiles, and remote fonts.
- [x] Remove the hello counter and its external API dependency.
- [x] Port the p5 sketch to typed instance-mode code.
- [x] Preserve the original palette, motion, and boundary behavior while making
  the canvas viewport-sized and resize-aware.
- [x] Add semantic headings and an ordinary bullet list.
- [x] Mark the animation decorative and prevent it from intercepting input.
- [x] Add a static reduced-motion behavior.
- [x] Add neutral page metadata and discourage indexing.
- [x] Add an intentional crawler-only message hidden from visual and
  accessibility presentation.

## Phase 3 — Verification and retirement

- [x] Run strict TypeScript checking and a production build.
- [x] Verify production output is contained in `out/`.
- [x] Remove Nuxt, Vue, Webpack, Tailwind, counter, and old scaffold files.
- [x] Regenerate the lockfile from the reduced dependency set.
- [x] Confirm the dependency audit reports no known vulnerabilities.
- [x] Adopt the deny-by-default repository whitelist.
- [x] Inspect desktop and narrow layouts in a browser.
- [ ] Inspect reduced-motion behavior in a browser.
- [ ] Verify the final host serves the production build without external
  requests or path errors.

Reduced-motion browser inspection remains open.

## Deployment phase

- [x] Identify Cloudflare Pages as the hosting provider.
- [x] Record the root directory (`/`), build command (`npm run build`), and
  output directory (`out`).
- [x] Record the live URL, [timmy.sh](https://timmy.sh).

Other Cloudflare-specific configuration and operations are intentionally not
documented in this repository.

## Later design work

- [x] Establish the typography, spacing, and notice-box treatment.
- [x] Center the card over a full-viewport responsive animation.
- [ ] Revisit copy as research and work affiliations change.
- [ ] Upgrade p5 separately if the benefit justifies visual regression work.

## Work card — approved scope

Add a second card titled "Work" with a linked citation for Daniel Barter et al.
(2026), *Machine-learning decoders for fusion-based quantum computing in real
time*, arXiv:2611.13630 (PRISM). Preserve the existing status copy and animation.
On wide screens, keep the status card on the left and give the Work card the
remaining, larger column. On narrow screens, stack Work beneath status and
allow natural page scrolling. Match the existing borders, background, and
shadow; provide a visible keyboard focus style for the citation link.

Update current layout and external-link documentation, run `npm run check`,
and smoke-check the served page. Browser validation depends on available
browser access.

## Work card scrolling — approved scope

Cap the Work card to the viewport height minus page gutters and shadow space.
Keep its heading outside a shrinking, independently scrollable citation area.
Make that area keyboard-focusable and labelled, with a visible focus outline.
Retain page scrolling for the stacked mobile layout. Validate overflow using
repeated copies of the existing citation, then restore the single real entry.

Implemented the height cap and focusable scroll region. `npm run check` and
`git diff --check` pass. A temporary preview at `out/scroll-test.html` repeated
the citation 12 times; HTTP smoke checking confirmed all copies were served.
The preview was removed after review; the authored page retains one citation.
Interactive scroll and keyboard verification remains pending because browser
control is unavailable.
