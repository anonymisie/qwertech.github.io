# AGENTS.md

## What this repo is

Single-file static page for qwertech (`index.html`) deployed via GitHub Pages. `CNAME` maps it to `qwertech.net`. No package manager, no build step, no CI, no test suite — don't create a build pipeline or add dependencies unless asked.

The page is a business card first: identity, positioning and contact above the fold, then a reverse-chronological experience list as the evidence. Keep that order; don't let marketing sections creep back above the experience.

## Branching & deployment

There is no CI or staging. Any push to `main` publishes to production (GitHub Pages user site → `qwertech.net` via `CNAME`).

- Never push to or merge into `main` without explicit permission. Do requested changes on a dedicated branch and ask before merging/deploying.
- Deleting/renaming `CNAME` breaks the custom domain.

## Everything is inline in index.html

CSS lives in one `<style>` block, JS in one `<script>` block at the bottom. No external images, icon fonts or inline SVG sprites — section marks are drawn with CSS. Keep this single-file architecture; don't split into separate `.css`/`.js` files unless asked.

Conventions inside the file:

- Design tokens are CSS custom properties in `:root` (`--paper`, `--ink`, `--ink-muted`, `--rule`, `--accent`, `--nav-height`, `--radius`, ...). Reuse them instead of hard-coding hex values. A `@media (prefers-color-scheme: dark)` block overrides the same tokens; add new colours to both.
- Sticky navbar: anchor (`#section`) navigation relies on `scroll-padding-top: calc(var(--nav-height) + 16px)` — new sections with anchor links need matching `id`s and this offset stays required.
- Scroll-reveal: sections use class `reveal` (toggled to `visible` by IntersectionObserver). The hidden state is scoped to `.js .reveal`, so content stays visible without JavaScript; a `prefers-reduced-motion` block shows everything immediately. New sections should follow the pattern. Responsive breakpoints are 900px and 600px — test both.
- Contact form posts to `api.web3forms.com/submit` and requires the hidden `access_key` input (public by design — it identifies the form). Don't strip it or the form breaks.

## Experience content

The experience list is written from the owner's real work history, anonymised: client names are withheld (NDA) and described by industry, with only the scale figures he is comfortable publishing. Keep it that way unless he says a name can go in — naming an employer is his call, not an editing decision. Never invent dates, scale numbers or outcomes to fill a gap.

## Verification

No tooling to run. Verify by opening `index.html` in a browser (e.g. `python3 -m http.server`) and checking: nav toggle at ≤600px, reveal animations firing on scroll, contact form renders, responsive layouts at the 900px and 600px breakpoints, and that the page reads correctly in both light and OS dark mode.