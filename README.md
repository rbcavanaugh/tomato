# Interval Timer (Tomato)

A tiny, installable Progressive Web App (PWA) workout timer supporting **AMRAP** and **EMOM** modes. No build step, no dependencies — just static files.

## Purpose

A minimal, distraction-free timer for interval-based workouts:

- **AMRAP** (As Many Rounds As Possible) — a single countdown for a set number of minutes.
- **EMOM** (Every Minute On the Minute) — a repeating countdown that beeps/vibrates at the start of each round, for a configurable number of rounds.

It's designed to be installed to a phone's home screen and used with the screen on during a workout (wake lock keeps the display alive), with audio and haptic cues marking round transitions.

## Code structure

The entire app lives in a handful of static files with no build tooling:

| File | Role |
|---|---|
| [index.html](index.html) | The whole app — markup, CSS, and JS in one file (self-contained, IIFE-wrapped script) |
| [manifest.json](manifest.json) | Web app manifest — enables "Add to Home Screen" / standalone install |
| [service-worker.js](service-worker.js) | Caches the app shell for offline use (cache-first, falls back to network, then to `index.html`) |
| [icon-192.png](icon-192.png), [icon-512.png](icon-512.png) | App icons (regular + maskable) |
| [tomato.Rproj](tomato.Rproj) | RStudio project file (not used by the app itself — leftover/editor convenience) |

Inside `index.html`'s `<script>`, the app is organized into clear sections:

- **State** — timer settings, mode, accent color, run state (`idle` / `running` / `paused` / `finished`), all persisted to `localStorage`.
- **Helpers** — time formatting, settings persistence, accent color application.
- **Audio** — `AudioContext`-based beep generator for round/finish tones.
- **Wake lock** — keeps the screen on while a timer is running, re-acquired on tab visibility change.
- **Timer engine** — a `setInterval`-driven `tick()` loop computing elapsed time from wall-clock timestamps (drift-resistant, pause-aware) and driving the countdown display, progress ring, and round transitions.
- **Events** — wires up mode toggle, stepper controls, start/pause/resume, reset, and the accent color picker drawer.
- **Service worker registration** — registers `service-worker.js` for offline/installable behavior.

## Core features

- **AMRAP / EMOM modes** with a locked mode toggle while running.
- **Configurable settings**: AMRAP minutes, EMOM minutes-per-round, and EMOM round count, via +/- steppers.
- **Circular progress ring** synced to the current round's remaining time.
- **Round dots** (EMOM only) showing completed / current / upcoming rounds.
- **Audio + haptic cues**: a beep on each round change, a distinct 3-tone finish beep, and vibration pulses (where supported).
- **"Urgent" state**: countdown pulses/highlights in the last 3 seconds of a round.
- **Screen wake lock** while running, so the display doesn't sleep mid-workout.
- **Accent color picker** — a bottom drawer with an Okabe–Ito (colorblind-safe) swatch palette, persisted to `localStorage`.
- **Persistent settings** — mode, timer values, and accent color all survive reloads via `localStorage`.
- **Installable PWA** — manifest + service worker enable offline use and home-screen installation, with iOS-specific meta tags for a native-like standalone experience.
