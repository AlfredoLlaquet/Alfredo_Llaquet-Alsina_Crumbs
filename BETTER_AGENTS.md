In this file, the agents must maintain the change history, record the decisions made, keep an up-to-date map of all repository files explaining their purpose, explain the directives to be followed, and document how new decisions translate into new or updated directives and files. This documentation file can grow as much as convenience requires. At the same time, information about old decisions, functionalities, or actions that are no longer applicable and whose interest has become only historic may be erased.

# TheCrumbs.org repository guide

This repository contains Alfredo Llaquet-Alsina’s literary manuscript, the official website, the browser-based Crumb Reader, and published volumes in PDF and video form.

## Maintaining this guide

For every repository change, add a dated entry to the change history describing what changed, why, and which files carry it. When a decision changes how work should be done, revise the corresponding instruction below in the same change. For example, a change to the saved-session format belongs in the session instruction, the implementation, and the compatibility tests.

When a tracked file is added, renamed, removed, or given a different purpose, update its row in the file map. Compare the paths with `git ls-files` from the repository root. Keep the opening paragraph of this guide and the single instruction in `AGENTS.md` verbatim.

## Working on the website and Reader

- Follow Alfredo’s current instructions. Keep changes in his repository and treat upstream projects as read-only. Work alone unless Alfredo authorizes more agents. Publish to `main` only when he requests it.
- Put reliability, speed, and ease of use first. Replace an existing approach when a better one serves readers. Keep related code together, reuse it where practical, and make each part easy for the next maintainer to find. Check how a change affects the rest of the site, including help, saved sessions, and exports.
- Ask for necessary choices before a long operation starts. Show progress, allow readers to pause, resume, or cancel where applicable, and reuse completed work. Explain errors as they occur, continue whatever can safely proceed, and summarize unresolved problems at the end. Protect readers’ data.
- Write interface text, comments, commit messages, and documentation in plain American English. Test new behavior and existing features, then review the writing separately. Keep the short `README.md` that links to TheCrumbs.org.
- Before starting a long unattended job, commit and push the work. Record completed checks, pending tests, obstacles, and next steps here. Add the run number as soon as one is available. When several agents contribute, the coordinating agent must account for everyone’s work.

## Decisions and maintenance instructions

| Decision | How to apply it |
| --- | --- |
| **The manuscript defines crumb numbers and text.** | Edit the UTF-8 `Crumbs.txt`. Preserve one numbered crumb per line and the first line’s introductory text before `//`. The Reader expects `Crumb N: title: body` on line N and accepts an empty title or body. Preserve the author’s punctuation, inline-footnotes, and spaced verse separators when reproducing a crumb. |
| **The homepage is static HTML.** | Edit `index.html`, `assets/css/style.css`, and `assets/js/navigation.js` for homepage changes. The empty legacy Markdown, Sass, and head-include files are part of the static-site migration. Keep repository guides in `_config.yml`’s exclusion list. |
| **The homepage serves desktop and phone readers.** | Preserve section anchors and numbered links of the form `Reader/?crumb=N`. At 600 px and below, the volume table uses two columns and the latest batch uses one. Wider layouts use ten and two respectively. Use `Vol.` followed by the volume’s Roman numeral. |
| **Weekly publication uses a dated snapshot.** | For a Sunday update, use every entry after the last crumb in The Latest Batch through the end of the verified manuscript, even if the update runs after Sunday. Preserve the starting and ending numbers through any corrections. Update the week-ending date, the quoted crumbs, and their Reader links in `index.html`. Update the corresponding totals, six week-ending counts, and two book comparisons in `scripts/stats-data.json`. Update the `?v=` values on both homepage Stats image URLs when publishing new graphics. |
| **The Stats figures and their text equivalent share one input.** | With Node.js, `sharp`, Nimbus Roman, and Open Sans available, run `node scripts/finish-stats.cjs` from the root after changing the JSON. It writes `img/Progress.jpg`, `img/ProgressP.jpg`, and the Stats alternative text in `index.html`. The artwork briefs are in `scripts/stats-image-prompts.md`. |
| **Check the Sunday preview after the push.** | Open the Cloudflare Pages check for the published commit. If the first check still says it is running, look at all checks for that commit. Verify the preview against the committed homepage, manuscript, figures, and both images. Confirm the Reader links work and that `main` has the same commit as before the update. Record the result and any outstanding checks in the Sunday Protocol companion. |
| **The volume table lists Internet Archive editions.** | Add the edition’s Archive item link to `index.html`. Record each PDF or MP4 in the file map when its file is added to Git. The homepage links to the video-books separately through the YouTube playlist. |
| **Reader behavior and its published help belong together.** | When navigation, text or regex search, visits, favorites, or export controls change, update the implementing module and the corresponding help in `Reader/index.html`. Search aliases belong in `Crumbs_Synonyms.txt`. |
| **Phone hints must leave the controls and the crumb in place.** | Position the yellow labels relative to their buttons in `Reader/reader.css`. Keep 2 pixels of padding above and below the text and 4 pixels on each side, even on narrow screens. Adjust label positions to keep the text legible. Leave the buttons’ margins and tap areas unchanged. When the stylesheet changes, update its `?v=` value in `Reader/index.html` so browsers request the new copy. |
| **Saved reading history survives new random rounds.** | Keep the complete visit record distinct from the set used by a random round. Preserve older portable sessions when changing `Reader/core.js` or `Reader/session.js`. `Reader/tests/visited.test.mjs` covers migration and round trips. |
| **Reading and PDF export share literary formatting.** | Keep verse and dialogue breaks in `Reader/core.js` so the reading pane and PDF agree. Preserve explicit list order and repeats in exports and a bookmark for each occurrence. Layout and bookmark behavior are covered in `Reader/tests/pdf.test.mjs`. |
| **Rights notices have distinct scopes.** | The root `LICENSE` dedicates the literary texts to the public domain. Preserve the PDFKit and font notices with their respective assets under `Reader/pdf-assets/`. |

Count the words in the full manuscript from the repository root with the project’s BSD- and Linux-compatible command.

```sh
sed -e '1s@//@ @' -e 's/—/ /g' -e 's@ / @ @g' Crumbs.txt | wc -w
```

The Reader’s two regression suites can be run together with `node --test Reader/tests/*.test.mjs`.

To check the phone hints, open the Reader on a phone or set the browser’s mobile preview to 320 × 568 pixels. Tap the crumb number to hide the labels. Each button and the reading pane should keep the same position and size. Open and close Help to bring the labels back. Tap near the lower edge of the Search button. That first tap must open the search form. Repeat at 568 × 320 pixels. The yellow backgrounds may overlap the controls or one another. All 16 labels must remain readable in both orientations.

## Repository file map

Paths are relative to the repository root. Each PDF and video-book is listed alongside the crumb range it contains.

### Repository, publishing, and homepage

| File | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Entry point for repository instructions. Its single line directs maintainers to this guide. |
| [BETTER_AGENTS.md](BETTER_AGENTS.md) | Maintenance instructions, decision record, file map, and dated change history. |
| [README.md](README.md) | Introduces the work on GitHub and links readers to the official website. |
| [Crumbs.txt](Crumbs.txt) | UTF-8 literary manuscript. The Reader loads a numbered crumb from each line. |
| [Crumbs_Synonyms.txt](Crumbs_Synonyms.txt) | Comma-separated groups of equivalent search terms. CSV quoting allows a name to contain a comma. |
| [LICENSE](LICENSE) | Alfredo Llaquet-Alsina’s public-domain dedication for the literary texts, including permission for research and machine-learning training. |
| [CNAME](CNAME) | Sets the GitHub Pages custom domain to `www.thecrumbs.org`. |
| [Gemfile](Gemfile) | Declares the `github-pages` gem for the Jekyll build used by GitHub Pages and Cloudflare. |
| [_config.yml](_config.yml) | Keeps the static-site build theme-free and excludes legacy sources and repository documentation from publication. |
| [_includes/head-custom.html](_includes/head-custom.html) | Empty head include retained from the former Jekyll layout. |
| [index.html](index.html) | Complete homepage source, including the latest batch, volume links, Stats picture, Appendix, and page metadata. |
| [index.md](index.md) | Empty former homepage source, excluded from the Jekyll build. |
| [assets/css/style.css](assets/css/style.css) | Homepage typography, images, navigation, and responsive table layouts. |
| [assets/css/style.scss](assets/css/style.scss) | Empty former stylesheet source, excluded from the Jekyll build. |
| [assets/js/navigation.js](assets/js/navigation.js) | Controls sticky navigation, the phone menu, section jumps, and Reader links for batch cells that lack an explicit link. |
| [favicon.ico](favicon.ico) | Browser icon for the homepage. |
| [robots.txt](robots.txt) | Allows crawling and points crawlers to the sitemap. |
| [sitemap.xml](sitemap.xml) | Lists the canonical URLs for the homepage and the Reader. |

### Homepage artwork and Stats production

| File | Purpose |
| --- | --- |
| [img/TheCrumbs.org.jpg](img/TheCrumbs.org.jpg) | Wide hero image at the top of the homepage. |
| [img/TheCrumbs.orgP.jpg](img/TheCrumbs.orgP.jpg) | Phone version of the homepage hero. |
| [img/_old_TheCrumbs.orgP.jpg](img/_old_TheCrumbs.orgP.jpg) | Earlier phone hero retained under its archived filename. |
| [img/TheCrumbs.orgS.jpg](img/TheCrumbs.orgS.jpg) | Compact desktop wordmark used in the navigation bar. |
| [img/TheCrumbs.orgPS.jpg](img/TheCrumbs.orgPS.jpg) | Compact phone wordmark used in the navigation bar. |
| [img/Progress.jpg](img/Progress.jpg) | Finished desktop Stats graphic. |
| [img/ProgressP.jpg](img/ProgressP.jpg) | Finished phone Stats graphic. |
| [img/crumb-reader-phone.jpg](img/crumb-reader-phone.jpg) | Phone screenshot illustrating the Crumb Reader section. |
| [img/TheCrumbsMarathon.jpg](img/TheCrumbsMarathon.jpg) | Marathon illustration in the “Free Immortality Offered” section. |
| [img/TheCrumbSmithAtStarbucks.jpg](img/TheCrumbSmithAtStarbucks.jpg) | Contact-section image titled in the alternative text as “The Crumb-smith at Starbucks.” |
| [img/social-preview.png](img/social-preview.png) | Homepage social-sharing preview image. |
| [scripts/stats-data.json](scripts/stats-data.json) | Dated Stats inputs, including totals, goal, record, daily pace, six weekly counts, and two book comparisons. |
| [scripts/finish-stats.cjs](scripts/finish-stats.cjs) | Renders the numeric overlays and charts into both Stats JPEGs and updates the homepage picture’s alternative text. |
| [scripts/stats-image-prompts.md](scripts/stats-image-prompts.md) | Artwork briefs, dimensions, and panel design for the desktop and phone Stats images. |

### Crumb Reader interface, search, and sessions

| File | Purpose |
| --- | --- |
| [Reader/index.html](Reader/index.html) | Reader page, controls, dialogs, help text, message templates, and sharing metadata. |
| [Reader/reader.css](Reader/reader.css) | Reader typography, layout, focus indicators, dialogs, and phone controls. |
| [Reader/reader.js](Reader/reader.js) | Loads the corpus and synonyms and connects navigation, search, visits, favorites, storage, and dialogs to the interface. |
| [Reader/core.js](Reader/core.js) | Parses numbered manuscript lines, manages navigation and visits, formats crumb bodies, and identifies links. |
| [Reader/domains.js](Reader/domains.js) | IANA top-level domain list used to recognize bare domain names in crumb text. |
| [Reader/search.js](Reader/search.js) | Parses synonym groups, compiles plain-text and regular-expression searches, collects matches and highlights, and manages the search worker. |
| [Reader/search-worker.js](Reader/search-worker.js) | Runs searches off the interface thread and returns matching crumb numbers and highlight ranges. |
| [Reader/session.js](Reader/session.js) | Encodes, validates, and decodes portable Reader sessions, including earlier file formats. |
| [Reader/tests/visited.test.mjs](Reader/tests/visited.test.mjs) | Node tests for visit ordering, random rounds, saved-session compatibility, and round trips at the 25,092-crumb goal. |
| [Reader/favicon.ico](Reader/favicon.ico) | Browser icon served from the Reader directory. |
| [Reader/img/thecrumbs-logo.png](Reader/img/thecrumbs-logo.png) | Reader’s displayed logo and link back to the homepage. |
| [Reader/img/thecrumbs-logo.jpg](Reader/img/thecrumbs-logo.jpg) | JPEG copy of the compact phone wordmark. The Reader page uses the PNG above. |
| [Reader/img/social-preview.png](Reader/img/social-preview.png) | Reader social-sharing preview served from its own URL. |

### Crumb Reader PDF export

| File | Purpose |
| --- | --- |
| [Reader/pdf-export.js](Reader/pdf-export.js) | Connects the export form to selection, validation, progress controls, and the PDF download. |
| [Reader/pdf-worker.js](Reader/pdf-worker.js) | Loads the two local fonts, runs one export, and handles pause, resume, and progress messages. |
| [Reader/pdf-layout.js](Reader/pdf-layout.js) | Paginates and draws the selected crumbs, applies shared body formatting, and creates PDF bookmarks. |
| [Reader/pdf-glyphs.js](Reader/pdf-glyphs.js) | Measures and draws characters missing from an embedded font and supplies their Unicode mappings. |
| [Reader/pdf-assets/pdfkit-0.21.0.js](Reader/pdf-assets/pdfkit-0.21.0.js) | Bundled browser build of PDFKit 0.21.0 used by the layout module. |
| [Reader/pdf-assets/pdfkit-LICENSE.txt](Reader/pdf-assets/pdfkit-LICENSE.txt) | PDFKit and bundled dependency notices, with details of the browser build. |
| [Reader/pdf-assets/reader-sans.woff](Reader/pdf-assets/reader-sans.woff) | Regular Reader Sans font embedded in exported PDFs. |
| [Reader/pdf-assets/reader-sans-bold.woff](Reader/pdf-assets/reader-sans-bold.woff) | Bold Reader Sans font embedded in exported PDFs. |
| [Reader/pdf-assets/FONT-LICENSE.txt](Reader/pdf-assets/FONT-LICENSE.txt) | Reader Sans source fonts, attribution, and SIL Open Font License. |
| [Reader/_tools/build-pdf-fonts.py](Reader/_tools/build-pdf-fonts.py) | Rebuilds the regular and bold Reader Sans files from Noto sources using the manuscript’s character repertoire. |
| [Reader/tests/pdf.test.mjs](Reader/tests/pdf.test.mjs) | Node tests for verse and dialogue formatting and for PDF bookmarks on shared or separate pages, including repeated and untitled crumbs. |

### Archived volumes

| Volume | Crumbs | PDF edition | MP4 video-book |
| --- | --- | --- | --- |
| I | 1–250 | [pdf/Crumbs1-250.pdf](pdf/Crumbs1-250.pdf) | [video-books/Crumbs1-250.mp4](video-books/Crumbs1-250.mp4) |
| II | 251–500 | [pdf/Crumbs251-500.pdf](pdf/Crumbs251-500.pdf) | [video-books/Crumbs251-500.mp4](video-books/Crumbs251-500.mp4) |
| III | 501–750 | [pdf/Crumbs501-750.pdf](pdf/Crumbs501-750.pdf) | [video-books/Crumbs501-750.mp4](video-books/Crumbs501-750.mp4) |
| IV | 751–1,000 | [pdf/Crumbs751-1000.pdf](pdf/Crumbs751-1000.pdf) | [video-books/Crumbs751-1000.mp4](video-books/Crumbs751-1000.mp4) |
| V | 1,001–1,250 | [pdf/Crumbs1001-1250.pdf](pdf/Crumbs1001-1250.pdf) | [video-books/Crumbs1001-1250.mp4](video-books/Crumbs1001-1250.mp4) |
| VI | 1,251–1,500 | [pdf/Crumbs1251-1500.pdf](pdf/Crumbs1251-1500.pdf) | [video-books/Crumbs1251-1500.mp4](video-books/Crumbs1251-1500.mp4) |
| VII | 1,501–1,750 | [pdf/Crumbs1501-1750.pdf](pdf/Crumbs1501-1750.pdf) | [video-books/Crumbs1501-1750.mp4](video-books/Crumbs1501-1750.mp4) |
| VIII | 1,751–2,000 | [pdf/Crumbs1751-2000.pdf](pdf/Crumbs1751-2000.pdf) | [video-books/Crumbs1751-2000.mp4](video-books/Crumbs1751-2000.mp4) |
| IX | 2,001–2,250 | [pdf/Crumbs2001-2250.pdf](pdf/Crumbs2001-2250.pdf) | [video-books/Crumbs2001-2250.mp4](video-books/Crumbs2001-2250.mp4) |
| X | 2,251–2,500 | [pdf/Crumbs2251-2500.pdf](pdf/Crumbs2251-2500.pdf) | [video-books/Crumbs2251-2500.mp4](video-books/Crumbs2251-2500.mp4) |
| XI | 2,501–2,750 | [pdf/Crumbs2501-2750.pdf](pdf/Crumbs2501-2750.pdf) | [video-books/Crumbs2501-2750.mp4](video-books/Crumbs2501-2750.mp4) |
| XII | 2,751–3,000 | [pdf/Crumbs2751-3000.pdf](pdf/Crumbs2751-3000.pdf) | [video-books/Crumbs2751-3000.mp4](video-books/Crumbs2751-3000.mp4) |
| XIII | 3,001–3,250 | [pdf/Crumbs3001-3250.pdf](pdf/Crumbs3001-3250.pdf) | [video-books/Crumbs3001-3250.mp4](video-books/Crumbs3001-3250.mp4) |

The homepage also links to three volumes on the Internet Archive. Volume XIV covers crumbs 3,251–3,500, Volume XV covers 3,501–3,750, and Volume XVI covers 3,751–4,000. The local editions listed above run through Volume XIII.

## Change history

These milestones explain the current file layout and maintenance instructions. The linked commits contain the individual changes.

| Date | Change and affected files or features |
| --- | --- |
| 2025-12-04 | The repository began with the README and license. [Initial commit](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/283e06e153f100ed0265da956b7e6068c7e48e93) |
| 2026-09-14 | The first volume’s PDF and video-book moved into their current directories. Alfredo updated the literary dedication. [PDF](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/ad58563465d8f14ac4ac2b2c534e6fc768f42184) · [MP4](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/8af32677fe13c5d65a99b0b5081189a5d071d42b) · [License](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/7dfe56b23a321cac4aa29afc9897d7d03be9b65e) |
| 2026-11-06 | The homepage moved to complete static HTML and CSS. The Jekyll build and empty legacy files were retained. [Static homepage](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/73bff0bcf7331c685da6b795b009611b4bfa21fd) |
| 2026-11-09 | The Reader gained a complete Visited list with last-visit dates and sorting. Version 4 sessions preserve these details and migrate older formats. [Visited and sessions](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/f7c934bab89cf0dcda8d94e2eae26117a3ec8229) |
| 2026-11-19 to 20 | Desktop and phone Stats gained word-count comparisons. Full homepage quotations and latest-batch entries gained direct Reader links. [Stats](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/2d270e7f49e36af2bcb37d08fbf50382c1d41b47) · [Reader links](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/51d229132b7ac34c3ffb98d6caa23d4c7f3c35cd) |
| 2026-11-22 | The Reader gained PDF export with title bookmarks and a selection for unvisited crumbs. [PDF export](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/e627b2ea4b003c222ccd85b9e220880af4d66a3b) · [Not visited](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/1adb348a0ba5a6024b6c3fc591f534f0202a8b3d) |
| 2026-11-23 | The homepage adopted Source Serif 4 for reading text and section headings. The volume table gained abbreviated, left-aligned labels with more padding. [Typography](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/88e18641bc93ba15351556cdc6f35094f030e746) · [Alignment](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/1481c8be9ceced573c13bc4a3e96effed847c420) · [Labels](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/c5b7dc1ec892f822ac5a3d041c83361ecc6b35f3) · [Padding](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/9ef62ed07c0520d9779b2a67efffc9cf0fd50b19) |
| 2026-11-28 to 29 | The homepage gained the Volume XIV Archive link. The November 29 batch covered crumbs 3,467–3,688 and brought the published totals to 3,688 crumbs and 185,530 words. [Volume XIV](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/ccc4e61865b2b913794de9d72ee35d2eb27797ba) · [Sunday batch](https://github.com/AlfredoLlaquet/Alfredo_Llaquet-Alsina_Crumbs/commit/2a0b724519281a91640808b45d238ac541466641) |
| 2026-11-30 | Applied the GitHub Repository Documentation directive. Added `AGENTS.md` and `BETTER_AGENTS.md`, mapped the tracked files, and excluded both guides from the Jekyll build in `_config.yml`. |
| 2026-12-06 | Published crumbs 3,689–3,901 in the Sunday batch. Updated the homepage and Appendix in `index.html`, the weekly figures in `scripts/stats-data.json`, and both Stats images (`img/Progress.jpg` and `img/ProgressP.jpg`). The manuscript reached 3,901 crumbs and 194,538 words. |
| 2026-12-13 | The Sunday batch in `index.html` covers crumbs 3,902–4,005. Updated `scripts/stats-data.json`, `img/Progress.jpg`, `img/ProgressP.jpg`, and the alternative text for 4,005 crumbs and 198,648 words. Updated this guide’s opening paragraph and Sunday instructions. After the push, verify the Cloudflare preview as described above. |
| 2026-12-14 | Restored the original paragraph about Unix-lit in the Appendix of `index.html`. As Alfredo clarified, several elements can express a single idea. Preserve that distinction when editing the Appendix. |
| 2026-12-14 | At Alfredo’s request, restored the entire Appendix in `index.html` from the version before the Sunday update. Only the December 13 date and the reference and link to crumb 4005 changed. |
| 2026-12-14 | Removed the extra 14 pixels above the second row of phone buttons in `Reader/reader.css`. Moved Visited below its button to clear the byline and adjusted the other labels for narrow screens and rotation. Updated the stylesheet link in `Reader/index.html`. In Chromium, Firefox, and WebKit, the buttons and reading pane kept their original positions and sizes across 25 simulated phone layouts. |
| 2026-12-14 | Restored the original padding and rounded corners of all 16 phone hints in `Reader/reader.css`. Adjusted the labels to keep the words legible on narrow screens without moving the buttons. Updated the stylesheet link in `Reader/index.html`. |
| 2026-12-20 | The Sunday batch in `index.html` covers crumbs 4,006–4,127. The Appendix now explains the return to “emphatic braces” for inline-footnotes in crumb 4047. Updated `scripts/stats-data.json`, `img/Progress.jpg`, `img/ProgressP.jpg`, and the alternative text for 4,127 crumbs and 203,710 words. |
| 2026-12-22 | Added Internet Archive links for Volumes XV and XVI to the volume table in `index.html` so readers can find crumbs 3,501–4,000. Updated the volume ranges in this guide. |
