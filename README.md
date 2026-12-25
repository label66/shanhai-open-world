# Shanhai Beasts: Open World

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/label66/shanhai-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/label66/shanhai-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open-world game inspired by the *Shan Hai Jing* (Classic of
Mountains and Seas), built for the make.fun bounty
**"Make the best open world game"**. Pure Canvas 2.5D rendering,
**zero dependencies, zero network requests** — one HTML file, playable offline.

## Gameplay

You are a traveler newly arrived in Shanhai. Follow the golden pillar of
light through the main quest chain and cross the whole continent:

1. **Into the Shanhai · Visit Qingqiu** — travel to Qingqiu Temple and
   speak with the Nine-Tailed Fox
2. **Gather the Spirit Orbs** — collect 3 Spirit Orbs across the world
3. **Light the Kunlun Gate** — climb the northern snow mountains and pass
   through the gate above the clouds
4. **Wake the Golden Crow** — journey east to the Fusang Tree and greet
   the dawn
5. **Free Roam** — Guixu Lighthouse, Qiongqi Den, Taoyuan Village...
   Shanhai is boundless

### The World

- **6 landmarks**: Qingqiu Temple (four-tier pagoda + torii gate),
  Fusang Tree (Golden Crow circling its crown), Kunlun Gate (rune pillars
  + portal veil), Guixu Lighthouse (sweeping beam), Qiongqi Den (glowing
  eyes + fanged cave mouth), Taoyuan Village (chimney smoke + festival
  lanterns)
- **6 roaming beasts**: Nine-Tailed Fox, Qiongqi, Bifang, Xuangui, Fuzhu
  and the Little Qingqiu Fox, each wandering its own territory
- **Mount**: the Qilin — summon it (F), ride it (E), cross rivers on
  clouds at double speed
- **Terrain**: snow mountains, cherry-blossom groves, bamboo sea, red
  maple forest, rivers and lakes, a stone bridge, and a path network
  linking every landmark
- **Atmosphere**: day/night cycle (golden hour by default), sunset glow,
  drifting clouds and mist, falling petals and fireflies, glowing stone
  lanterns, location banners, quest pillar and minimap navigation

### Controls

| Key | Action |
|---|---|
| WASD / Arrow keys | Move |
| Shift | Sprint (drains stamina) |
| Space | Dash |
| E | Ride / dismount |
| F | Summon Qilin |
| Mouse click | Click to walk |
| Mouse wheel | Zoom |

## Run

```bash
node main.ts          # Node 22+, then open http://localhost:8080/
# or any static server pointed at game/
python3 -m http.server -d game 8080
# or open game/index.html directly in a browser
```

## Screenshot mode

`?shot=1` Qingqiu Temple at dusk · `?shot=2` Riding at the Fusang Tree ·
`?shot=3` Kunlun Gate in the snow · `?shot=4` Guixu Lighthouse lakeside.
Screenshot mode fixes the camera, time of day and quest stage, and hides
the controls hint.

## Layout

```
main.ts                  Node 22 entrypoint (zero dependencies)
game/index.html          The game itself (self-contained, no external assets)
screenshots/             Entry screenshots (JPEG)
vendor/makefun-game.ts   Vendored make.fun kit copy, unchanged
LICENSE                  MIT
```

## Tech

- Hand-written Canvas 2D rendering: pre-rendered terrain, depth sorting,
  procedurally drawn buildings/beasts/characters, particle systems,
  day/night light overlays
- Seeded random vegetation and terrain — the same world every visit
- No images, no fonts, no CDN — fully offline

---

<sub>Entered on [make.fun](https://make.fun/?ref=phone&utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
