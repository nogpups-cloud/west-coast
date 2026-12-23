# WEST COAST — AI collaboration plan

This file coordinates AI-assisted development of the browser game.

## Project goals
- Keep the existing single-file `index.html` build runnable in a modern browser.
- Preserve the current Three.js city-driving foundation.
- Progress toward an open-world experience with an on-foot player, walking/running, enter/exit vehicle interaction, drivable vehicles, richer city assets, pedestrians and traffic.
- Keep Android tablet touch controls usable and responsive.

## Roles
- **Lead developer (ChatGPT):** inspect the current implementation, plan changes, integrate reviewed work, and maintain the playable build.
- **Independent coding agent (OpenHands/Cline or another connected model):** implement isolated tasks in a feature branch and submit a pull request.
- **Reviewer agent:** inspect changes for runtime errors, performance regressions, mobile usability, and regressions to existing driving controls.

These are intended roles. An independent agent is only active when a real external agent is connected and has submitted work; this document does not itself connect or run another model.

## Rules for contributors
1. Read `index.html` before editing. It currently contains the Three.js runtime and game logic in one file.
2. Do not replace the game with a static mockup or a blank starter.
3. Make focused changes and preserve existing driving, traffic, HUD, audio, day/night, and touch controls.
4. Work on a feature branch and open a pull request; do not overwrite `main` without review.
5. Test the game in a browser. Report exact tests performed and known limitations; never claim an unrun test passed.
6. Avoid adding large external dependencies unless there is a clear reason. Prefer browser-compatible code and graceful failure messages.
7. Optimize for mid-range Android tablets: avoid excessive draw calls, huge textures, and expensive per-frame allocations.

## First implementation task
Design and implement a proper third-person on-foot character mode:
- Add a distinct player character model (not a stack of obvious cubes).
- Add touch controls and keyboard movement for walking/running.
- Add camera follow and collision with the existing city.
- Add a clear, reliable enter/exit vehicle interaction.
- Preserve the existing driving mode and its controls.
- If a full animated character asset is not available, use a well-proportioned procedural low-poly human model and clearly document the limitation.

## Review checklist
- The game starts without console errors.
- Driving still works.
- On-foot movement works on keyboard and touch.
- Entering and exiting a vehicle works repeatedly.
- Camera does not clip through buildings excessively.
- Performance remains acceptable on tablet hardware.
- `index.html` remains the primary one-file browser build.
