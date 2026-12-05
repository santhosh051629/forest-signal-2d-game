# Forest Signal — Test Checklist

This checklist describes manual checks for the current two-level browser game. Items are **not marked as passed** until someone runs them in a browser or on a device.

## Desktop browser

- [ ] Open `index.html` directly and confirm the title screen appears without console errors.
- [ ] Start the game and move with WASD and all four arrow keys.
- [ ] Collect all three Level 1 signals and reach the blue beacon.
- [ ] Confirm Level 1 completion unlocks Level 2 and carries the score forward.
- [ ] Pause with the on-screen button, then resume; confirm timer and energy do not decrease while paused.
- [ ] Pause and resume with both P and Escape.
- [ ] Refresh after earning a score and confirm the best score is retained when browser storage is enabled.
- [ ] In Level 2, confirm the beacon does not finish the level until all signals and all three switches are complete.
- [ ] Confirm the Level 2 energy value never exceeds its 65% cap.
- [ ] Confirm timeout and energy depletion show the retry screen.

## Mobile / touch

- [ ] Open the game on a phone in portrait and landscape orientations.
- [ ] Move in all four directions using the touch pad.
- [ ] Lift a finger outside a movement button and confirm movement stops.
- [ ] Switch tabs while moving and return; confirm no movement key remains stuck.
- [ ] Activate a nearby Level 2 switch with the ✦ button.
- [ ] Confirm HUD text and controls remain readable at a narrow screen width.

## Results

Record the browser/device, date, and any issues here after testing:

| Device / browser | Date | Result / issue |
|---|---|---|
| Not tested yet | — | Manual testing remains to be completed |
