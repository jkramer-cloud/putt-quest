# Putt Quest v1.5 — Batch 20

Cumulative classroom pilot release: all 100 Arcade Mode holes, 18 Reflection Lab challenges, sandbox and teacher setup, scoring, hints, saved records and CSV reports.

## Install
Extract the ZIP. Upload `index.html` and `reflection.html` to the root of the existing `jkramer-cloud/putt-quest` repository, replacing both files. `README.md` and `TEACHER-GUIDE.md` are optional documentation. Do not change the PlayForge parent repository or `activities.json`. Existing game URL and Back to PlayForge links are unchanged. No new libraries, accounts or network dependencies. The update preserves the existing storage key and does not clear saved records.

After GitHub Pages deploys, open https://jkramer-cloud.github.io/putt-quest/ and select Reflection Lab. If the old version appears, refresh the page. See the teacher guide for an initial lesson and Chromebook pilot checklist.

## Batch 20 additions
- Four-step interactive tutorial: predict, build, reverse, mirror. Separate unscored layout; it does not modify course or hint records.
- Quick navigation to the green, aim controls and progress; skip link, focus management, more descriptive slider values and accessible scroll region.
- High-contrast paths and optional instant shot results, with browser-local preferences and system reduced-motion support.
- Responsive tutorial and classroom teacher guide.

## Regression and verification
Automated Chromium checks passed for all 18 forward/backward solutions, 18 animated-shot result checks (using reduced motion), wrong shot detection, all 18 sandbox copies, route verification, editor/undo/import/export, free routes, teacher filters and backward-only play. Scoring tiers (100/95/90/80), CSV, improvement, storage-denied fallback and simulated persistence passed. New tutorial, modal keyboard/focus behavior, no record changes, quick navigation, instant result and high contrast passed; 1366×768, 1024×600, 768×1024, 390×844, 320×568 layouts checked with no horizontal page overflow. Original Arcade HTML differs only in version label from Batch 19. No JS errors observed in tested paths.

Actual school Chromebook and GitHub Pages testing remain outstanding. The environment blocks HTTP navigation, so local storage restoration was verified using simulated storage, not an actual origin reload. Scores are instructional and not secure grades. No repository files were modified directly. Free-route sandbox solver checks up to three reflections; play supports seven. Geometry uses an ideal point ball. Teacher controls are local instructional settings, not enforced restrictions. High contrast and keyboard access improve accessibility; the visual trajectory is not fully accessible nonvisually.

## v1.5.1 / Batch 21 — classroom usability update

- A large Next course button appears beneath the green only after a valid hole in one; the last course links to progress instead. Try again resets the current construction without deleting saved records.
- The bank checklist reports the matching prefix of the required sequence, labels each built bank, and gives feedback after the actual shot. The recommended next construction action is highlighted. Forward and backward banks have F/B numbers on the green.
- The test shot still checks the exact required rail sequence and cup arrival. Students may test a forward prediction before building all visible banks; a backward plan must reach the ball in the required reverse order before it can be tested. In both-direction mode a partial backward plan does not prevent testing an existing forward plan.
- Teacher hidden-order settings show counts and observed rails only in the new checklist, not the required sequence. Sandbox edit mode hides the guide.
- Both HTML files retain the original navigation; index.html changes only its release label. Browser-local records remain compatible. Tested in headless Chromium; actual school Chromebooks not tested.
