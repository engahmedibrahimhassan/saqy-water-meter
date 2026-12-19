# Saqy Water Meter — Notes for the Judges

**Live MVP:** https://engahmedibrahimhassan.github.io/saqy-water-meter/
**Repository:** https://github.com/engahmedibrahimhassan/saqy-water-meter

## Try it in 2 minutes

1. Open the live MVP above on a phone or computer browser. No installation or account is needed.
2. Enter **1000** as the first meter reading and tap **Save reading**.
3. Enter **1002** as the second reading and tap **Save reading** (2 m³ used).
4. Enter **1005** as the third reading and tap **Save reading** (3 m³ used).
5. The calculated use and chart update, and the **"Use went up"** warning appears because use rose from 2 m³ to 3 m³.

## How it works

```mermaid
flowchart LR
    A[User reads the existing water meter] --> B[Enters the reading in m³ in Saqy]
    B --> C[Reading is saved in the browser with localStorage]
    C --> D[Saqy calculates use between readings]
    D --> E[Chart shows use over time]
    D --> F{Latest use higher than previous use?}
    F -->|Yes| G["Use went up" early warning]
    F -->|No| H[Normal use shown]
```

## Technical notes

- One self-contained `index.html` file: HTML, CSS and JavaScript. No build step and no server.
- Readings are stored on the user's own device in the browser's `localStorage`, so the app works without an account and the data stays with the user.
- Use between two readings is calculated as the difference between consecutive meter readings, in cubic metres (m³).
- The chart is drawn from the saved readings so a rising trend is visible at a glance.
- The early-warning check compares the latest period's use with the previous period's use and flags it when use has gone up.
- Hosted free on GitHub Pages. Muse AI assistance was used during development, as listed in the README "Tools used" section.

## What is new in the approach

Saqy does not ask a household or small farm in Al Dhafra to buy a smart meter or new hardware. It turns the meter they already have into an early-warning tool: occasional manual readings become a clear picture of use over time, and a rise between periods is flagged early, while a slow leak can still be checked before it becomes a big bill or weeks of wasted water. The whole tool runs in a phone browser at near-zero adoption cost.

## What is real, and what is sample data

- **Real and working now:** entering and saving meter readings, the use calculation between readings, the chart, the "Use went up" warning, and on-device storage — all live at the MVP link above.
- **Sample data:** the 1000 / 1002 / 1005 readings in the "Try it" steps are example numbers so judges can see the warning in two minutes. They are not measurements from a real meter.
- **Not built yet (next steps):** reading reminders, Arabic-first onboarding for Al Dhafra users, and a simple monthly summary a family or farm can share.
- **Hardware:** Saqy deliberately needs no new hardware — a phone and the existing water meter are enough — so there is no hardware prototype to photograph.

## Evidence from real users

Two people outside the team tested the working core of the app — opening the MVP, saving readings and reviewing the calculated use — before the final submission.
