# G0062: Desert Rally

A 2D HTML5 Canvas racing and fuel-management game across 5 desert stages. Choose between risky canyon shortcuts and longer oasis trails, manage a strict fuel tank cap, unlock laser-gated routes via solar switches, and survive quicksand, boulders, and dust devils.

## Running the Game

Open `g0062_desert_rally.html` directly in any modern browser.

## Controls

- **Steer Left / Right:** `A` / `D`, `◄` / `►`, or on-screen steering buttons
- **Turbo Throttle:** Hold `W` / `▲` or `TURBO` (`365` target speed, `1.85×` fuel burn)
- **Coast (Save Fuel):** Hold `S` / `▼` or `COAST` (`165` target speed, `0.42×` fuel burn)
- **Restart Stage:** Press `R` or click `RESTART`

## Route Forks, Solar Switches & Refueling

- **2-Way & 3-Way Forks:** Smoothstep track splits let you choose between hazard-heavy shortcuts and longer fuel-rich oasis paths
- **Fuel Jerrycans & Oases:** Jerrycans grant instant fuel (`+150` bonus pts); Oasis zones continuously refill up to `maxFuel` (`28 L/s`)
- **Boost Pads:** Increase target speed to `420` for `1.65s` with efficient `0.65×` fuel burn
- **Solar Switches & Laser Gates:** Driving over Cyan Solar Plates unlocks corresponding Laser Gates ahead (`+250` bonus pts)

## Desert Hazards & Crosswinds

- **Off-Road Sand:** Leaving the track cuts speed (`0.64×`) and increases fuel burn (`1.45×`)
- **Quicksand Pits:** Cut speed (`0.48×`) and spike fuel burn (`2.15×`)
- **Boulders & Cacti:** Knock back laterally, reduce speed (`0.42×`), and spill `7.5 L` fuel
- **Roaming Dust Devils:** Oscillate across lanes; impacts spill `6.0 L` fuel
- **Closed Laser Gates:** Bounce the buggy back and spill `6.0 L` fuel
- **Crosswinds (Stages 4–5):** Apply steady lateral drift (`windX`) requiring counter-steering

## Stages & Scoring

| Stage | Name | Length | Max Fuel | Base Burn | Wind |
|---|---|---|---|---|---|
| 1 | Sunbaked Canyon | 5400 | 100 L | 3.10 L/s | 0 |
| 2 | Mirage Switchbacks | 6200 | 75 L | 3.25 L/s | 0 |
| 3 | Scorpion Dunes | 7000 | 80 L | 3.40 L/s | 0 |
| 4 | Dust Devil Basin | 7600 | 82 L | 3.50 L/s | +0.22 |
| 5 | Grand Sahara Crucible | 8600 | 85 L | 3.65 L/s | -0.18 |

**Win Score:** `1000 + round(fuel * 20) + bonusScore + max(0, round((60 - elapsedTime) * 10))`
