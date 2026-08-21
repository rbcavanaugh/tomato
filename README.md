# Interval Timer (Tomato)

A tiny, installable Progressive Web App (PWA) workout timer supporting **AMRAP** and **EMOM** modes. No build step, no dependencies — just static files.

The repository is called tomato only because the UI is inspired from pomodoro study apps rather than workout apps.

A minimal, distraction-free timer for interval-based workouts:

- **AMRAP** (As Many Rounds As Possible) — a single countdown for a set number of minutes.
- **EMOM** (Every Minute On the Minute) — a repeating countdown that beeps/vibrates at the start of each round, for a configurable number of rounds.

It's designed to be installed to a phone's home screen and used with the screen on during a workout (wake lock keeps the display alive), with audio and haptic cues marking round transitions.

It's not design to track your workouts or weights or anything. Use a workout app or smart watch or a good ol notebook for that. 

I didn't write the code. Claude did mostly. No promises.

## Code structure

The entire app lives in a handful of static files with no build tooling:

| File | Role |
|---|---|
| [index.html](index.html) | The whole app — markup, CSS, and JS in one file (self-contained, IIFE-wrapped script) |
| [manifest.json](manifest.json) | Web app manifest — enables "Add to Home Screen" / standalone install, and defines home-screen app shortcuts |
| [service-worker.js](service-worker.js) | Caches the app shell for offline use (cache-first, falls back to network, then to `index.html`) |
| [icon-192.png](icon-192.png), [icon-512.png](icon-512.png) | App icons (regular + maskable) |
| [tomato.Rproj](tomato.Rproj) | RStudio project file (not used by the app itself — leftover/editor convenience) |

Inside `index.html`'s `<script>`, the app is organized into clear sections:

- **State** — timer settings, mode, accent color, mute flag, run state (`idle` / `running` / `paused` / `finished`), all persisted to `localStorage`. Reads a `?mode=amrap|emom` URL param (used by the home-screen shortcuts) to preselect a mode on load.
- **Helpers** — time formatting, settings persistence, accent color application, and a hue-distance color picker (`pickSecondaryColor`) that auto-derives a second palette color from the current accent for anything that needs to visually pair with it without clashing.
- **Audio** — `AudioContext`-based beep generator for round/finish tones, gated by the mute flag, plus an Audio Session API hint (`'ambient'`) so beeps duck other apps' audio instead of interrupting it, where supported.
- **Wake lock** — keeps the screen on while a timer is running, re-acquired on tab visibility change.
- **Timer engine** — a `setInterval`-driven `tick()` loop computing elapsed time from wall-clock timestamps (drift-resistant, pause-aware) and driving the countdown display, progress rings, dot grid, and round transitions.
- **Finish sequence** — a full-screen "Circuit Complete" overlay with a looping firework animation (multiple bursts of varying size/density per cycle, several cycles with pauses between), dismissed by tapping a button.
- **Events** — wires up mode toggle, hold-to-repeat stepper controls, start/pause/resume, reset, mute toggle, and the accent color drawer (openable by tap, dismissible by tap-outside or a swipe-down gesture).
- **Service worker registration** — registers `service-worker.js` for offline/installable behavior, and listens for a genuine update (a new service worker taking control) to enable a "Refresh app" button rather than silently doing nothing.

## Core features

- **AMRAP / EMOM modes** with a locked mode toggle while running, launchable directly from home-screen app shortcuts (long-press the app icon).
- **Configurable settings**: AMRAP minutes, EMOM minutes-per-round, and EMOM round count, via +/- steppers that support both a quick tap (±1) and press-and-hold (auto-repeats, accelerating the longer it's held).
- **Two progress rings**: a thick per-round ring in the accent color, plus a thin outer ring (EMOM only) tracking overall workout completion in an automatically-chosen secondary color.
- **Round dots** (EMOM only) laid out in evenly-balanced rows (so a full row reads as a clean fraction of the workout), filling in the same secondary color as the outer ring as each round starts.
- **Audio + haptic cues**: a beep on each round change, a distinct 3-tone finish beep, and vibration pulses (where supported) — all sound can be muted via a persistent toggle.
- **"Urgent" state**: countdown pulses/highlights in the last 3 seconds of a round.
- **Screen wake lock** while running, so the display doesn't sleep mid-workout.
- **Finish celebration** — a "Circuit Complete" overlay with a multi-loop firework animation drawn from the accent palette, staying up until dismissed.
- **Accent color picker** — a bottom drawer with an Okabe–Ito (colorblind-safe) swatch palette, persisted to `localStorage`; swipe down or tap outside to dismiss.
- **Mute toggle** — a persistent icon button next to the accent color picker that silences all beep/finish sounds (vibration is unaffected).
- **Refresh app** — a button in the drawer, disabled until a real update has been installed, so updates can be picked up with one tap instead of reinstalling.
- **Persistent settings** — mode, timer values, accent color, and mute state all survive reloads via `localStorage`.
- **Installable PWA** — manifest + service worker enable offline use and home-screen installation, with iOS-specific meta tags for a native-like standalone experience.

## Updating the deployed app

Browsers only detect a new service worker by diffing `service-worker.js` itself — changes to `index.html` or other cached files alone won't trigger an update. **Bump the `CACHE` version string in [service-worker.js](service-worker.js:1) on every deploy**, or installed copies of the app will keep serving stale content indefinitely.
