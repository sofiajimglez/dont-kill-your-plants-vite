# Don't kill your plants

Browser card game in plain JavaScript (ES modules, classes, no framework), bundled with Vite. The player keeps a plant alive for 20 rounds across four seasons. The game texts are in English.

## Commands

- `npm ci`: install dependencies (Node 18, 20, or 22 and later)
- `npm run dev`: dev server at http://localhost:5173
- `npm run build`: production build in `dist/`
- `npm run preview`: serve the build at http://localhost:4173

There are no tests, linter or typecheck. To verify a change, run the build and play the game in the browser.

## Structure

- `index.html` and `main.js`: home page and game screen, both in the same page.
- `src/js/index.js`: Start button and music.
- `src/js/game.js`: rounds, card hand, stats UI, and win or lose conditions.
- `src/js/plant.js`: the four stats (sunlight, water, space, health) and the growth image.
- `src/js/season.js`: effect of each season on the stats, changing every five rounds.
- `src/js/random-events.js`: events with a 15% chance per round.
- `src/js/cards/`: one class per card, extending `Card` in `card.js`. `src/js/deck.js` sets how many copies of each go in the deck.
- `public/`: images, audio, and the "How to play" and "Gallery" pages, which Vite copies without processing.

## Gotchas

- `style.css` (game) and `public/styles.css` (the other two pages) are near-identical copies. Apply shared style changes to both, and run `diff style.css public/styles.css` first to see the intended differences.
- Images are referenced as `../images/...` and live in `public/images/`. The build warns that they "didn't resolve at build time": this is expected, they load at runtime.
- Stats go from 0 to 10 and the plant dies when any reaches 0. Each card, season and event caps its own values at 10.
- Used and discarded cards do not go back to the deck. It has 25 cards and a full game draws up to 23, so keep at least 23 if you change `deck.js` or `maxRounds`.
- After winning or losing, the page reloads itself after 8 seconds.
- A new card needs its class, its entry in `deck.js`, its image in `public/images/`, its `*-bg` rule in both stylesheets, and its description in `public/how-to-play.html`.

## Deployment

The Netlify project (dont-kill-your-plants.netlify.app) has been disabled since 2026-12-30. Before enabling it again, check that it uses a supported Node version.
