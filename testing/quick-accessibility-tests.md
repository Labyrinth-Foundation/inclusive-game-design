# Quick Accessibility Tests

Accessibility review does not have to begin at the end of development. These short exercises are designed to expose assumptions while a project is still easy to change.

They are **tests for barriers**, not certifications that a game is accessible.

## No mouse

Put the mouse or trackpad away before launch.

Can you reach settings, start, play, pause, restart, navigate back, and exit using the keyboard or controller pathway the game claims to support?

## Reduced motion

Enable the platform's Reduce Motion preference before launch.

Exercise menus, transitions, gameplay feedback, camera effects, win and loss states, and continuously animated screens.

Look for large, spatial, continuous, or decorative motion that remains unnecessary.

## Large text

Increase the system text size substantially where the platform supports it.

Look for clipped labels, overlapping controls, lost information, fixed-height containers, and actions pushed offscreen.

## Sound off

Mute the device.

Can you still perceive every piece of information required to understand state and make decisions?

## Color without meaning

Inspect every place color changes.

For each one, ask: if the colors were indistinguishable, what other cue would communicate the difference?

## Imprecise touch

Deliberately tap near the edges of controls rather than their centers.

Look for small hit regions, crowded controls, irreversible mistakes, and gestures that demand unnecessary precision.

## One hand

Try the experience with one hand when that is plausible for the platform and game.

Look for simultaneous inputs, long holds, repeated presses, and controls whose placement creates unnecessary reach.

## Focus journey

Using keyboard or controller navigation, move through every menu in order.

Watch for invisible focus, surprising jumps, traps, focus that disappears when content changes, and dialogs that return focus somewhere unexpected.

## Controller-only menus

For a game that claims controller support, put the pointer aside and run the whole menu path with the controller only. Work through the steps below in order and note the result of each.

**First focus.** Launch the game and look at the screen before pressing anything. Pass: a visible focus indicator identifies a sensible selectable item. Fail: focus is invisible, offscreen, or hidden behind art.

**Direction.** Move through the menu in each direction. Pass: focus follows the layout you can see and stays where you expect. Fail: focus moves unpredictably, skips a reachable enabled control, or wraps in a way that loses your place.

**Disabled controls.** Find an option that is unavailable or greyed out. Pass: focus skips it, or it is clearly marked as unavailable. Fail: focus stops on it and nothing happens with no explanation.

**Dialogs and overlays.** Open a modal settings panel, confirmation, or overlay. Pass: focus moves into it and cannot activate background controls while the modal is open. Fail: focus remains behind the overlay, so you change controls you cannot see.

**Closing.** Close that dialog. Pass: focus returns to the opener, or a sensible alternative if that control no longer exists. Fail: focus unexpectedly jumps away or disappears.

**Back and cancel.** Press back or cancel repeatedly from a submenu. Pass: each press closes the current layer or returns to the expected previous menu; exit is deliberate. Fail: back traps you, unexpectedly quits the game, or discards settings without warning.

**Recovery.** Trigger an interruption such as a pause screen or system overlay, then return to the menu. Pass: focus is visible again and on a sensible item. Fail: focus is lost and you have to search for it.

**In and out.** Start gameplay, then return to the main menu or platform dashboard without the pointer. Pass: both directions complete. Fail: any step needs a pointer.

Record the controller type, platform, and game version you used, and for each failing step write what you pressed and what happened on screen.

## Record what failed

A useful accessibility test ends with specific observations:

- what action the player was trying to perform
- what input or setting was in use
- what barrier occurred
- whether the barrier prevented progress or made it unnecessarily difficult
- a reproducible path back to the problem

That gives the team something actionable to fix and retest.
