# CLAUDE.md

Khubz Chase is a Lebanese maze-chase game in the style of Pac-Man, live at https://hummusman.sala.company.

## Layout

- `index.html` holds the whole game: page, CSS, mazes, game logic, canvas drawing and Web Audio sound. There's no build step and there are no dependencies.
- `docs/GAME-RULES.md` lists every gameplay rule and tuning number. Change it whenever you change a rule or number in the code.
- `README.md` covers how to play and run the game.

## Wording

- The player is **Lebanese bread**. Never call it "pita" in anything a player sees, and use "Lebanese bread" in docs too. "Bread" alone is fine where space is short, such as the "Breads" lives label.
- The enemies are hummus bowls: Classic, Beetroot, Avocado and Harra. Levels are called "tables".

## Rules of thumb

- Every maze keeps rows 6–12 (tunnel, hummus house, food spot) and the start cell (9,15) the same, because the code uses those positions directly. Check a new maze for dead ends, 2 × 2 open squares and reachability before adding it.
- Sounds are synthesised in the `Sound` module. Don't add audio files.
- Keep the GoatCounter snippet at the end of `index.html` exactly as it is. It's shared by all *.sala.company sites, and the endpoint is `https://salacompany.goatcounter.com/count`.
- `localStorage` keys are `khubz-best` and `khubz-muted`. Wrap every access in try/catch.
- Check the page in Chromium with Playwright: no console errors, the layout works at phone width, and touch swipes steer.

## Deploy

Pushing to `main` deploys the repo root to GitHub Pages through `.github/workflows/pages.yml`. The custom domain is in `CNAME`.
