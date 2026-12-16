# Double Take — Spot the Difference

A complete, original spot-the-difference game for the desktop browser. Two
near-identical, hand-drawn pictures sit side by side; find every sneaky change
before the clock eats your score.

![Harbor Morning, mid-game](screenshots/1-harbor.jpg)

## The scenes

| Scene | Differences | Par time |
|---|---|---|
| 1 · Harbor Morning — lighthouse, sailboats and a harbour cat's-eye view | 6 | 1:30 |
| 2 · The Reading Nook — tea, books, a clock and one very sleepy cat | 7 | 2:00 |
| 3 · Starlight Camp — tent, telescope, owl and a curious fox | 7 | 2:00 |

20 differences in total. Every picture is drawn procedurally on `<canvas>` —
no image files, no fonts, no libraries, **no network requests**. The whole
game is the single file `game/index.html` (inline CSS + JS), so it plays
offline straight from disk.

## How to play

- **Mouse:** click a difference on *either* picture. A green ring + tick marks
  it on both twins, and the counter (`Found 3 of 6 · 3 remaining`) updates.
- **Keyboard:** arrow keys or `WASD` move the crosshair (`Shift` = fine steps),
  `Enter`/`Space` guesses, `Tab` switches between the two pictures,
  `1`/`2`/`3` jump between scenes, `H` hint, `R` restart, `N` next scene
  after finishing, `M` mute.
- Wrong guesses flash a red ✗, shake the picture, and add a **+5 second**
  penalty. Clicking an already-found spot is free.
- **Hints:** 3 per scene; a dashed ring pulses around one unfound difference.
- **Scoring:** 150 points per find, −25 per mistake, −50 per hint, −1 per
  second over par. Finishing earns 1–3 stars; your best score per scene is
  kept in `localStorage`.
- Sound effects are generated with WebAudio — no audio files.

## Run it

```sh
# Option A: just open the file
open game/index.html            # or double-click it

# Option B: tiny local server (Node 22.18+)
node serve.ts                   # then visit http://localhost:8080

# Build the hand-in bundle (copies game/ + screenshots/ and writes dossier.json)
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (repo root, Node 22 standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` using the
vendored make.fun library in `vendor/makefun-game.ts` (copied unchanged from
the official bounty kit).

## Screenshots

`screenshots/` holds four real renders of the game mid-play (found differences
ringed, several still hiding, remaining counter visible), taken with headless
Chrome from these URLs — the query parameters preset a mid-game state:

```
game/index.html?level=1&found=3&time=47
game/index.html?level=2&found=3&time=68&mistakes=1
game/index.html?level=3&found=4&time=83
game/index.html?level=2&found=5&time=104&hint=1
```

## Layout

```
main.ts                  entry point: builds out/ + dossier.json (Node 22)
serve.ts                 optional local static server for game/
game/index.html          the entire game (offline, single file)
vendor/makefun-game.ts   make.fun kit library, copied unchanged
screenshots/             4 JPEG renders of the game in play
LICENSE                  MIT
```

## License

MIT — see [LICENSE](LICENSE). All art, names and code are original.

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) [![Rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/spacekil/double-take-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) [![Reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/spacekil/double-take-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
