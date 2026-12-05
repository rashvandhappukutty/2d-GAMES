# Architecture — G0062: Desert Rally

## Subsystems in `g0062_desert_rally.html`

1. **`SoundEngine`:** Continuous lowpass-filtered sawtooth engine rumble whose pitch/gain scales with speed, plus procedural SFX for fuel pickups, boost pads, solar switches, crashes, and stage completion.
2. **Fork Spline Geometry (`getRoadSegmentsAt`, `checkOnRoad`):** Smoothstep-blended multi-branch segments (`centerX`, `halfWidth`) over longitudinal track distance `y`, with sinusoidal meandering on single-track sections.
3. **Terrain & Sprite Renderer (`draw`, `getThemePalette`):** Stage-specific desert palettes (`canyon`, `mirage`, `dunes`, `storm`, `crucible`), scrolling dune ripples, tire skid marks, fork signposts, interactive track items, and the orange rally buggy with headlights and turbo flame.
