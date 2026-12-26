# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal CV published as a static site on GitHub Pages. No build step, no dependencies, no tests.

- `index.html` — the CV itself: one self-contained page with all CSS inline in a `<style>` block (Google Fonts are the only external resource). There is no JavaScript apart from the "PDF version" button, which calls `window.print()`.
- `README.md` — a Markdown copy of the same CV content, rendered on the GitHub repo page.
- `.github/workflows/pages.yml` — on every push to `gh-pages`, uploads the repo root as-is and deploys it to Pages.
- `.nojekyll` — keeps Pages from running Jekyll. Do not remove it.

## Working on it

- Preview: open `index.html` in a browser (or `python3 -m http.server` from the repo root).
- Deploy: push to `gh-pages`. That branch is both the default branch and the deployed branch, so every push goes live.
- The PDF version is the browser's print output. The `@media print` block in `index.html` restyles the page for A4 (the sidebar becomes a header band, nav and print button are hidden, roles can split across pages, but paragraphs, bullets and headings stay intact). Any layout change needs checking in print preview as well as at desktop width and below the 740px mobile breakpoint.
- Colours and fonts are CSS custom properties in `:root`. Reuse them rather than adding new literal values.

## Content lives in two places

CV text is duplicated between `index.html` and `README.md`, and nothing keeps them in sync. When changing content, update both. If they disagree, `index.html` is the source of truth.
