# Ember & Tide

A pocket card duel against the Tidekeeper. One HTML file, no dependencies, works fully offline.

## Play

Open `index.html` in any browser. That's it.

## Rules

- Both duelists start at 30 HP with a 25-card deck and a 4-card opening hand.
- Each turn: energy refills (3 in round 1, +1 per round, cap 8), draw 2, play any cards you can afford.
- Shield absorbs damage first and halves (rounded down) at the start of your next turn.
- **The tide:** every 3 rounds the tide turns. On Ember rounds your attack cards deal +2; on Tide rounds the Tidekeeper's do. The banner always shows whose tide it is.
- Hand limit 7. When your deck empties, your discard reshuffles — at a cost of 2 HP.
- Reduce the Tidekeeper to 0 HP to win.

## Cards

| Card | Cost | Effect |
| --- | --- | --- |
| Ember Strike | 1 | Deal 5 damage |
| Stone Guard | 1 | Gain 7 shield |
| Spark Surge | 0 | Gain 1 energy, draw 1 |
| Mend | 2 | Heal 6 |
| Ember Gambit | 2 | Deal 10, take 3 yourself |
| Tide Mirror | 2 | Deal damage equal to your shield (max 12) |
| Second Wind | 1 | Draw 3 |
| Heart of the Forge | 4 | Deal 9 and gain 9 shield (rare, 1 copy) |

## Design notes

The whole game is the tide clock: burst on your three Ember rounds, turtle through the Tidekeeper's three. Shield decay and the 2-HP reshuffle tax keep games from stalling, so a duel finishes in about five minutes. The AI is deliberately readable — it heals when hurt, guards on your tide, and won't suicide with Ember Gambit — so losing teaches you the clock instead of feeling random.
[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000) [![rank](https://make.fun/badge/best-card-game-20261218-0000/nianjiudev-svg/make-fun-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard) [![reward](https://make.fun/badge/best-card-game-20261218-0000/nianjiudev-svg/make-fun-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

