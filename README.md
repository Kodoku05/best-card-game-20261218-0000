# Ember Duel

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Kodoku05/best-card-game-20261218-0000/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Kodoku05/best-card-game-20261218-0000/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A fast, original card battle for the desktop browser. Outplay the Ember
Warden: spend 3 energy a round on attacks, shields, heals and draws, chain
cards of the same suit for +3 bonus damage, and bring the Warden's life from
30 to 0 before yours falls.

## Play

Open `game/index.html` in a desktop browser — no network, no build step.
Click a card (or press 1–5) and press Enter / Play Card; press E or End Turn
to hand over to the Warden's AI. M mutes the synthesized WebAudio sound
effects and ambient tones.

## Layout

- `game/index.html` — the whole game: title screen, card table with both
  hands, life/shield/score totals, victory and defeat screens, sound + mute.
- `screenshots/` — real renders of the game (title, table, victory, defeat).
- `main.ts` — hand-in program: copies `game/` + `screenshots/` to the output
  directory and writes `dossier.json` via `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged.

Run the hand-in locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

Entered in [Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000)
on make.fun. MIT licensed.

<!-- Ember Duel: a tiny card duel with synthesized WebAudio. -->
