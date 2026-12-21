# Auditorium

The design system for the daily games on jim0thy.com, taken from Missing Movie Vowels.
Specimen page: https://jim0thy.com/ds/

- `auditorium.css` is the source of truth: tokens, base styles and the shared parts.
- `index.html` is the specimen page. Update it when you add or change a part.

## Using it in a game

1. Copy `auditorium.css` into the game's repo root. Games keep their own copy so a change
   here never breaks a live game by surprise. `npm run sync-style` in a game fetches the
   latest copy from jim0thy.com.
2. Load the fonts and both stylesheets, system first:

   ```html
   <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Courier+Prime:wght@400;700&family=Schibsted+Grotesk:wght@400..700&display=swap" />
   <link rel="stylesheet" href="auditorium.css?v=" />
   <link rel="stylesheet" href="style.css?v=" />
   ```

3. Add `auditorium.css` to the `FILES` list in `scripts/stamp.mjs`, so a new copy busts caches.
4. The game's `style.css` holds only its own screen and wordmark moment. Restyle by
   overriding tokens in `:root`, never by editing the copied `auditorium.css`.

## The rules

1. **Same room.** Film games use the aubergine auditorium. A game about something else may
   swap the room by changing token values (Missing Song Vowels' hi-fi cabinet), never names.
2. **Two voices.** Courier Prime 700 is the puzzle: clues, wordmark, logo, score, anything
   printed on a frame. Schibsted Grotesk explains and controls. No third typeface.
3. **One screen per view.** The silver `.screen` holds the puzzle. If the puzzle stays up at
   the end, the score goes on a `.scoreline` under it; otherwise on a `.result-screen`.
4. **Progress is the share grid filling in.** `.pips` and `.squares` take `correct`, `near`,
   `wrong`, `skipped`, `current`; their colours match 🟩 🟨 🟥 ⬜ and empty for ⬛.
5. **One moment of motion.** The intro wordmark acts out the game's mechanic once. After
   that, things only move because the player did something. Respect reduced motion.
6. **One velvet button per view.** Everything else is `.btn.quiet` or text.
7. **Plain words, sentence case.** No all-caps labels outside the screen voice. Shared
   phrases: "Start today's …", "Guess", "Skip", "Share result", "Copied to clipboard",
   "Next … in 3h 12m", "Preview: …", and the TMDB credit line.

## Parts

| Class | What it is |
| --- | --- |
| `.app` | The 560px column |
| `.top`, `.logo`, `.puzzle-label` | Header: game name in the screen voice, puzzle number |
| `.intro`, `.wordmark .word`, `.intro-title`, `.intro-text`, `.small-print` | Intro screen |
| `.notice` | A preview or outage note |
| `.screen`, `.caption` | The silver screen and the line under it |
| `.play-status`, `.total` | Progress left, clock or count right |
| `.pips`, `.squares` | Progress and result grids |
| `.btn.primary`, `.btn.quiet`, `.btn.wide` | Buttons |
| `.guess`, `.guess.inline`, `.guess-actions`, `.field`, `.suggest` | Guess box, autocomplete |
| `.feedback` (`.good`, `.near`, `.bad`) | One line answering the last move |
| `.hints`, `.hint`, `.hint.open` | Clues given away as you go |
| `.result-screen`, `.score`, `.verdict`, `.scoreline`, `.stats` | Scores |
| `.result-list`, `.review`, `.outcome`, `.dot`, `.film`, `.title`, `.year`, `.detail`, `.time` | Film rows |
| `.poster-thumb` | A 2:3 poster |
| `.share-msg`, `.list-title`, `.list-note`, `.next`, `.credit` | Results footer |

## Each game's own part

| Game | Its screen | Its wordmark moment |
| --- | --- | --- |
| Missing Movie Vowels | CinemaScope screen with the vowelless title | The vowels empty out |
| Poster Reveal | 2:3 screen with a silver mat; the poster sharpens per miss | The name comes into focus |
| Release Order | A film strip of silver frames | None: the game opens on the strip |
| Co-Star Chain | A tall screen with the actors and the films that join them | A link is drawn between the two words |
