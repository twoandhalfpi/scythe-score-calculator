# <img src="icons/logo.svg" width="32" height="32" alt=""> Scythe Score Calculator

**Open it:** https://twoandhalfpi.github.io/scythe-score-calculator/

Shows every player's end-game score in Scythe, now and after a move you're considering, and who would be on top. Fill it in from a Scythe: Digital Edition or Board Game Arena (BGA) screenshot, or type the numbers.

Part of [Calculus](https://discord.com/oauth2/authorize?client_id=1575264801603584020), a Scythe bot for Discord (that link adds it to a server or to your own account). An unofficial fan tool, not made by or connected with Stonemaier Games, the Digital Edition's makers or Board Game Arena.

**Short on time?** The [quick guide](GUIDE.md) has the basics on one screen.

## Use it on your computer

1. Download it: on GitHub, **Code → Download ZIP** and unzip it, or `git clone https://github.com/twoandhalfpi/scythe-score-calculator`.
2. In that folder, run `python3 -m http.server 8000` and open http://localhost:8000/.

Served this way, it needs no internet at all: the screenshot reader and its OCR fallback (`ocr/`, `eng.traineddata.gz`) are in the folder. Opening `index.html` straight from the folder also works offline, except the OCR fallback: a browser won't start it from local files, so it is loaded from jsDelivr and needs internet. The page's own reader, which reads most screenshots, works either way.

## Using it

1. Pick the number of players, or drop, paste (Ctrl+V / ⌘V) or upload a **Score Preview** screenshot (the podium button: DE's Score tab, or Steam's Score Preview; on BGA, its Score preview table). Lowering the player count drops columns with no faction first (from the right, the first column included), and only then ones with a faction, from the right; a filled first column (yours) always stays.
2. You're the first column. If you're another row, pick your faction in **I am**. Typing by hand, pick each column's faction at its top first (its boxes appear once you do); it takes the faction's colour (click its name to change it). Once you pick a faction or type a number before any screenshot, the game is typed by hand: screenshots are off until **New game**, so one can't overwrite it.
3. Type a move in the **move** boxes (+1 territory, −1 tier…). **Final** updates as you type.
4. **Make move** keeps it, **Clear move** drops it, **Undo** steps back.
   To plan more than one turn, set **Turns** to 2 or 3: each column gets a box per turn (1st, 2nd, 3rd), played one after another, and Final shows the score after all of them. **Make move** plays the 1st and moves the others up. A 6th star ends the game: the turns after it are greyed out, and if a player already has 6 stars now, every move box and **Make move** are off, so Final is the score as it stands.
   **Move a b c**, beside Turns, sets different moves side by side. Each letter switches its move on and off, in any mix (a + b, b + c, all three…), as long as one stays open. A move you open for the first time is a copy of the first open move: change what differs (the 1st turn, a later one, or both) and compare **Final** for each: one Final row, with each move's Final under its own boxes. Closing a move (its letter, or the **×** that shows when you hover over its name) keeps its numbers aside: open it again and it comes back as you left it, and the other moves keep their letters. **Make move** plays the first open move's 1st turn; the others start again as copies of its new plan, and moves you'd closed are dropped, since they were from before. **Clear move** empties every move, closed ones included.
   **New game** keeps this setup (the player count, Moves and the open series), so you don't set it up again; a screenshot keeps Moves and the series and sets the player count itself.
5. Later screenshots count as the same game until you press **New game**: they must have the same factions and come from the same place as the first (Steam, the DE App or BGA), and the columns keep their places. After a screenshot, the player count and its factions are fixed until **New game**.

Bid is typed by hand (only BGA's Score preview shows it, in a game with bids: there it's read too), and set once at the start of the game, so it has no move boxes. The **Bid** key at the top (the gavel, beside **ƒ**) switches the row: pressed down while it's on; press it to hide the row for a game without bids (more room for bigger text). Bids already typed come back when you turn it on again, and the choice is remembered in this browser. A guess of your own (+5 for something the table doesn't count) goes in **Build your calculator** (the **ƒ** button). Each load starts on a clean page (no player count chosen); the page keeps your last table in this browser (localStorage, never sent anywhere) and offers to **Resume** it. **New game** forgets the table but keeps the setup. The **ⓘ** and GitHub buttons at the top show a panel while you hover them, or on a tap on a phone: the quick guide, and links to the source, this README, the quick guide, the test screenshots and how to run it on your computer (a click goes to GitHub), and the Windows, Mac and Linux dropdowns under the table show how to take a screenshot to the clipboard. The two **A** keys at the top switch between normal and larger text, for a table of 2–3 players on a big screen.

## Reading the table

- **Final** shows the leader's lead in its corner: **+5** is 5 ahead of the next player; **=** means two or more are level for the lead. Your own column (the first) shows how far you are behind the player just above you: **−3** is 3 behind them. Each plan (move a, move b, move c) is ranked on its own. The top Final in a row takes the faction's colour, and ▲ or ▼ marks a tier change.
- **Score** is always the game's own score, so you can check it against the game (and see that the screenshot was read right). With a formula of your own (**Standard +** with an addition, or **Own formula**), an **ƒ+** row under it shows how far your formula moves each player from that score now (say **−12** with `floor(coins/2)` and 23 coins), and beside it what the planned move changes. **Final** is the total: Score + ƒ+ after the move.

## Build your calculator

The **ƒ** button at the top (beside ⓘ) opens **Build your calculator** under the controls. It swaps in your own scoring for tournament rules, house rules or a guess. The dropdown beside the box says what you type:

- **Standard +** (the start): only what you add to the game's score. `cc` counts each combat card as a point, `3*wins` each combat win as 3, `2*lakes` adds a row of your own, `-terr` takes a point per territory off.
- **Own formula**: the whole score, for rules that change the game's own parts. The game's formula is `stars*S + terr*H + floor(res/2)*R + coins + bonus - bid`.

Switching keeps the score the same: Standard + `cc` becomes `stars*S + … + cc`, and back.

Every extra word the formula uses gets a row in the table, with now and move boxes like the rest: a Stats screenshot fills the ones it shows, the rest you type. Score, Final and ƒ+ all follow it, and **Standard** puts the game's formula back (and takes the extra rows away). A formula with a mistake says what's wrong, and the game's own formula counts meanwhile. Screenshot totals are always checked against the game's own formula. **ƒ** keeps changing colour while a formula of your own is in use, even with the panel shut.

A few to start from:

| Rule | Dropdown | Formula |
|---|---|---|
| $1 per combat card | Standard + | `cc` |
| $3 per combat win | Standard + | `3*wins` |
| −$1 per territory | Standard + | `-terr` |
| $2 per tunnel, $3 per mine (typed) | Standard + | `2*tunnels + 3*mines` |
| $1 per power left and spent in combat | Standard + | `power + spent` |
| Resources count $1 each, up to 16 | Own formula | `stars*S + terr*H + coins + bonus - bid + min(res, 16)` |
| Coins count half | Own formula | `stars*S + terr*H + floor(res/2)*R + floor(coins/2) + bonus - bid` |

### Words a formula accepts

Capital letters don't matter.

| Word | Also accepted | Means |
|---|---|---|
| `stars` | `star` | stars |
| `terr` | `territory`, `territories`, `hex`, `hexes` | territories |
| `res` | `resources` | resources |
| `coins` | `coin` | coins |
| `bonus` | | structure bonus |
| `bid` | | the bid (0 when the Bid key is off) |
| `tier` | | popularity tier: 1, 2 or 3 |
| `S`, `H`, `R` | | the tier's points per star, per territory and per pair of resources |

These add a row, which a Stats screenshot fills (Steam, the DE App and the BGA player boards; BGA's boards show only popularity, power, combat cards and the four resources):

| Word | Also accepted | Means |
|---|---|---|
| `pop` | `popularity` | popularity (a Score Preview that shows it fills it too) |
| `power` | | power |
| `cc` | `cards`, `combatcards` | combat cards |
| `wins` | `combatwins` | combat wins |
| `upgrades` | `upgrade` | upgrades |
| `mechs` | `mech` | mechs |
| `structures` | `structure`, `buildings`, `building` | structures |
| `recruits` | `recruit` | recruits |
| `workers` | `worker` | workers |
| `objectives` | `objective`, `obj` | objectives |
| `oil`, `metal`, `wood`, `food` | | each resource |

Any other word (letters, digits and `_`, up to 16, starting with a letter) becomes a row you type: `lakes`, `tunnels`, `mines`, `retreats`. A formula can add up to 8 rows. A word misspelt becomes a row too (`coinz`), so check the rows the formula lists under it.

In the **Score formula** these are the player's own numbers: `stars*S + terr*H + floor(res/2)*R + coins + bonus - bid` is the game's formula.

<!-- Scratch is put away for now.
In **Scratch** the same words take a player: `coins(me)`, `terr(2)`, `cc(me)`. A word that isn't a row there is refused with "unknown name". Scratch also has:

- `score(player)` and `final(player)` (`final(player, "b")` for move b);
- players: `me` (or `you`), a faction (`rusviet`), a player's name without spaces, or a column number (`1` is the first column).
-->

The formula accepts:

- numbers;
- `+ - * /` (also `−`, `×`, `÷`) and brackets;
- the comparisons `> < >= <= == !=`, which give 1 if true and 0 if not;
- `floor`, `ceil`, `round`, `min`, `max`, `abs` and `if(a, b, c)`, which gives b when a isn't 0 and c when it is.

Formulas are read by a small reader of the page's own, never run as code (no `eval`), so nothing typed there can do anything but count. They are kept with the table, so Resume, Undo and share links bring them back, with the formula's rows and their numbers.

<!-- What do I need? is put away for now.
## What do I need?

Under the table, **What do I need?** opens two tools:

- **What do I need?** itself finds how many coins, territories, stars, resources, bonus points or tiers (or of a row your formula added) one player needs to finish above, or level with, another (by Final, series A), or says when that row alone can't do it.
- **Scratch** works out your own sums from the table, one a line, live: `final(me) - final(rusviet)`, `coins(2) + 2 * terr(2)`. Players are `me`, a faction or a column number; rows are tier, stars, terr, res, coins, bonus, bid, the formula's own rows, `score` and `final` (`final(me, "b")` for series B). It knows + − × ÷, comparisons, `floor`, `ceil`, `round`, `min`, `max`, `abs` and `if(a, b, c)`.
-->

## Faction colours

In the **ƒ** panel, under Build your calculator, **Faction colours** has two colour boxes for each faction: the first for its key over the column (and the top Final and **I am**), the second for the fill of its now and move boxes. Click one to pick your own colour in your browser's colour chooser; a fill you leave alone follows the key colour. Faction names switch between white and dark text to stay readable. **Strength** starts at 60%, the colours as they are; drag it lower for lighter colours or higher for darker ones, and **Reset** brings back the page's colours. Your choices are kept in this browser only; a share link doesn't carry them.

## Sharing and reporting

**Share link** copies the scores as a table that lines up in a Discord chat (faction, Score, Final per series), with a link that opens this exact table: every number, the moves, the series, Moves and your formulas. If something looks wrong, post that link and say what: whoever opens it sees the same table.

The link holds the whole table itself, packed after `#t=`; nothing is uploaded and there is no server. Player names are left out (they become Player 1, 2…), so it never carries a username. Opening one asks first (**Open** or **Keep mine**), so your own table isn't lost, and every value in it is checked before use, since anyone can edit a link. Discord caps a message at 2000 characters: when the link doesn't fit with the table, the page offers to copy it on its own for a second message.

## Score

```
Score = Stars × S + Territory × H + floor(Resources ÷ 2) × R + Coins + Bonus − Bid
```

| Tier (popularity) | S | H | R |
|---|---|---|---|
| 1 (0–6) | 3 | 2 | 1 |
| 2 (7–12) | 4 | 3 | 2 |
| 3 (13–18) | 5 | 4 | 3 |

Bonus is the structure bonus: the points your buildings earn from the structure bonus tile.

Example, tier 2 with 4 stars, 16 hexes, 13 resources, 31 coins: 16 + 48 + 12 + 31 = **107**.

Score screenshots only show resource points, so resources fill as pairs × 2 (12 for 13). The score is still right, but a move adding 1 resource may not be: type the real count, or paste a Stats screenshot (on BGA, a screenshot of the player boards).

## Stats screens and BGA's player boards

After a Score Preview of the same game, a **Stats** screenshot (the list button) updates tier, coins and the exact resource count, and on DE also stars; it also fills any row your formula adds that the screen shows (combat cards, combat wins, power…). BGA has no Stats screen; there, a screenshot of the **player boards** beside the map (phone or desktop layout) does the same for tier (from popularity), stars, coins and resources (oil, metal, wood and food), and for popularity, power and combat cards when your formula uses them. It can show only some of the boards (a phone screen): only those are updated. Territory and structure bonus aren't on the boards, so they stay from the Score preview. A Stats screen or boards with other factions are refused, and so is any screenshot (Stats or Score) where a player's stars went down, or a Score Preview where a structure bonus went down, since neither ever goes down (structures stay on the board). The page warns when resources fall in other pairs than the Score Preview while tier, stars and coins are unchanged (one of the two was misread). Numbers a screenshot of the same game changed (Stats or Score) are outlined until you edit them; hover one to see the old value.

## Reading screenshots

Everything runs in the browser; screenshots are never uploaded. The page has its own digit reader for DE, Steam and BGA screens: it matches each digit against stored digit shapes (on BGA's player boards, mostly by the holes in each digit) and tells factions apart by their emblem colours, in well under a second. Only if it can't read the whole table does the page fall back to [tesseract.js](https://github.com/naptha/tesseract.js) 5.1.1, which takes several seconds. Its files are in `ocr/`, so served from GitHub Pages or a local server (`python3 -m http.server`) the page needs no internet at all. Opened straight from the file (file://), the built-in reader still works offline, but the fallback loads tesseract.js from jsDelivr, since a browser won't start its worker from local files; so does a browser without WebAssembly SIMD (very old ones). Each row is checked against the game's total. The reader can still make mistakes, so cross-check the numbers.

### When a screenshot isn't read

Tried on the samples in `test/` made smaller in the browser, which blurs more than a real screenshot taken at that size:

- **Steam Stats** reads in full from 1100 to 3024 px wide (the sample is 3024 px). Two real 2000 px Stats screens read in full, at their size and made 1366 px wide; made 1600 px wide, some of their rows weren't read and the page asks for a bigger screenshot. Steam draws gold stars beside some numbers: those are left out.
- **Steam Score Preview**, with or without Details, is read without the OCR at full size: the samples (3024 px) and four real 2000 px screenshots. Made smaller, the samples are read at some widths and go to the OCR at others (it's slower, about 5–10 s).
- **DE Stats** reads at 80% of the sample (1664 px) but not at 65%: rows are lost, and the page says its factions couldn't be told apart.
- **BGA's player boards**: at 80% of the sample (599 px) one of the four boards isn't read and is left as it was, with no message (the page updates only the boards it reads, since a phone screen may show just some). At 65% and below none are read; in a BGA game the page then asks for the boards larger.
- **A Stats screen before any Score Preview** is refused before the OCR, unless it's too small to be seen as a table at all (a 2000 px Steam screenshot made 1100 px wide still goes to the OCR first).
- **Not checked on real screenshots**: screenshots smaller than 2000 px taken at that size.

A screenshot that isn't read is refused or left as it was: on the samples, no number was ever filled in wrong at any size tried.

## Testing

The test screenshots show the games' own screens, so they aren't in this repository: only their expected values (`test/*.expect.json`) and the test page are. With the screenshots in `test/`, run `python3 -m http.server 8000` in this folder and open http://localhost:8000/test/. `?test=name` reads `test/name.png` and checks it against `test/name.expect.json`; `?load=name` fills the table from `test/name.json`.

By hand: drop `test/de-score-r18-4p.png`, then `test/de-stats-r19.png` (Polania's resources go from 6 to 7). For Steam: `test/steam-preview-r9-details.png`, then `test/steam-stats-r12.png`. Two real Steam games (2000 px, player names painted out): `test/steam-preview-r24-details.png`, `test/steam-preview-r24.png`, then `test/steam-stats-r24.png`; and `test/steam-preview-r15.png`, `test/steam-preview-r15-details.png`, then `test/steam-stats-r15.png`.

`test/steam-stats-r12.png` is 3024 px wide. Steam's Stats digits were also cut from copies of it made smaller (1280–2400 px), since smaller screens blur them; a row with a digit that matches no shape, or a mark beside a number that wasn't read, isn't used, and such rows are read again from copies 1.5 and 2 times the size. Made smaller in the browser, it reads in full from 1100 to 3024 px wide. Its 8 and 9 aren't in the sample: the small 9 is a small 6 turned round and the small 8 is the large 8 made smaller. The 8 read right on two real 2000 px Stats screens; the 9 hasn't been checked on a real one.

`test/bga-preview-tutorial.png` is a BGA Score preview from the tutorial, cropped to the table (no player names). It only has the digits 0, 1, 2, 4, 5 and 8; the reader's 3, 6, 7 and 9 are drawn from Roboto, BGA's font, and haven't been checked on a real BGA screen yet.

`test/bga-preview-desktop-r4.png` is a BGA Score preview from a real game on a desktop screen (2000 px wide), cropped to the table (no player names). That game had bids, so the table has a red bid column (−8) before the total, and a total can be negative. `test/bga-preview-desktop-r11.png` and `-r16.png` are two more such games, in rounds 11 and 16. The reader's regular 0-9, red 0, 1, 2, 8 and 9 and bold 0-7 (the total) are cut from these three; minus signs aren't read, so the bid and the total's sign come from each row's sum. Since each row is checked against its total, a digit close to two shapes is still taken (as on Steam's Score Preview).

`test/bga-boards-r5.png` is BGA's player boards from a phone, cropped to the boards, with names, avatars, flags and ratings painted over. The board reader was built on it: 2, 3 and 7 are cut from it, 5 from its smaller score line, and 0, 4, 6, 8 and 9 are told by their holes. It has no two-digit numbers and no 5 or 9 on the boards themselves. `test/bga-boards-desktop-r4.png` is the same game's boards on a desktop screen, painted over the same way: there oil starts the second line, under stars, and the first line ends at combat cards. `test/bga-boards-desktop-r11.png` is the boards of the round 11 game; its coins 4 has a hole too small to find, so a 4 is cut from it for the shape match. `test/bga-boards-desktop-r16.png` (round 16) has two-digit coins (14).

## Files

- `index.html`: the whole page.
- `README.md`: this full guide; `GUIDE.md`: the quick guide.
- `icons/`: the page's logo (`logo.svg`; `logo-32.png` and `../favicon.ico` for browser history and bookmarks; `logo-180.png` for phone home screens; `integral/` and `sigma/` hold the ∫ and Σ versions of these files), faction emblems (drawn for this page, as SVG: one-colour animal silhouettes, with front-on faces on round badges in `badges/`; kept for later, since for now the faction keys show just the faction's name) and drawings of DE's Score tab (podium) and Stats tab (list) buttons.
- `test/`: the test page and each test screenshot's right numbers (`.expect.json`). The screenshots themselves (made-up games with bots only, one BGA tutorial screenshot, a BGA game's Score preview with no player names, BGA's player boards from a phone and a desktop with the names painted over, and two real Steam games with the player names painted out) aren't in the repository, since they show the games' own screens.
- `ocr/`: [tesseract.js](https://github.com/naptha/tesseract.js) 5.1.1 (`tesseract.min.js`, `worker.min.js`) and [tesseract.js-core](https://github.com/naptha/tesseract.js-core) 5.1.1 (`tesseract-core-simd-lstm.wasm.js`), Apache License 2.0 (`LICENSE.md`, `LICENSE-core`; bundled parts' notices in the `.LICENSE.txt` files), unchanged from npm.
- `eng.traineddata.gz`: the English model for tesseract.js, from [tesseract-ocr/tessdata](https://github.com/tesseract-ocr/tessdata) (Apache License 2.0), via `@tesseract.js-data/eng` 1.0.0.
