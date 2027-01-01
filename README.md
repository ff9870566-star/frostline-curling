# Frostline Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/ff9870566-star/frostline-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/ff9870566-star/frostline-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete, original curling game in a single static HTML file: top-down sheet and house,
red vs blue, 8 stones each alternating throws, aim line with landing preview, hold-to-charge
power, curl/spin, sliding friction and stone collisions, sweeping with visible brush trail and
ice spray, hog-line and out-of-bounds removal, closest-stone scoring, 4 ends with hammer
rotation, scoreboard, an AI opponent that draws into the house and takes out your shot stone,
win/loss settlement and restart. Night-arena visuals (floodlights, crowd, granite stones,
collision sparks) and fully synthesized WebAudio music and sound effects — no audio files.
Playable on desktop (keyboard + mouse) and on phones (touch: drag to aim, hold THROW to
charge, hold SWEEP or scrub to sweep). Zero external resources, zero network requests.

## Controls

- Desktop: move mouse to aim, hold mouse / Space to charge, release to throw; A/D or arrow
  keys set curl; hold mouse or S (or scrub quickly) to sweep; M toggles sound.
- Phone: drag on the ice to aim, ⟲/⟳ buttons set curl, hold THROW to charge and release to
  throw, hold SWEEP or scrub quickly to sweep, ↻ restarts.

## Run it

Open `game/index.html` in a desktop or mobile browser — it plays offline as-is.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22+, standard library only) copies `game/` and `screenshots/` to the output
directory and writes `dossier.json` with the vendored make.fun library in `vendor/`.

## Originality

Name, artwork, code, music and sound effects are original, created for this bounty.
No commercial game assets, names or code were copied.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
