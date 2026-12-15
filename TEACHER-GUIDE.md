# Putt Quest: Reflection Lab — classroom guide

**Version 1.5 · Batch 20** | Grades 5–8 | 10–30 minutes | No student accounts

Launch Putt Quest at https://jkramer-cloud.github.io/putt-quest/ after the update is installed, then select **Reflection Lab**. The arcade game is still available separately.

## Learning targets
Students can:
- Identify the normal (a perpendicular line to the reflecting surface) and measure angles from it.
- Explain why the angle of incidence equals the angle of reflection.
- Predict how a change in initial aim affects subsequent reflections.
- Construct a path from the ball and/or backward from the cup, and compare collinearity and direction.
- Apply the virtual-target method: reflect the cup across the rail; draw a straight line to its image; use its intersection with the rail as the contact point. For multiple banks, reflect the target in reverse rail order and check the actual route for blocked paths or endpoints.

The simulator uses ideal point-ball geometry, not realistic friction, spin or power. Solid obstacles stop shots; designated rails reflect. A corner has no unique normal in this model.

## Suggested first lesson (20 minutes)
| Time | Activity |
|---|---|
| 4 min | Open the four-step tutorial; predict before revealing the outgoing ray. Compare both angles. |
| 5 min | First reflection and Side rail study. Estimate a contact point, build, change the angle and test. |
| 6 min | Across the green or Opposite rails. Build from the ball and cup; compare the paths. |
| 5 min | Discuss why crossing paths are not necessarily aligned. Export a CSV or show the constructed path. |

For a shorter bell ringer, use one single-bank challenge and ask students to explain their adjustment. For extension, use an angled-rail challenge or design a custom course, verify solvability, export its JSON and exchange it with a partner.

## Teacher setup
- Introduction: one reflection, Foundation, both directions, full hints, grid and normals visible.
- Practice: two reflections, all course types, both directions, mirror diagram only.
- Independent challenge: one/two/three reflections as appropriate, hints off, rail sequence or angle labels hidden if desired.
- Reverse construction: From cup only. Extend the backward path until it reaches the ball in reverse rail order, then Test shot.

Apply settings on each student device; there is no centralized classroom account, remote assignment enforcement or teacher-only lock. The tutorial uses a separate practice layout and is not scored. Students can return to it at any time.

## Student controls and accessibility
Use the rail selector or click/tap the green near a rail; move the point or signed-angle slider, then Build reflection. Extend adds another bounce. Use the separate direction buttons to work from the ball or cup. Undo or Reset construction to revise. Test shot evaluates the path. Tab moves between controls, arrow keys adjust sliders, and Enter/Space activate buttons. Quick navigation buttons focus the green, construction controls or progress. High-contrast paths thicken lines and darken the green; Skip shot animation presents the result without motion. System reduced motion is respected. Sandbox coordinate fields allow keyboard-only placement. The graphical trajectory is primarily visual; this is not a fully nonvisual geometry experience.

## Formative assessment
Suggested prompts:
1. What is the normal, and why is it important to measure from it rather than the wall?
2. What changed in the second reflection when you moved the first contact point?
3. How can you tell that the two paths actually align rather than simply cross?
4. Describe how the virtual target helps you find a correct reflection point.

The game awards 60 points for a valid hole in one, up to 20 for precision and up to 20 for independence. Highest hint tier used costs 5, 10 or 20 independence points. No time or retry deductions. Historical best scores are retained; do not treat them as secure grades or proof of independent work. The teacher can use observation and student explanations alongside a CSV report. Sandbox and tutorial are unscored.

## Google Classroom / device notes
Students can download a CSV in Learning progress and attach it to an assignment. They should not put personal information in course JSON. Scores and settings are browser-local; no cross-device sync. Managed browser restrictions, device changes, clearing storage or guest sessions may prevent persistence. Save a CSV before switching devices. Custom sandbox layouts can be exported/imported as JSON; CSV reports cannot be imported. The free-route solver checks up to three banks, even though custom play supports up to seven.

## School Chromebook pilot checklist
1. Open Arcade Mode; make a putt and verify the Reflection Lab tab opens the new mode.
2. Complete the tutorial; confirm that no challenge records change.
3. Play First reflection; select a rail, adjust a slider with the keyboard, build and test.
4. Enable high contrast and Skip shot animation; verify both options work.
5. Solve a course, reload the page, verify the record and settings remain; download a CSV.
6. Apply a teacher challenge set and test on one additional student device. Check the Back to PlayForge link.

If storage is blocked, the app remains usable and reports session-only records. If the managed Chromebook blocks downloads or the site, consult district IT. The release has been tested in desktop Chromium with Chromebook-sized viewports, not on district hardware.

### Batch 21: following a multi-bank challenge

Select the first point on a rail and choose **Build bank 1**. The checklist below the green displays the required order and highlights the next action. If the next bank is wrong, adjust the first angle (the outgoing angles at subsequent rails follow automatically). Build bank 2, then bank 3 as needed. The numbered F/B markers on the green identify the construction direction and bank number. The final Test shot independently verifies the complete route and reaching the cup, even if a student chooses to test a partially displayed forward construction. On success, select the large Next course button below the green. A backward plan can also be tested once it reaches the ball in the correct reverse sequence. Hidden-order teacher settings suppress the expected rail names in the checklist.
