# 🔥 Emberfall Deck — The Ashen Spire

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/tika0301/emberfall-deck/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/tika0301/emberfall-deck/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

An original single-file roguelike deckbuilder for the make.fun
**"Make the best roguelike deckbuilder game"** bounty. It runs entirely
in the browser.
No build step, no dependencies, no network — open `game/index.html` and play.

Climb three acts of a branching spire, build your deck card by card, stack
Poison and Burn, collect relics, and dethrone the Cinder King.

## How to play

1. **Start a run** — random seed, the daily seed, or any custom seed you type.
   The same seed always generates the same spire (deterministic PRNG).
2. **Choose your path** on the branching map: battles ⚔️, elites 💀 (they drop
   relics), shops 🛒, rest sites 🔥, mystery events ❓, and a boss 👑 per act.
3. **Fight turn-based battles.** You have 3 Energy per turn and draw 5 cards.
   The enemy's next move is always shown as an intent pill — block the big
   hits, race the small ones, and let damage-over-time tick.
4. **Build your deck.** After each victory, pick 1 of 3 reward cards (or skip
   to stay lean). Buy cards, relics and potions in shops; remove weak cards;
   upgrade cards at rest sites instead of healing.
5. **Survive all 3 acts** and defeat the Cinder King to win the run.

### Controls

- Mouse / touch: click cards, nodes, and buttons.
- Keyboard: `1`–`9` play the card in that hand slot, `E` ends your turn.

## Features

- **36 original cards** — attacks, skills and powers across common / uncommon /
  rare rarities, every card upgradeable (`Strike+`, `Meteor+`, …).
- **Full combat system** — HP, Block, Energy, draw / discard / exhaust piles,
  visible enemy intents, and status effects: Poison, Burn, Vulnerable, Weak,
  Strength, Plating, Thorns, plus revive effects.
- **13 enemy types, 3 elites, 3 bosses** with distinct behaviours (fortifying,
  hexing, growing stronger, multi-hit, gold-stealing) and per-act scaling.
- **12 relics** and **6 potions** that bend the rules of a run.
- **Branching map** across 3 acts (8 rows each) with guaranteed shop/rest,
  5 story events with real trade-offs, and a shop with card removal.
- **Seeded runs** — daily seed, custom seeds, and random seeds; fully
  deterministic from the seed string.
- **Persistent progress** via `localStorage`: best floor, total wins, runs
  played, and an "Ember Knight" unlock after your first victory.
- **Polished UI** — animated cards, floating damage numbers, HP bars, combat
  log, responsive layout for 16:9 and vertical screens, keyboard play, and
  tiny WebAudio sound effects (mutable, no audio files needed).

## Running locally

Just open the game file:

```
game/index.html
```

Or serve the folder with the included tiny static server (Deno):

```
deno run --allow-read --allow-net main.ts
# then open http://localhost:8000
```

Any static file server works too, e.g. `python3 -m http.server`.

## Project layout

```
game/index.html   the complete game (HTML + CSS + JS, one file)
main.ts           tiny static server that serves game/index.html
README.md         this file
LICENSE           MIT license
```

## License

MIT — see [LICENSE](LICENSE).
