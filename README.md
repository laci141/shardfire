# Shardfire

**Play it live: https://shardfire.laszlokasa6.workers.dev**

A top-down space combat game for the browser with 3D ships and rocks. Fly in curves between tumbling asteroids, fight through six waves and bring down the Dreadnought.

![A Leech, a Warden and a Viper attack the player ship in front of the Orion Nebula](docs/gameplay.jpg)

It is one HTML file, drawn with WebGL 2 and Canvas 2D: no libraries, no build step, and every picture is inside the file. Without WebGL 2 the game draws flat pictures instead. The sounds are made in code. It works on computers and phones.

## Controls

| Action | Keys |
| --- | --- |
| Fly, also diagonally | `W A S D` or arrow keys |
| Fire in series | hold `Space` or `J` |
| Fire at the cursor | hold the left mouse button |
| Turn around, hold to fire backward | `F` |
| Turbo | hold `B` while flying |
| Short boost with a roll | `Shift` or `E` |
| Restart, settings and pause, mute | `R` twice, `P` or `Esc`, `M` |

Phones get a stick and three buttons: `Fire`, `Turn` and `Boost`. Tap `Boost` to roll, hold it for turbo.

## Settings

| Setting | Choices |
| --- | --- |
| Graphics | `Low` for phones and older computers, `Medium`, `High`. Phones start on `Low` |
| Enemies | `Easy`, `Medium`, `Pro`. Stronger enemies give more points |
| Fire | `Hold`, or `Auto`: fires at targets ahead while you fly |
| Volume | 0 to 100%. `M` mutes |
| Full screen | Also on the start screen. Not offered by iPhones |
| Frame counter | Shows frames per second and the drawing size |

## Enemies

| Ship | From wave | Behavior |
| --- | --- | --- |
| Scout | 1 | Small and fast, dives at you and turns away |
| Raider | 2 | Fires bursts of three |
| Leech | 2 | Drains energy and shield with a beam |
| Viper | 3 | Corrosive shots: 40% more damage for a few seconds |
| Warden | 4 | Slow orbs that hold the ship back and block turbo |
| Lancer | 4 | Sends homing torpedoes |
| Dreadnought | 6 | The boss: fans of shots and pairs of torpedoes |

## Good to know

- A light blue ring protects the ship for the first seconds of every wave.
- The picture gets less sharp when the device is too slow and recovers between waves. The settings show the current size.
- A short boost shakes off every weakening effect.
- Lasers also stop enemy shots and torpedoes.
- Flying close past a large asteroid without touching it gives a near miss bonus and energy. Several in a row multiply it.
- Lasers, boost and turbo share the energy bar. The shield returns after a few seconds without a hit.
- The hull is repaired by 25 after every wave.

## Run it

Open `public/index.html` in a browser. Nothing to install.

The game runs in fixed steps of 1/120 second, and all chance in the gameplay comes from a seed. In the browser console, `Shardfire.newGame(42)` starts the run with seed 42.

## Files

| Path | Content |
| --- | --- |
| `public/index.html` | The whole game |
| `public/_headers` | Response headers on Cloudflare |
| `wrangler.jsonc` | Cloudflare settings |
| `docs` | Picture for this page |

## Publish

On Cloudflare, connect this repository under Workers & Pages. No build command; the deploy command is `npx wrangler deploy`. From then on every push to `main` goes live.

## License

The code is under the [MIT license](LICENSE). Pictures have their own terms, see [ASSETS-LICENSE.md](ASSETS-LICENSE.md).
