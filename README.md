# Putt Quest: Mini Golf Adventures — v1.0

Batch 13 release package. A standalone HTML5 miniature golf game with 100 holes, 10 themed worlds, solo and 1–8 player local pass-and-play, no AI opponents, no accounts or external dependencies.

## Publish
1. Create a public repository named `putt-quest` under `jkramer-cloud`.
2. Upload `index.html` and `README.md` to its root on `main`.
3. In Settings → Pages, select Deploy from a branch → main → / (root), then Save.
4. Confirm https://jkramer-cloud.github.io/putt-quest/ opens before installing the separate PlayForge listing.

## Play
Drag backwards anywhere on the course, then release to putt. Use Precision putt for short shots. Select a world, practice a hole or start a scored round. The Back to PlayForge link goes to https://jkramer-cloud.github.io/?return=1. Progress, preferences, cosmetics and saved rounds are local to the browser; they do not sync across devices.

## Release scope
This is the v0.12 game with only its visible release label changed. Gameplay code, course definitions and local storage keys are unchanged. The v0.12 automated test results apply to that identical gameplay code; physical touchscreen, Chromebook performance, human par balancing and real browser storage are still unverified. No course designer is included; Batch 14 is deferred.

# Putt Quest: Mini Golf Adventures — v0.12

Cumulative development build, batches 1–12. Open `index.html` in a modern browser. No installation, accounts or external assets required. Local pass-and-play supports 1–8 players.

## Batches 11–12
- Explore all 10 worlds with 100 schematic course previews, par, personal best and completion filters. Selecting a course returns to the green. Browsing is disabled during a scored round.
- Additional themed procedural landmarks outside playing boundaries, surface-specific strike sounds, hazard-specific feedback, and scoring celebrations including multiplayer shot banners.
- Static course art and rails are cached in two canvas layers; dynamic hazards, forces and obstacles are still rendered live. Optional 30 FPS-target battery saver does not change the 120 Hz fixed physics timestep. Actual FPS and battery savings vary by device.
- Optional scenic-animation and celebration-particle reduction (honors system reduced-motion preference by default), high-contrast aiming guide, keyboard-accessible course browser, and compact scrolling practice records. Mechanical obstacle motion remains enabled because it is part of play.
- Presentation preferences use their own local storage key; previous records, cosmetics and round checkpoint keys remain unchanged.

## Validation
Chromium headless with HTML injected and simulated local storage: all 100 holes rendered; tee, cup, pipe entry and exit positions checked for containment and wall conflicts; all 100 normalized course definitions compared exactly with v0.10; one deterministic 62% shot per hole compared exactly against v0.10 (phase, strokes, end position and elapsed shot time). This is a regression check, not a new full completion test of all 100 holes. Verified a short 2.5% cup shot, precision UI, world browser selection, presentation settings restore, eight-player marathon rotation and checkpoint restore, and 390px responsive width. No page exceptions during tested flows.

Limitations: direct HTTP navigation was blocked by the test environment, so real local storage/file opening and physical Chromebook/touchscreen performance still require device testing. No measured FPS/battery improvement is claimed. Par and layouts deliberately unchanged; human difficulty calibration is still pending. Artwork is procedural, not a complete illustrated asset overhaul. No GitHub publication or PlayForge edits performed.

## Previous gameplay and controls

Cumulative standalone development build, batches 1–10. Open `index.html` in a browser; no installation, external libraries, network connection or account needed for gameplay. The Back to PlayForge link requires connectivity. This is not yet the final published release.

## New in batches 9–10

- 100 holes in ten worlds. Original 80 hole definitions are unchanged.
- Galactic Adventure (81–90): Lunar Landing, Asteroid Alley, Magnetic Moon, Wormhole Express, Orbital Transfer, Crater Crossing, Zero-G Leap, Polarity Puzzle, Satellite Station, Galactic Gateway. The reduced gravity multiplier (0.45–0.50) affects airborne acceleration and slope force; flat rolling friction is unchanged. Magnetic fields apply radial attraction or repulsion to rolling balls.
- Champion’s Castle (91–100): Castle Approach, Knight’s Courtyard, Moat Crossing, Dungeon Descent, Royal Labyrinth, Dragon’s Breath, King’s Stair, Twin Towers, Crown Vault, Champion’s Keep. Castle obstacles use gates, ramps, tunnels, bumpers, slope and hazard mechanics.
- Round presets: custom (3/6/9/18/20/40/60/80/100 holes), quick play (3/6/9 random holes), world round (10 holes in chosen world), world tour (all 100 in sequence), daily challenge (6 seeded holes, fixed 12-stroke cap), marathon (all 100 shuffled without repeats). All modes support 1–8 local players and both turn rules. Daily selections use the device's local calendar date and the same build; moving obstacle timing is not synchronized between devices. No online leaderboards.
- Five new achievements. Prior unlocked cosmetics remain unlocked. Existing local-storage keys are retained; round mode and date are optional metadata on the existing round checkpoint.

## Controls and persistence

Drag backward anywhere on the course, release to putt. A tap aims without shooting. Precision putt offers half-percentage power and one-degree adjustments. Keyboard: left/right aim, up/down power, Space putt, Escape cancel. Mouse, touch and keyboard handlers are included. Surface friction, elevation, hazards, ramps, moving obstacles, pipes, conveyors and boosters retain their previous mechanics.

Practice records, equipment, achievements and scored rounds are saved in browser local storage. Round checkpoints are saved after a completed stroke and on hole advancement; reloading mid-stroke restores the last checkpoint. Saves are device/browser/origin specific; moving the downloaded HTML or clearing browser storage may lose access to older saves. Exit round removes the active checkpoint. No cloud sync.

## Validation performed

- Chromium loaded 100 holes; all tees, cups and pipe endpoints passed geometry checks.
- All 20 new holes were completed by an automated shot search using the game simulation. Prior 80 hole definitions were compared as serialized data and were identical to v0.8.
- Tested reduced airborne gravity and opposite magnetic field forces; prior tunnel, bumper, rotor and two-player turn/scoring regressions passed.
- Six round presets checked for length and unique hole indices. Same-date daily selection reproducible, next date differs in tested example; two-player daily scorecard and achievement checked with simulated finishes.
- Eight-player stroke rotation and marathon checkpoint recovery passed with simulated local storage; v0.8 checkpoint, personal best, cosmetic and achievement migration passed with simulated storage.
- Desktop render and 390px viewport horizontal overflow check passed; no page errors observed. Direct file navigation was blocked by the test environment, so real file-origin persistence, physical touchscreen and actual Chromebook performance remain unverified.

## Remaining work

Batch 11: visual and audio polish, richer themed scenery, feedback and animation. Batch 12: full human playtesting, par/difficulty calibration, performance and device validation, accessibility review. Batch 13: final release and PlayForge integration only when requested. No repository has been created or modified.
