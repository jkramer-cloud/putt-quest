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
