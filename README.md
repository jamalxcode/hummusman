# Khubz Chase — مطاردة الخبز

A Lebanese maze-chase game for the browser. Roll your Lebanese bread through the souk, munch the olives, grab a falafel to scare the hummus bowls, and snack on manakish, kibbeh and baklava along the way. Get caught by the hummus and you're a sandwich.

The game is one file, `index.html`, plus three sound clips in `audio/`. There's no build step and there are no dependencies. It uses plain HTML, CSS and canvas JavaScript. The music, police siren and chewing come from the clips, and the other sound effects are synthesised with Web Audio.

## Play

Serve the folder (the music and recorded sounds only load over HTTP; opened straight from disk, the game falls back to synthesised sounds):

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

The live version is at https://hummusman.sala.company. Every push to `main` deploys it through GitHub Pages (`.github/workflows/pages.yml`).

| Action | Keyboard | Touch |
|---|---|---|
| Steer | Arrow keys or WASD | Swipe anywhere on the page, or the on-screen pad |
| Start / restart | Enter or Space | "Yalla, start" button |
| Pause | P | Pause button |
| Mute | M | Speaker button |

The game pauses on its own when you switch tabs.

## How it plays

- **Olives** are worth 10 points. Eat every olive and all 4 falafel to clear the table and move to the next.
- **Three mazes** take turns, changing every 2 tables: Hamra Street, Byblos Souk and The Cedars.
- **Falafel** (4 per table) are worth 50 points and scare the bowls for a few seconds. Dip scared bowls for 200, 400, 800 and then 1,600 points.
- **Bonus food** appears under the hummus house after you've eaten 60 and then 130 olives and falafel. Each table has its own treat, from manakish (100 points) to knafeh (2,000, rising to 3,000 from table 8).
- **Extra Lebanese bread** at 10,000 points. You start with 3.
- **The hummus bowls** each hunt differently:
  - **Classic** chases you directly, and speeds up near the end of a table.
  - **Beetroot** aims 4 cells ahead of you.
  - **Avocado** flanks you, working from where Classic is.
  - **Harra** chases you until it gets close, then backs off to its corner.

  All four take short "scatter" breaks to their corners.

Every rule and number is listed in [docs/GAME-RULES.md](docs/GAME-RULES.md).

## Files

| Path | What it is |
|---|---|
| `index.html` | The game: page, styles, maze, logic, drawing, sound |
| `audio/levantine-evening.mp3` | Background music |
| `audio/police-siren.mp3` | Siren that plays while the hummus is chasing you |
| `audio/chewing.mp3` | Chewing for olives |
| `docs/GAME-RULES.md` | Every gameplay rule and tuning number, kept in sync with the code |
| `CLAUDE.md` | Notes for AI coding sessions working on this repo |

## Saved in the browser

The game keeps two `localStorage` keys. Both are optional, and the game works without them, for example in a private window.

- `khubz-best`: the best score
- `khubz-muted`: `1` when sound is off

## Analytics

The page includes the shared sala.company GoatCounter snippet (endpoint `https://salacompany.goatcounter.com/count`). It doesn't run on localhost.
