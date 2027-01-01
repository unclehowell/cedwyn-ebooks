# Changelog — Great House Farm e-book catalogue

## [0.1.8] - 2027-01-01

- Removed top-of-shelf hero text (owner 1 Jan 2027): digital-estate intro, £0.00/v0.0.1 line, first-edition CTA, Cardiff Times quote and PDF line. Nothing put in its place. Assembly-side Start-free injection still to remove in bucklerfamily-estate.

## [0.1.7] - 2026-12-28

- Grievances 2025/26 shelf card: v0.2.0 description and own cover, v0.2.0 latest selected with v0.1.0 retained; dashboard v0.1 published at /theories/grievances-2025-26/.
- Removed stale Buy-all-four offer and every WordPress link (Docs library instead); books.json aligned to the 19 Dec heritage editions and grievances v0.2.0.

## [0.1.6] - 2026-12-27

### Changed
- Version labelling standardised on the shelf and across book pages: the latest released edition is v0.0.1; earlier editions are free and take negative labels in release order (-v0.0.1, -v0.0.2, …); the next edition is shown as v0.0.2 — coming soon. Version pickers open on “Select a version” and never preselect a version.
- Bundle offers and links removed (all four books £19.96); /all-four/ now redirects to the shelf.
- The 2025/26 grievances book cover on the shelf now uses its own cover (covers/grievances-2025-26-0.2.0.svg) instead of the shared poster; all twelve shelf covers checked present.

## 0.1.5 — 2026-12-27

- Grievances 2025/26 re-released v0.2.0 in Senedd public enquiry report schema (mock/preliminary, last 18 months), version dropdown v0.2.0/v0.1.0, v0.1.0 preserved at /grievances-2025-26/v0.1.0/, cover v0.2.0.

## 0.1.4 — 2026-12-27

- Remove Latest Working Theory from the ebooks shelf, books.json, publications.json and sitemap (working theories belong in /theories/, not ebooks).
- Grievances 2025/26 book page now matches the other book pages theme (sl-home eb-shop, theme.css/ebooks.css), with cover and semantic-version dropdown (v0.1.0 free).

## 0.1.3 — 2026-12-26

- Add grievances-2025-26 v0.1.0 free online-text ebook: The Good, the Bad and the Ugly: Researching Great House Farm 2025/26.


## [0.1.2] - 2026-11-19

### Fixed
- Prefer the dedicated `ebooks.bucklerfamily.estate` reader iframe for all book-keyed modal previews, including apex `/ebooks/api/free` URLs that redirect from `bucklerfamily.estate`. This prevents PDF.js from following the redirect into a cross-origin fetch and keeps the PDF inside the existing modal.
- Retain support for both bare IDs (for example, `cedwyn`) and edition-qualified keys (for example, `cedwyn@1.0.0`) in the modal and standalone reader.

### Validated
- Strengthen the regression test to verify that the book-keyed iframe route runs before the same-origin PDF.js route across all 11 published reader entry points.
- Run the test through GitHub Actions before publishing the `v0.1.2` release.

## [0.1.1] - 2026-11-19

### Fixed
- Accept both bare book IDs (for example, `cedwyn`) and edition-qualified IDs (for example, `cedwyn@1.0.0`) in the PDF modal and standalone reader.
- Apply the same book-key validation to the shelf, all individual book pages and the standalone reader.

### Follow-up
- The bare-ID acceptance fix did not by itself avoid the apex-to-`ebooks.bucklerfamily.estate` redirect when PDF.js fetched `/ebooks/api/free`. Version 0.1.2 corrects that routing order by using the dedicated reader origin for book-keyed modal previews.

### Validated
- Added the initial Node.js regression test and automated SemVer release workflow.

## [0.1.0] - 2026-10-24

### Fixed
- Correct all nine cover-image alt labels that padded the patch component (for example, `v1.0.00`) instead of matching the SemVer values in `public/books.json` (`v1.0.0`).

### Validated
- Checked the nine generated book cards against the nine `books.json` records; cover alt versions now match their catalogue entry.
- The private catalogue/build-box source is not present in this branch. This is a correction to the published HTML and needs to be mirrored into the external generator before the next regeneration.
