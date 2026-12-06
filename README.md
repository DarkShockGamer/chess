# Checkmate

**Checkmate** is the name of the site, with its own logo (a toppled king with a mate symbol, and the wordmark) in the header and as the browser tab icon.

Play chess against bots from about 150 to 1600 Elo, right in your browser. Dark theme, no build step, no backend. The whole site is a single `index.html`.

## Features

- **Learn mode (coach):** a step-by-step course that starts with how the pieces move and builds up through captures, checkmate in one, opening principles, forks, pins and skewers, mate in two and endgame skills, then advanced lessons on discovered attacks, sacrifices to force mate and quiet killer moves. Each lesson has interactive puzzles with hints and explanations, your progress is saved, and lessons unlock in order. Checkmate and win-material puzzles are checked by the rules of chess rather than one fixed answer, so every valid solution is accepted
- **11 bots** with different skill levels and personalities (see below)
- **Opening book:** bots from 450 up play real, common openings (Ruy Lopez, Italian, Sicilian, French, Caro-Kann, Queen's Gambit, Nimzo-Indian, King's Indian, London and more) before thinking on their own
- **Click or drag** pieces to move (castle by moving the king two squares, or by clicking or dropping the king on your rook), with legal-move hints, last-move and check highlights, and smooth move animations
- **Board scales up on large screens** to fill the window height, with a wider sidebar on big monitors
- **Pre-game setup:** pick a bot, choose White, Black or Random with the icon buttons, open **Options** for the time control and extra settings, then press **Play**. The setup panel disappears once the game begins
- **Clocks:** no timer, or Bullet (1, 1 | 1, 2 | 1), Blitz (3 | 2, 5, 5 | 5) and Rapid (10, 15 | 10, 30, 10 | 5, 20, 60)
- **Options:** switch sound, legal-move hints, opening names, the hint button and takebacks on or off
- **Captured pieces and material count** for each player, with a +N badge for whoever is ahead
- **Promotion picker**, **hint** button, **undo**, **resign** and **flip board**
- **Right-click drawing:** drag to draw arrows (knight moves bend into an L-shape) and right-click a square to mark it red
- **Game review:** after a game, press **Review game** to analyze it. Every move is rated Best, Good, Inaccuracy, Mistake or Blunder, with an explanation, a better-move arrow, accuracy scores for both sides and an evaluation graph
- **Move list navigation** with the on-screen buttons or the arrow keys
- **Copy PGN** to paste the game into other chess tools
- **Settings (gear icon, top right):** choose the piece style (Classic, Neo, Flat, Letters) and the board style (Classic, Wood, Glass, Marble). Choices are remembered
- **Opening names** shown as you play (Ruy Lopez, Sicilian, London System and more)
- **Draw offers** (the bot accepts when the position is roughly even) and a **resign confirmation** so you can't resign by accident
- **Saves your settings and your game in progress**, so a refresh doesn't lose anything
- **Sound effects** with an on/off toggle

## The bots

| Bot | Estimated Elo |
| --- | --- |
| Bean | 150 |
| Pip | 300 |
| Dot | 450 |
| Juno | 600 |
| Finn | 700 |
| Milo | 900 |
| Lena | 1000 |
| Ada | 1200 |
| Rex | 1300 |
| Vera | 1450 |
| Orion | 1600 |

The ratings are **estimates**, not calibrated against real rated players. Weaker bots search only a move or two ahead and make deliberate mistakes. Stronger bots search deeper with fewer random errors. The strongest bot is capped around 1600 because a browser can only search so many moves deep.

## Controls

| Action | How |
| --- | --- |
| Move a piece | Click it, then click a highlighted square, or drag it |
| Draw an arrow | Right-click and drag between two squares |
| Mark a square | Right-click it (again to remove) |
| Clear arrows and marks | Left-click the board or make a move |
| Step through moves | `←` `→` keys, `↑` `↓` for first and last, or the ⏮ ◀ ▶ ⏭ buttons |

## Host it on GitHub Pages

1. Create a GitHub repository and upload `index.html` (and this README) to the root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**, pick your main branch and the `/ (root)` folder, then save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

You can also open `index.html` directly in a browser to play locally, as long as you are online (see below).

## How it works

- Move rules and game state come from [chess.js](https://github.com/jhlywa/chess.js) 0.10.3, loaded from cdnjs.
- The bots use a small search engine written for this project: minimax with alpha-beta pruning, iterative deepening, and a capture-only search to settle piece trades. Its evaluation scores material, piece placement, development, castling, pawn structure, open files and endgame king activity. Bot level changes how deep it searches, how much randomness it adds and how long it follows the opening book.
- Game review replays the game with the same engine, compares each move you played with the engine's best move at the same depth, and turns the difference into a rating.
- The page uses the Manrope font from Google Fonts, with a system-font fallback.

## Limitations

- The engine looks only a few moves ahead. Game review is best at spotting tactics such as hanging pieces and missed captures, and can miss long-term plans.
- Draws are detected automatically (stalemate, repetition, 50-move rule, insufficient material). The bot accepts a draw offer only after move 10 and when it is not clearly better.
- An internet connection is needed on first load to fetch chess.js and the font.
- Settings and your game in progress are saved in your browser's local storage, so they are per browser and device.
- While a bot is thinking the page is briefly busy, so you can't draw arrows during its longest searches.
