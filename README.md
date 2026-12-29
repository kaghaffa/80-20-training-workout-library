# 80/20 Workout Library Lookup

A lightweight single-page app for quickly looking up workouts from the [80/20 Endurance](https://www.8020endurance.com/8020-workout-library/) workout library.

## Usage

Open `index.html` in any browser. Type a workout code (e.g. `RRe9`, `CFo3`, `SCI1`) and the matching workout details appear instantly.

## Features

- **479 workouts** across Run (190), Bike (218), and Swim (71)
- Instant filter-as-you-type search across codes, categories, sport, and descriptions
- Tap a workout (or press Enter on a code) to open a full workout view with a shareable link
- Workout view breaks each workout into numbered steps (with repeat blocks), a zone breakdown, and a tappable timeline with time/distance markers
- Optional personal zone ranges (heart rate, pace or power) per sport, shown next to every step — copy them from the 80/20 Zones app or Zone Calculator
- **Recently viewed** — the last workout you opened is shown at the top when you reopen the app, so you don't have to retype it (stored locally in your browser)
- Case-insensitive matching
- **Training plan** (My plan): upload your whole plan once as screenshots of the plan table (one or several; weeks are matched by their numbers). The codes are read in your browser, and the review shows each screenshot above what was read, in the same layout, with each week's printed totals checked against its workouts. Screenshots aren't stored
  - Set race day and every week lands on the calendar; the plan opens on this week's board, where you drag workouts between days (or pick a day from each card's menu), remove one you don't want that week (it can be put back), and tap one for details
  - Whole-plan view with a row per week: repeat a week, add a break week, remove a week, or shift the whole plan a week earlier or later. When a change reaches the current week, you choose between keeping race day and keeping this week
  - Send to phone: a QR code or link that carries the whole plan (no account or server; each device keeps its own copy)
- Effort profile for every workout — block width is time or distance, height is the zone — so you can read a session's shape at a glance
- Each step shows when it starts (clock time, or distance for swims and mile-based runs)
- Dark theme in Barlow Condensed + IBM Plex Sans; color is reserved for training zones
- Zero dependencies — single HTML file, no build step (the plan feature loads [Tesseract.js](https://github.com/naptha/tesseract.js) and a QR code library from a CDN when first used)

## Workout Categories

| Sport | Categories |
|-------|-----------|
| Run | Recovery (RRe), Foundation (RF), Aerobic Intervals (RAe), Long (RL), Cruise Intervals (RCI), Tempo (RT), Fast Finish (RFF), Long Fast Finish (RLFF), Anaerobic Intervals (RAn), Short Intervals (RSI), Hill Repeats (RHR), Mixed Intervals (RMI), Speed Play (RSP), Long Intervals (RLI), Long Speed Play (RLSP), Long Marathon Simulator (RLMS), Taper (RTa) |
| Bike | Recovery (CRe), Foundation (CF), Aerobic Intervals (CAe), Cruise Intervals (CCI), Tempo (CT), Fast Finish (CFF), Force (CFo), Mixed Intervals (CMI), Anaerobic Intervals (CAn), Speed Play (CSP) |
| Swim | Recovery (SRe), Foundation (SF), Aerobic Intervals (SAe), Cruise Intervals (SCI), Tempo (ST), Mixed Intervals (SMI), Short Intervals (SSI), Speed Play (SSP), Taper (STa), Time Trial (STT) |

## Data Source

All workout data is sourced from the [80/20 Endurance Workout Library](https://www.8020endurance.com/8020-workout-library/). Workouts are copyright Matt Fitzgerald and David Warden and are provided for personal use only.
