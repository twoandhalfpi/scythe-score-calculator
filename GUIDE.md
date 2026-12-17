# <img src="icons/logo.svg" width="32" height="32" alt=""> Scythe Score Calculator: quick guide

**Open it:** https://twoandhalfpi.github.io/scythe-score-calculator/

Every player's Scythe score now and after a planned move, with the leader's lead. Fill it from a screenshot (Digital Edition on Steam or Play Store, or Board Game Arena) or by hand.

Part of [Calculus](https://discord.com/oauth2/authorize?client_id=1575264801603584020), a Scythe bot for Discord. An unofficial fan tool, not connected with Stonemaier Games, the Digital Edition's makers or Board Game Arena.

**Want every detail?** The [README](README.md) covers every button, formula words, share links, screenshot reading, tests and files.

## Using it

- **Fill in:** paste (Ctrl+V / ⌘V), drop or upload a **Score Preview** screenshot (Digital Edition or BGA), or pick each column's faction and type.
- **Stats:** a Stats screenshot of the same game updates tier, coins and resources (DE: stars too). On BGA, a screenshot of the player boards does.
- **Same game** until **New game**: same factions, columns stay put, stars and structure bonus never go down.
- **now / move:** the numbers now, and what a move changes (+1, −1). **Final** is the score after it, with the leader's lead over the next player, and how far you are behind the player just above you.
- **Turns 2–3:** turns played in order, Final after all. A 6th star ends the game: later turns don't count, and if someone has 6 now, every move is off. **Make move** plays the 1st.
- **Move a b c** (beside Turns): **b** and **c** each switch on and off, different moves beside the first (**move a**), each with its own Final in the same row, under its own boxes. The **×** on a move's name closes it. While b or c is on, **a** closes move a and the next one becomes move a; on its own, **Clear move** empties it. **Make move** plays move a.
- **Bid:** typed once, taken off the score. The **Bid** key at the top (the gavel, beside ƒ) hides it.
- **ƒ Build your calculator** (top of the page): your own scoring. **Standard +** adds to the game's score (`cc` for combat cards, `2*lakes` for a row you type); **Own formula** replaces it. Score stays the game's own score (to check against the game); an **ƒ+** row under it shows how far your formula moves it, and Final is the total. The ƒ key keeps changing colour while it is in use.
<!-- - **What do I need?** (under the table): what a player needs to pass another, and Scratch sums. -->
- **Faction colours** (in the ƒ panel): pick your own key colour and box fill for any faction, and how strong the colours are. **Reset** brings back the page's colours.
- **Resume:** your last table is kept in this browser only.

## Use it on your computer

1. On GitHub, **Code → Download ZIP**, and unzip it.
2. In that folder, run `python3 -m http.server 8000` and open http://localhost:8000/.

It then works with no internet.

## Score

```
Score = Stars × S + Hexes × H + ⌊Resources ÷ 2⌋ × R + Coins + Bonus − Bid
```

| Tier (popularity) | S | H | R |
|---|---|---|---|
| 1 (0–6) | 3 | 2 | 1 |
| 2 (7–12) | 4 | 3 | 2 |
| 3 (13–18) | 5 | 4 | 3 |

A factory counts as 3 hexes. Bonus is the structure bonus tile's points.

## Privacy

Runs only in your browser: no server, no uploads. The last table is kept in this browser. Screenshot reading can err: check the numbers.
