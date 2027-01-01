# Sonant · Five practical workflows

Follow the decision behind a single cue and see why a quiet interface sometimes wins. These recipes use example data. This silent policy exercise uses illustrative timings. Try the linked playground for actual sounds and runtime diagnostics.

[Installation](../../README.md#get-started) · [Offline exercise](index.html) · [Captioned walkthrough](demo.mp4)

## 1. Confirm a save

Request one confirmation after a successful save. Trigger the same action during speech and inspect suppression in local diagnostics. Keep the saved label visible.

**Try it offline.** Choose **Confirm a save** in the exercise and compare **Active tab** with **Speech active**. A spoken sentence can take priority over a save cue.

## 2. Navigate a list

Move rapidly through adjacent rows. Check how a cooldown prevents a burst of feedback. Keep the focused row visually distinct.

**Try it offline.** Choose **Navigate a list** in the exercise and compare **Active tab** with **Speech active**. Repeated movement can be quiet for more than one reason.

## 3. Finish a task

Request a completion cue once when the upload finishes. Check the visible completion state with audio turned off. Verify that progress updates never trigger the final cue.

**Try it offline.** Choose **Finish a task** in the exercise and compare **Active tab** with **Speech active**. Completion is a single event.

## 4. Explain an error

Pair a visible retry affordance with restrained error feedback. Test while spoken guidance is active. Verify a repeated error is understandable even in silence.

**Try it offline.** Choose **Explain an error** in the exercise and compare **Active tab** with **Speech active**. Keep the retry action readable during speech.

## 5. Respect preferences

Add a settings control for interface audio. Mute it and repeat a notification. Check the trace and confirm the visual state remains intact.

**Try it offline.** Choose **Respect preferences** in the exercise and compare **Active tab** with **Speech active**. A muted user still gets the update.

The downloaded JSON records the selected exercise, its inputs and its result. It is an illustration, not an import file for the application.
