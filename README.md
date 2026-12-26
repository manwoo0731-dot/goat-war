# GOAT WAR — Who Is The GOAT?

**Live:** https://manwoo0731-dot.github.io/goat-war/

$1 = 1 territory. 250+ artists start in one live arena — a stadium LED scoreboard where every tap
adds territory to an artist and pushes the ranking in real time.

## What's here

- `index.html` — the whole app (single static file, no build step).
- `og-image.png` — 1200×630 share card for X / KakaoTalk link previews.

## Features

- **Stadium LED arena** — squarified treemap of the current top 32, live battle log, TOP 100 board,
  `SHOW ALL`, `KR/EN` toggle, `SHARE CARD` (9:16 PNG export), sound on/off, reset modal.
- **Live worldwide search** — type 2+ characters (350 ms debounce):
  1. the local 250+ roster is filtered instantly;
  2. at the same time the free public **iTunes Search API**
     (`entity=musicArtist`, `limit=15`) is queried for artists anywhere in the world;
     if iTunes fails or returns nothing new, **MusicBrainz** (`/ws/2/artist/`) is used as a fallback.
  3. New artists appear with a **LIVE API** badge; tapping one adds them to the arena at **$1**
     with a color generated from the artist name (golden-angle hue + lightness corrected to a
     ≥ 4.5:1 text contrast).
  4. If live search is unavailable, the one-tap `+ Add "…" for $1` button still works.
- **Text only, legally safe** — only `artistName` + `primaryGenreName` (iTunes) and `name` + `tags`
  (MusicBrainz) are read. No artwork URLs, photos, official logos or real payments are ever used.

## Demo mode — what is not connected yet

- **No real payments.** The footer says `DEMO MODE · Real payments coming soon · No photos/logos used`.
- **No shared central database.** This GitHub Pages version is static: every dollar and custom
  artist is saved in the browser's `localStorage` (per device, per browser). A shared real-time
  global arena is planned via **Supabase / Cloudflare Worker**.
- Artist names are plain text on color blocks; no photos, no official logos.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8080
```
