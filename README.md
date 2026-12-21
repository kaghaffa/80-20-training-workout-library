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
- **Week planner** (Plan a week): add a screenshot of a week from your 80/20 plan and the codes are read in your browser. The review shows your screenshot above what was read, in the same Mon–Sun grid, with the plan's totals checked against the workouts so you can confirm nothing was missed. Then drag the workouts (or pick a day from each card's menu) to sort them into Monday–Sunday; tap one to see its details. Codes can also be typed. The screenshot isn't stored; the week is saved locally in your browser
- Effort profile for every workout — block width is time or distance, height is the zone — so you can read a session's shape at a glance
- Each step shows when it starts (clock time, or distance for swims and mile-based runs)
- Dark theme in Barlow Condensed + IBM Plex Sans; color is reserved for training zones
- Zero dependencies — single HTML file, no build step (the week planner loads [Tesseract.js](https://github.com/naptha/tesseract.js) from a CDN the first time you read a screenshot)

## Workout Categories

| Sport | Categories |
|-------|-----------|
| Run | Recovery (RRe), Foundation (RF), Aerobic Intervals (RAe), Long (RL), Cruise Intervals (RCI), Tempo (RT), Fast Finish (RFF), Long Fast Finish (RLFF), Anaerobic Intervals (RAn), Short Intervals (RSI), Hill Repeats (RHR), Mixed Intervals (RMI), Speed Play (RSP), Long Intervals (RLI), Long Speed Play (RLSP), Long Marathon Simulator (RLMS), Taper (RTa) |
| Bike | Recovery (CRe), Foundation (CF), Aerobic Intervals (CAe), Cruise Intervals (CCI), Tempo (CT), Fast Finish (CFF), Force (CFo), Mixed Intervals (CMI), Anaerobic Intervals (CAn), Speed Play (CSP) |
| Swim | Recovery (SRe), Foundation (SF), Aerobic Intervals (SAe), Cruise Intervals (SCI), Tempo (ST), Mixed Intervals (SMI), Short Intervals (SSI), Speed Play (SSP), Taper (STa), Time Trial (STT) |

## Data Source

All workout data is sourced from the [80/20 Endurance Workout Library](https://www.8020endurance.com/8020-workout-library/). Workouts are copyright Matt Fitzgerald and David Warden and are provided for personal use only.
