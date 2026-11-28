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
- Contact form posts to `api.web3forms.com/submit` and requires the hidden `access_key` input (public by design — it identifies the form). Don't strip it or the form breaks. The form is the only contact channel, by the owner's choice — don't add an email address or phone number to the page.

## Experience content

The experience list names employers. It carries no dates and no per-role stack, and it drops the owner's one-year primary-school teaching role: this is a business card, not a CV. Each entry is a company, a role title, and one or two lines on what he owned; the enablement work from each engagement is pulled out into the Training section instead. Never invent scale numbers or outcomes to fill a gap.

## Verification

No tooling to run. Verify by opening `index.html` in a browser (e.g. `python3 -m http.server`) and checking: nav toggle at ≤600px, reveal animations firing on scroll, contact form renders, responsive layouts at the 900px and 600px breakpoints, and that the page reads correctly in both light and OS dark mode.