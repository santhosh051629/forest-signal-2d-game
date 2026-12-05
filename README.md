# Forest Signal

A 2D browser adventure built with HTML5 Canvas and JavaScript.

## Run the game

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. Select **Enter the Forest** to begin.

No build step or package installation is required. The game runs directly in a modern browser.

## Controls

| Action | Keyboard | Mobile |
|---|---|---|
| Move | W, A, S, D or arrow keys | Direction pad |
| Pause / resume | P or Escape | Pause button |
| Activate a forest switch | Space | ✦ button |

## Objective

Follow the glowing signals, collect each signal, and reach the blue extraction beacon.

### Level 1 — The Awakening

- Collect 3 signals.
- Reach the extraction beacon.
- Manage the energy meter and countdown.

### Level 2 — The Forgotten Grove

- Collect 4 signals.
- Activate all three environmental switches with the interaction control.
- Stay within the 65% starting energy cap; stand near an activated switch to recharge.
- Reach the extraction beacon after the signals and switches are complete.

## Extra features

- Pause and resume without consuming timer or energy.
- Best score is saved in the browser when local storage is available.
- A live distance hint helps guide you toward the current signal.
- Touch controls capture the pointer and clear movement input when the tab loses focus.

## Project files

- `index.html` — game interface, styles, Canvas rendering, controls, and game logic.
- `TESTING.md` — manual gameplay and device test checklist.

## Current scope

The game currently contains two playable stages. Keyboard and touch controls are implemented. Browser/device playtesting is still needed before calling the game fully tested.

## Suggested testing

- Complete each level from start to finish.
- Check keyboard movement and touch controls on a phone.
- Confirm Level 2 cannot be completed before all switches are activated.
- Check timer, energy, score, retry, and level progression.
- Watch the browser developer console for errors.
