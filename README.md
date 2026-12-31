# Cube Paths

[Open Cube Paths](https://vcpmark.github.io/cube-paths/)

An interactive 3×3 cube classroom built around connected pieces, destinations, movement circles, and restoration. Open the website in Safari on iPhone or any modern browser.

## Start here

Choose **Learn → See the movement circles → Preview**. Follow the selected piece across the 3D cube, flattened map, and circular movement paths.

- **Learn:** nine guided lessons explain the relationships between pieces.
- **Explore:** select pieces, preview turns, experiment, and undo.
- **Solve:** goal-based guidance for a scrambled cube.
- **Use my cube:** enter a physical cube's colors and validate its arrangement.

The app keeps move sequences visible so learners can focus on destinations, side effects, and restoration without memorizing notation. Independent solving still takes practice.

## On a phone

The cube stays at the top of the screen while you read and turn. Lessons have **Read to me** and **Easy words** buttons. Finished lessons, the cube on screen and settings are saved on the device. Open the site in Safari, tap Share, then Add to Home Screen; after the first visit it works offline.

## Files

- `index.html`: complete app, including all JavaScript and CSS. No build step or external dependencies.
- `sw.js`, `manifest.webmanifest`, `icons/`: offline support and the Home Screen icon.
- `TEACHING-METHOD.md`: instructor-facing teaching notes.
- `cube-paths-github-ready.zip`: source modules, build script, test scripts, and original test reports.

All cube processing stays in the browser. There are no accounts, trackers, or required network requests after the page loads.

## Development

Extract the ZIP to work with the source modules. `source/build.py` rebuilds `cube-paths.html`; copy the resulting file to `index.html` before publishing changes. GitHub Pages serves the `main` branch's root folder.

The included historical test reports cover 1,000 reproducible scramble solves and browser interactions at desktop and phone widths. These were Chromium tests; physical iPhone Safari has not been independently tested.

## Shared game shelf (`arcade.js`)

`arcade.js` links this game to the others and adds the math bonus, the skill tracker and screen breaks. The same file is in every game's repo: change one, then copy it to the rest. Progress is saved on the device only.

- **Math bonus:** five second grade questions for an in-game reward. One easy win, three on the focus skill (subtraction to start), then another win or a different skill. New steps are shown with pictures first, and a miss brings up the picture instead of the answer.
- **Questions in play:** one question at natural stops, a second chance for answering three when a run ends, and upgrades earned three questions at a time. How often is set under For grown-ups.
- **Skill tracker:** a step is known after 4 right in a row, or 5 of the last 6, on the first try. See it under All games, For grown-ups.
- **Screen breaks:** after 20 minutes of play, a one minute break at the next natural stop. Timing can be changed under For grown-ups.
