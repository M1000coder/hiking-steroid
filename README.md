# 🥾 Hiking Steroid

**Time, water and daylight planned before the trailhead.**

Built for hikers, trail runners and walkers: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Trails & hikes** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Hiking Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Hiking time (Naismith): Distance (km) = 14, Ascent (m) = 650, Flat pace (km/h) = 5 → **3.88 hours**
- Average pace: Distance (km) = 14, Time (h) = 3.9 → **3.59 km/h**
- Climb rate: Ascent (m) = 650, Climbing time (h) = 2.2 → **295.45 m/hour**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/hiking-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Trails & hikes board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Hiking time (Naismith)** (hours)
- **Average pace** (km/h)
- **Climb rate** (m/hour)
- **Water to carry** (litres)
- **Calories burned guide** (kcal)
- **Pack weight share** (% of body weight)
- **Daylight margin** (hours)
- **Descent time guide** (hours)
- **Steps for distance** (steps)
- **Summit temperature drop** (°C colder)
- **Food weight to carry** (g)
- **Turnaround time** (hour (24h))

## Honest limits

- Planning estimates (Naismith-style timing and standard guides), not a safety guarantee. Weather, terrain, fitness and altitude change everything; carry map, water and layers, tell someone your route, and turn back early when conditions demand it.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
