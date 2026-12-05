# THE GRAVITY OF INK

**An Illuminated Balancing Adventure**

Version 1.0.0 · Initial Release

The Gravity of Ink is a browser-based 2D puzzle adventure presented as an
illuminated manuscript. Players balance parchment bundles, wooden crates,
sealed manuscript containers and other weights while navigating winding paths
and adapting to gravity that turns 90 degrees clockwise after every five valid
player actions.

The project uses dependency-free HTML5, CSS3, JavaScript and Canvas. It has no
build step and does not require a backend.

## The five folios

1. **The First Balance** - Learn the plumb-bob, inclinometer, load
   repositioning and basic route navigation.
2. **The Crooked Path** - Navigate sharper turns, narrow passages and a wider
   variety of load weights.
3. **Weight of Secrets** - Balance uneven loads at strategic manuscript
   checkpoints.
4. **Turning Gravity** - Complete gravity puzzles in down, left, up and right
   orientations.
5. **The Final Manuscript** - Combine route navigation, balancing, gravity,
   collisions and five checkpoint objectives to restore the ancient seal.

## Gameplay controls

- **Mouse or touch:** select and drag the plumb-bob or staged cargo in the Canvas.
- **Load cards:** select a load, then use the Load or Unload control.
- **Route choices:** select a connected passage and use Travel.
- **Canvas keyboard controls:** focus the Canvas, press Space or Enter, and use
  Arrow keys to move the plumb-bob. Hold Shift for a larger movement step.
- **Pause:** use the Pause control in the gameplay heading.
- **Restart:** use the route or pause-menu restart controls.

Ordinary pointer movement does not count as a valid action. Only completed
plumb-bob repositioning, completed valid load movement or placement, and route
passages count toward the five-action gravity threshold.

## Gravity and balancing

Gravity starts downward and rotates clockwise:

`DOWN -> LEFT -> UP -> RIGHT -> DOWN`

After every five valid actions, the existing shared physics applies the next
gravity vector to the plumb-bob, loads, inclinometer reference and balance
calculations. The HUD shows the active direction, action count and remaining
actions.

Balance uses the existing weight-distribution and inclinometer model. The status
may be stable, unstable or critical. It responds to actual load positions,
weights, route inclination and gravity direction.

## Run locally

Open `index.html` in a modern Chromium-based browser, Firefox, or another modern
browser. A local server is optional, but it is useful for consistent browser
storage behavior:

```bash
cd "/home/srinivi/Chronicle Inclinometer"
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

No package installation or build command is required.

## Project structure

```text
.
├── index.html             # Screens, HUD, settings and Canvas markup
├── style.css              # Manuscript theme, layout and animations
├── script.js              # State, physics, routes, rendering and audio
├── README.md              # Project and gameplay documentation
├── TESTING_REPORT.md      # Phase 19 and final QA results
├── CHANGELOG.md           # Release milestone summary
├── .gitignore             # Local temporary-file exclusions
└── assets/
    ├── images/            # Reserved illustration assets
    ├── audio/             # Reserved external audio assets
    └── sprites/           # Reserved sprite assets
```

The Phase 18 audio implementation uses synthesized Web Audio tones, so no external
music or effect downloads are required.

## Audio and settings

The Settings screen includes:

- Master volume
- Music volume
- Sound-effects volume
- Ambient volume
- Background music toggle
- Sound-effects toggle
- Ambient-audio toggle
- Mute-all toggle
- Restore-default-audio action

Audio starts only after a user interaction in accordance with browser autoplay
rules. Audio preferences are saved in localStorage and the game remains playable
when audio is unavailable or muted.

## Save and progression

Progress is saved under `gravity-of-ink-progress` in localStorage. The game
preserves:

- Level completion
- Level unlock state
- Level 5 campaign-completed state

Replaying an earlier level does not erase later unlocks. Empty, missing or
invalid saved data falls back safely to the initial state.

Audio preferences are stored under `gravity-of-ink-settings`.

## Visual and accessibility notes

- Warm parchment, antique gold, ink-brown and burgundy palette
- Responsive desktop and Chromebook layouts
- Canvas scaling with high-density display support
- Keyboard-focusable Canvas and controls
- Reduced-motion media-query support
- Visual gameplay feedback remains available when audio is disabled

## Screenshots

Add release screenshots to this section before publishing:

```text
docs/screenshots/main-menu.png
docs/screenshots/level-selection.png
docs/screenshots/level-five.png
```

## Developer credits

Developer credit: **To be provided**

Concept and implementation: existing project development phases

Special thanks: players and testers who completed the five-folio journey.

The project uses Google Fonts when internet access is available, with local
Georgia and other serif system fonts as fallbacks. Web Audio tones are generated
locally and no commercial music assets are bundled.

## Future improvements

Future work may include external licensed audio recordings, additional
screenshots, credits supplied by the developer, and comprehensive release
automation. It should not alter the established five-level mechanics.

## Testing

Final state and browser checks are recorded in [TESTING_REPORT.md](TESTING_REPORT.md).
The testing report identifies automated browser checks performed and the final
manual playthrough areas that should be rechecked on target hardware.
