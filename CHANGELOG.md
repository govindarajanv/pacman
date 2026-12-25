# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.1.0] - 2026-12-25

### Fixed

- Added the missing `LICENSE` file (MIT was claimed in `README.md` and
  `package.json` but no license file existed).
- Fixed a broken `file:///` link to `.github/workflows/deploy.yml` in the README.
- Fixed a Web Audio node leak: `sirenGain` / `sirenModGain` were never
  disconnected in `stopSiren()`, leaking 2 `GainNode`s per siren mode change.
- The normal background siren now actually speeds up as dots deplete
  (the `speedFactor` was previously ignored while the siren was already running).
- Bottom-HUD fruit icons now use the level→fruit mapping, so e.g. a level-13
  board shows Keys instead of repeating the cherry→bell sequence.
- Removed dead code in `Fruit.resetForLevel` (overridden mapping logic);
  `fruitIndexForLevel()` in `constants.js` is now the single source of truth.

### Added

- **"Cruise Elroy" Blinky**: speeds up 5% at ≤ 20 dots remaining and 10% at
  ≤ 10 dots remaining (authentic arcade behavior).
- **Pinky overflow bug replication**: when Pac-Man faces up, Pinky's target
  also drifts 4 tiles left, matching the original arcade AI.
- Ghosts inside the ghost house now turn blue on energizer consumption and
  emerge already frightened.
- Mobile D-pad buttons respond on `pointerdown` instead of `click` for
  snappier control.

---

## [1.0.0] - Initial release

- Classic 28×31 maze, 240 pellets + 4 energizers, tunnel wrap-around.
- Four ghosts with distinct authentic AI personalities and scatter/chase waves.
- Frightened mode with 200→1600 combo scoring and eaten-eyes revival.
- Fruit bonus system with 8 fruit types by level.
- Fully synthesized 8-bit audio (Web Audio API) — no external assets.
- Keyboard, swipe, and virtual D-Pad controls; CRT scanline toggle; high-score
  persistence via `localStorage`.
