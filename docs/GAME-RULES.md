# Game rules

Every gameplay rule and tuning number in `index.html`. When you change one in the code, change it here too. Speeds are in cells per second, and times are in seconds. The board is 19 × 21 cells, and each cell is 24 px. In the counts below, "dots" means olives and falafel together, which is how the code counts them.

## Maze

- There are three mazes in `MAZES`. They take turns every 2 tables: tables 1–2, 7–8 and so on use the first, 3–4 the second, 5–6 the third (`mazeFor`). The ticker names the maze when a new table starts.

  | Maze | Olives | Falafel | Dots |
  |---|---|---|---|
  | Hamra Street | 171 | 4 | 175 |
  | Byblos Souk | 165 | 4 | 169 |
  | The Cedars | 164 | 4 | 168 |

- Each maze is stored as its left half, 10 columns wide. Columns 0–8 are mirrored to build the right side, and column 9 is the centre line.
- Rows 6–12 (the tunnel, the hummus house and the food spot) and the start cell are the same in every maze, because the rules below use those positions. A new maze should have no dead ends, no 2 × 2 open squares, and every dot reachable.
- Map characters:

  | Character | Meaning |
  |---|---|
  | `#` | Wall |
  | `X` | Filled side block |
  | `.` | Olive |
  | `o` | Falafel |
  | space | Open floor, no olive |
  | `P` | Bread start |
  | `-` | House door |
  | `G` | House floor |

- Row 9 is the tunnel. Leaving one side brings you in on the other. Everything drawn in the tunnel appears on both edges, and catches work across the gap.
- There are no olives on the first bowl's start cell (9,7) or the food cell (9,11).
- The Lebanese bread starts at (9,15). Classic starts at (9,7), above the door. Beetroot, Avocado and Harra start inside the house at (9,9), (8,9) and (10,9).

## Scoring

| Thing | Points |
|---|---|
| Olive | 10 |
| Falafel | 50 |
| Scared bowl | 200, 400, 800, 1,600 within one falafel |
| Bonus food | see below |

- **Extra Lebanese bread:** one, at 10,000 points (`EXTRA_LIFE_AT`).
- **Best score:** saved in `localStorage` as `khubz-best`.

## Lives and flow

1. You start with 3 Lebanese breads. The scoreboard shows every bread you have, up to 6.
2. **Ready:** "Yalla!" shows for 2.1 s at the start of a game (while the intro tune plays) and 1.6 s after a death or a new table.
3. **Caught:** a 2.4 s death sequence, in which the bread spins and turns into a sandwich, then you lose a life. When you have none left, the game ends.
4. **Table cleared:** the walls flash and "Sahtein!" shows for 2.2 s. Then the table number goes up, the olives come back (in the next maze when it's time for a new one), and everyone returns to their start.

## Player

- **Base speed:** 7.2 × (1 + 0.04 × (table − 1)).
- **Munching slowdown:** × 0.87 for 0.12 s after each olive or falafel. Eating a trail of olives is a little slower than the bowls move at table 1.
- **Falafel boost:** × 1.1 while the bowls are scared.
- **Turns are buffered.** The last direction you pressed is kept until it can be taken.
- **Reversing is instant,** even in the middle of a cell.
- **Cornering:** a turn can be taken up to 0.35 cell early or late (`TURN_WINDOW`). The bread then glides diagonally into the new lane.

## Hummus bowls

- **Base speed:** 6.5 × min(1.35, 1 + 0.07 × (table − 1)).
- **Modifiers:**

  | Situation | Speed |
  |---|---|
  | In the tunnel (row 9, column < 4 or > 14) | base × 0.55 |
  | Scared | 3.9 |
  | Leaving the house | 4 |
  | Eaten (eyes going home) | 15 |

- **Classic boils over:** this is the "Elroy" speed-up from Pac-Man. The threshold is e = min(40, 16 + 4 × (table − 1)) dots left.
  - At e or fewer dots left, Classic moves at × 1.05.
  - At e/2 or fewer, it moves at × 1.1.
  - While boiling over, it chases you even during scatter.
  - It only boils over once Harra has left the house.
  - The ticker announces it once per table.
- **Turns:** bowls only choose a direction at cell centres. They never turn back unless they're forced to or the mode changes. They pick the open direction closest to their target, and when two are equally close they prefer up, then left, then down, then right. Scared bowls pick a random direction.

### Targets

| Bowl | Chase target | Scatter corner |
|---|---|---|
| Classic | The bread's cell | Top right |
| Beetroot | 4 cells ahead of the bread | Top left |
| Avocado | The point 2 cells ahead of the bread, doubled away from Classic | Bottom right |
| Harra | The bread while more than 8 cells away, otherwise its corner | Bottom left |

Bowls leaving the house, or eaten bowls heading home, target (9,7), just above the door.

### Scatter and chase

- The modes run on a timer (`SCHEDULE`): scatter 6, chase 20, scatter 6, chase 20, scatter 5, then chase for the rest of the life.
- The timer pauses while the bowls are scared.
- At each change, every active bowl turns around.
- The schedule restarts after a death and on each new table.

### Leaving the house

- Only one bowl leaves at a time. Beetroot goes first, then Avocado, then Harra.
- A bowl leaves when the dots eaten this life reach its limit:

  | When | Beetroot | Avocado | Harra |
  |---|---|---|---|
  | Table 1 | 0 | 20 | 45 |
  | Table 2 | 0 | 0 | 30 |
  | Table 3 and later | 0 | 0 | 0 |
  | After a death (rest of that table) | 3 | 10 | 22 |

- **Idle rule:** if you eat nothing for 4 s (3 s from table 5), the next bowl leaves anyway.
- An eaten bowl that gets back to the house leaves again straight away.

### Falafel (fright)

- **Length:** max(2.5, 7 − 0.7 × (table − 1)) seconds.
- **Flashing:** scared bowls flash white for the last 2 s.
- **Who gets scared:**
  - Active bowls get scared and turn around.
  - Bowls in the house also look scared, and come out scared if the fright is still going.
  - A bowl you already dipped during this fright comes back normal.
- **Scores:** a new falafel resets the 200/400/800/1,600 sequence.
- **Pause:** the game freezes for 0.45 s after each dip.

### Catching

The bread and a bowl touch when their centres are within 0.62 cell. A scared bowl gets eaten, and an active bowl turns you into a sandwich. Bowls in the house, leaving it, or eaten can't touch you.

## Bonus food

- **When:** a treat appears at (9,11), under the house, when the dots eaten this table reach 60 and again at 130 (`FOOD_DOTS`).
- **How long:** it stays for 9.5 s and blinks for its last 2 s.
- **Collecting:** touch it (within 0.6 cell) to collect it.
- **Which treat:**

  | Table | Treat | Points |
  |---|---|---|
  | 1 | Manakish | 100 |
  | 2 | Kibbeh | 300 |
  | 3 | Ka'ak | 500 |
  | 4 | Baklava | 700 |
  | 5 | Ma'amoul | 1,000 |
  | 6–7 | Knafeh | 2,000 |
  | 8 and later | Knafeh | 3,000 |

- **Table counter:** the bottom wall shows the treats for the current table and up to 6 before it.

## Sound

Sound starts with your first key press, click or touch. Three recorded clips in `audio/` load at that point. Until they've loaded, or if they can't load (for example when `index.html` is opened straight from disk), synthesised sounds play instead.

- **Background music:** "Levantine Evening" (`audio/levantine-evening.mp3`), looping at volume 0.32. It starts when the first table begins (after the intro tune) and keeps playing through deaths and new tables. It pauses with the game, stops at game over, and starts from the beginning in a new game.
- **Police siren** (`audio/police-siren.mp3`): loops at volume 0.25 the whole time you're being chased, over the music. It fades out while the bowls are scared (after a falafel), and it's silent whenever you're not playing: ready, paused, dying, table cleared or game over.
- **Chewing** (`audio/chewing.mp3`): one bite for each olive or falafel, picked at random from the 26 bites in the clip. A new bite starts at most every 0.24 s, so a trail of olives sounds like steady chewing.
- **Intro:** a synthesised tune in the D hijaz scale when a game starts.
- **Scared and eyes loops:** a synthesised wobble while the bowls are scared, and a fast high whine while eaten eyes head home. Without the music clip, a synthesised drone also plays during chase, rising in pitch and speed as dots run out.
- **Events:** a falafel sweep, a dip zap, a food arpeggio, an extra-bread fanfare, a table-cleared run and a falling death tune.
- **Mute:** the M key or the speaker button. The choice is saved as `khubz-muted`.

## Controls

- **Steer:** arrow keys or WASD, a swipe of at least 18 px anywhere on the page (the page doesn't scroll while a table is being played; buttons still tap normally), or the on-screen pad. The pad only shows on touch devices.
- **Pause:** P or the pause button, available while playing. Switching tabs pauses the game automatically.
- **Start:** Enter or Space starts a game from the title or game-over screen.
- **Frame time:** each frame counts as at most 0.05 s, so a slow frame can't make anyone jump through walls.
