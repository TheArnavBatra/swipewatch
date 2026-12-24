# Swipewatch

Swipe through movies on your streaming services until something sticks, or describe your mood and get AI picks.

### [▶ Try it live](https://swipewatch-six.vercel.app)

No account needed. It works best on a phone and can be added to the home screen.

## Demo

<img src="docs/demo.gif" width="300" alt="Swiping movie cards left and right, opening a movie's details, then the shortlist">

## Screenshots

| Swipe | Details | Describe your mood | Shortlist |
|---|---|---|---|
| <img src="docs/screenshots/deck.png" width="200" alt="A movie card with keep, skip, seen it and never buttons"> | <img src="docs/screenshots/details.png" width="200" alt="Movie details with ratings, genre and plot"> | <img src="docs/screenshots/mood.png" width="200" alt="A box asking how you feel, with example moods"> | <img src="docs/screenshots/library.png" width="200" alt="The library with saved movies"> |

## Features

- Swipe right to keep a movie, left to skip it; mark it as seen or never show it again
- **Mood picks:** write something like "tired, want something light" and get a short list from your services, with a reason for each movie
- Learns your taste as you swipe, and still mixes in surprises
- "Pick one for me" when the shortlist is too long
- Ratings, cast and plot for every movie, light and dark mode, installable as an app

## How it works

React and Vite in the browser, small Vercel functions on the server, and no database: your library and taste stay in your browser. Movie data comes from TMDB, and Gemini reads the mood.

```mermaid
flowchart LR
    A["You describe<br>a mood"] --> B["Gemini turns it<br>into filters"]
    B --> C["TMDB finds<br>real movies"]
    C --> D["Taste model<br>sorts them"]
    D --> E["Gemini picks,<br>with reasons"]
```

Gemini never supplies the movies. It can only choose from titles TMDB returned, so it can't recommend a movie that doesn't exist or isn't on your services.

## Hard problems

- **AI answers can't be trusted.** Everything Gemini returns is treated as untrusted text. The server keeps only known fields, strips markup, and drops any movie the app didn't offer ([clean.js](server/clean.js)).
- **Some moods have few matches.** Loosening a search quietly would show movies that aren't what you asked for. Exact matches come first; looser ones stay in a separate "closest matches" list that says what each one misses, such as "Before 2020" ([moodPool.js](src/lib/moodPool.js)).
- **Learning taste from a handful of swipes.** A small logistic regression, written from scratch, runs in the browser and updates on every swipe. After five signals it starts ranking the deck, and every fifth card is random so it doesn't get stuck on one kind of movie ([taste.js](src/lib/taste.js)).
- **Public app, private keys.** Keys stay on the server. The proxy allows only the calls the app makes, refuses requests from other sites, and limits each visitor. The build stops if a key would end up in the browser ([guard.js](server/guard.js), [tmdb.js](server/tmdb.js)).

## Run it locally

```bash
npm install
npm run dev   # sample titles, no keys needed
npm test      # 32 tests, no keys needed
```

To use real movie data and AI picks, add your own free keys: see [Setup and deployment](docs/setup.md).

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB. Titles, posters and ratings come from [TMDB](https://www.themoviedb.org). Streaming availability data is provided by [JustWatch](https://www.justwatch.com).

Built by [Arnav Batra](https://arnavbatra.com).
