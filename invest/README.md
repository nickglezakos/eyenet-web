# EyeNet Investor Primer wiki

English-only static investor site (same chrome/UX as the value wiki: sidebar, search, mobile menu, pager).

## Preview

```bash
cd invest
python3 -m http.server 8767
# open http://127.0.0.1:8767/
```

## Rebuild pages

After editing `content/eyenet-investor-primer.html`, `content/reference-market-validation.html`, `scripts/build_invest_wiki.py`, or the value site’s `content/competition-*-en.html`:

```bash
python3 scripts/build_invest_wiki.py
```

**Competition by use case** (`/competition/`, section 07) replaces Market validation. The index and nine use-case pages are copied at build time from `value/content/competition-*-en.html`. FootfallCam diligence links remain under **Addendum — Reference** (`/addendum-b/`). `content/market-validation.html` is no longer published.

**Addenda** in the sidebar: Project status (`/addendum-a/`) + Reference (`/addendum-b/`).

`/market-validation/` and `/addendum-c/` redirect to `/competition/`. Do not revive `content/addendum-c-*.html`.

## Printable PDF

`/print/` — browser **Print → Save as PDF**.

Source: `content/eyenet-investor-primer.html` (cloned from the business-plan value primer).

## Deploy

Cloudflare Pages project with root directory `invest`. English only at `/`.
