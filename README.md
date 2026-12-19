# Saqy Water Meter

A browser-based mobile web app that helps homes and small farms in Al Dhafra record water-meter readings, see how much water they actually use between readings, and spot rising use or a possible leak early — before it becomes a big bill or wasted water.

**Live MVP:** https://engahmedibrahimhassan.github.io/saqy-water-meter/

**For judges:** [JUDGES.md](JUDGES.md)

## The problem

In Al Dhafra, many homes and small farms only see their water use as one number on a bill. A slow leak or a gradual rise in consumption is hard to notice from a single meter reading, so it can run for weeks before anyone acts. People need a simple way to turn occasional meter readings into a clear picture of use over time.

## Who it is for

- Households in Al Dhafra who want to understand and control water use.
- Small farms that need an early warning when consumption starts climbing.

## What Saqy does

- Record a meter reading (in m³) from a phone browser — no installation.
- Calculate the water used between readings.
- Chart use over time so trends are visible at a glance.
- Flag rising use early, so a possible leak is checked sooner.

## How to try it (2 minutes)

1. Open the live MVP: https://engahmedibrahimhassan.github.io/saqy-water-meter/
2. Enter **1000** as the first meter reading and tap **Save reading**.
3. Enter **1002** as the second reading and tap **Save reading** (2 m³ used).
4. Enter **1005** as the third reading and tap **Save reading** (3 m³ used, more than the previous period).
5. Watch the calculated use and chart update — the **"Use went up"** warning appears because use rose from 2 m³ to 3 m³.

## Evidence from real users

Two people outside the team tested the working core of the app — opening the MVP, saving readings and reviewing the calculated use — before the final submission.

## Changes since Milestone 3

- Final submission prepared with the public repository and live MVP link.
- README completed to explain the problem, the solution and how to try it.

## Feasibility and impact

Saqy runs entirely in the browser, so it needs no app-store release and no new hardware: a phone and the existing water meter are enough. That keeps the cost of adoption close to zero for a household or small farm, while earlier leak detection saves both water and money. Next steps are reminders to take readings, Arabic-first onboarding for Al Dhafra users, and a simple monthly summary a family or farm can share.


## Tools used

- HTML
- CSS
- JavaScript
- localStorage
- GitHub Pages
- Muse AI assistance
