# The Clayton Times — GitHub Pages site

A free, AI-assisted local news brief for Clayton and Rabun County, GA.
Published Tuesday, Thursday and Saturday mornings (~6:30am ET).

## How it works

1. The scheduled edition run (cron `clayton-times-edition`, Tue/Thu/Sat
   6:30am ET) drafts the edition from the sources in
   `../hidden_files/sources.json`, verifies EVERY item verbatim against
   its live source, and drops anything unverifiable or forbidden
   (see `../hidden_files/runner-spec.md`).
2. The run writes the edition as HTML in `editions/YYYY-MM-DD.html`
   (same content as the Markdown edition in `../hidden_files/editions/`)
   and updates `index.html` (latest edition + archive list).
3. The run pushes the changed files to this repo's `main` branch via
   the GitHub Contents API (helper: `../hidden_files/publish-to-github-pages.py`).
   GitHub Pages serves them at `https://Joshuaclear.github.io/clayton-times/`.
4. The run creates a Facebook draft on The Clayton Times Page
   (page_id 1578475798674069) linking to the edition URL, with the
   AI-assisted disclosure. Publishing the draft is a human tap / approval.

## Why GitHub Pages, not Beehiiv

Beehiiv Free is Lite-gated for Muse publishing: `save_post` returned
"The save_post tool is not available on your current plan. It is
included from the Lite plan." (2026-12-07 test). Beehiiv is now
email-list-only / fallback, NOT the publishing home. Do not delete the
Beehiiv publication (pub_90b366e4-dd00-4e78-b8bc-1aa0b78e7747,
https://joshuas-newsletter-42193c.beehiiv.com/).

## Repo setup (one-time, done by Josh — Muse's token cannot do this)

The Muse GitHub token is scoped ONLY to `Joshuaclear/video-staging`
(Contents read/write). It cannot create repos. Josh must:
1. Create a public repo named `clayton-times` on GitHub.
2. Enable Pages: Settings → Pages → Build and deployment → Deploy
   from a branch → branch `main`, folder `/ (root)`.
3. Expand the Muse GitHub connection so it can push to the new repo
   (new fine-grained token scoped to `Joshuaclear/clayton-times`,
   Contents read/write, via the Muse connect flow).

After that, Muse pushes with `publish-to-github-pages.py` — no
per-run taps, $0 cost.

## Files

- `index.html` — latest edition + archive + subscribe note.
- `editions/YYYY-MM-DD.html` — one file per edition, source links kept.
- `style.css` — simple newspaper style, mobile-friendly, no AI images.
