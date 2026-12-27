# Changelog

## 2026-12-27

### Added
- The game: six waves, four kinds of enemies, asteroids that break apart, near miss bonus, turbo, boost with a roll, sounds made in code, touch controls.
- README, MIT license for the code, separate terms for the pictures.
- Settings for Cloudflare Workers.
- 3D ships and tumbling 3D rocks, lit by explosions and shots. Flat pictures remain as a fallback.
- Three enemies that weaken the player: Leech, Viper and Warden. A boost shakes the effects off.
- Settings: graphics Low, Medium, High; enemies Easy, Medium, Pro; automatic fire; frame counter.
- `F` and the touch button `Turn` swing the ship around to fire backward.
- Volume slider and full screen, both in the settings; full screen also on the start screen.
- Restart and Main menu buttons, best score on the start screen.
- Protection for the first seconds of every wave, shown as a light blue ring.
- Short explanations of the effects and the Dreadnought in the settings.

### Changed
- The player ship is 10% larger and fires faster in series. `F` no longer fires.
- Engine flames come from the two nozzles, are longer and have several colors.
- Graphics Low draws about 15% more detail.
- The labels for weakening effects are transparent and stand below each other. The life of the Dreadnought is shown on the right, below the wave.
- `R` asks for a second press during a game.
- Automatic fire works only while the player flies.
- The settings show the current picture size. A lowered resolution goes up again between waves.

### Fixed
- An idle ship no longer earns points, destroys ships or clears waves.
- The wave text matches the fire setting and is hidden during a pause.
- The settings panel is darker, so its text is easier to read over rocks and ships.
- On phones held sideways the score, settings, sound and wave panels no longer cover each other or the touch buttons.
