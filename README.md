# ARTIST WARS — Who Is The GOAT?

**Live:** https://artistwars.com/ · **GitHub Pages:** https://manwoo0731-dot.github.io/goat-war/

$1 = 1 territory. 250+ artists start at **$0** in one live arena — a stadium LED scoreboard where every tap
adds territory to an artist and pushes the ranking in real time. The first $1 claims #1.

## What's here

- `index.html` — the whole app (single static file, no build step).
- `terms.html` · `privacy.html` · `refund.html` — Creem-review legal pages (Terms of Service, Privacy Policy,
  Refund Policy) with the same dark `#0B0D12` look and a link back to the arena.
- `og-image.png` — 1200×630 share card (ARTIST WARS · $0 start).
- `CNAME` — custom domain `artistwars.com` for GitHub Pages.

## Features

- **$0 start — zero-champion arena** — every artist begins at $0. Until the first $1 the arena shows a
  “NO CHAMPION YET — Tap any artist below to claim #1 with $1!” panel with 12 one-tap claim tiles
  (Michael Jackson · BTS · Taylor Swift · Queen · BLACKPINK · Lim Young-woong · The Beatles · IU · Adele ·
  Elvis Presley · Bruno Mars · Drake). The first $1 switches immediately to the squarified treemap and fills
  100% of the arena; after that territory splits proportionally (e.g. $5 vs $1 → 83.3% / 16.7%).
  In the all-$0 state the board shows `$0`, share `—` and `CLAIM #1` instead of `+$0`.
- **Readable typography** — Inter (700–900, `tabular-nums`) for Latin titles and numbers, Pretendard
  Variable + Noto Sans KR for Korean, Noto Sans JP / SC / Arabic / Devanagari per language, minimum 11px
  labels, 15px bold leaderboard names, bright `#B6BED2` muted text, and **no blurry text-shadows**
  (solid ink or a dark plate on arena blocks instead). Font weights stay at 700 or below for CJK text.
- **8 languages** — EN / KO / ZH / JA / ES / PT / AR / HI via a compact `🌐 EN · English ▾` selector in the
  header. First visit auto-detects from `navigator.language`; `?lang=ko` overrides by URL; Arabic switches
  `<html dir="rtl" lang="ar">` automatically. Korean mode shows a ₩ reference next to the pool
  (≈ 1,400원 per $1) and natural labels (지금까지 모인 총액 · 실시간 역전 · 1위 차지하기).
- **Artist names are never machine-translated** — `<meta name="google" content="notranslate">` plus
  `translate="no"` / `.notranslate` on every artist name. Korean, Japanese and Simplified-Chinese modes show
  a hand-checked roster alias only as a sub-label and use it for local-language search
  (`BTS · 방탄소년단`, `Kenshi Yonezu · 米津玄師`, `Jay Chou · 周杰伦`); `Queen` stays `Queen`
  (`クイーン` / `皇后乐队` are the local media names, never a literal “여왕/女王” translation).
  EN / ES / PT / AR / HI keep the official Latin name.
- **Shared user-text filter** — `validateUserText(raw, mode)` (`'artist'` max 40 chars, `'cheer'` max 60 chars)
  blocks links/domains/e-mail/8+ digit phone numbers and profanity/hate in EN·KO·ZH·JA·ES·PT on every input path:
  the `+ ADD ARTIST` modal, the zero-result one-tap add button, live API results, and stored custom artists.
  Latin-script terms use word boundaries + leet/symbol folding, so `Lil Dicky`, `Cockburn`, `Glass Animals`,
  `Diljit Dosanjh`, `Anitta`, `Sơn Tùng M-TP`, `Snoop Dogg`, `Bass`, `Class` pass cleanly. Exposed as
  `window.validateUserText` / `window.ARTIST_WARS.validateCheer(message)` for the future paid 60-char cheer
  input. Blocked attempts show a toast and error message in the current language and never save.
- **Footer legal links** — `Terms · Privacy · Refund · Contact` (8-language labels) linking to the legal pages.
- **Stadium LED arena** — squarified treemap of the claimed artists (top 32), live battle log, TOP 100 board,
  `SHOW ALL 250`, `SHARE CARD` (9:16 PNG export), sound on/off, reset modal (everyone back to $0).
- **Live worldwide search** — type 2+ characters (350 ms debounce):
  1. the local 250+ roster is filtered instantly;
  2. at the same time the free public **iTunes Search API** (`entity=musicArtist`, `limit=15`) is queried for
     artists anywhere in the world; if iTunes fails or returns nothing new, **MusicBrainz** (`/ws/2/artist/`)
     is used as a fallback;
  3. new artists appear with a **LIVE API** badge; tapping one adds them to the arena at **$1** with a color
     generated from the artist name (golden-angle hue + lightness corrected to a ≥ 4.5:1 text contrast);
  4. if live search is unavailable, the one-tap `+ Add "…" for $1` button still works.
- **Text only, legally safe** — only `artistName` + `primaryGenreName` (iTunes) and `name` + `tags`
  (MusicBrainz) are read. No artwork URLs, photos, official logos or real payments are ever used.
- **localStorage compatible** — existing `goatwar.add.*` / `goatwar.custom.*` keys keep working; the reset
  button clears them and returns every artist to $0.

## Demo mode — what is not connected yet

- **No real payments.** The footer says `DEMO MODE · Real payments coming soon · No photos/logos used`.
  Legal pages state the entertainment-only nature (no gambling, no prizes, no monetary return, no artist
  ownership/endorsement), the localStorage-only demo privacy model, and the non-refundable digital-content
  refund policy with a 7-day double-charge / failed-delivery exception via manwoo0731@gmail.com.
- **No shared central database.** This GitHub Pages version is static: every dollar and custom artist is
  saved in the browser's `localStorage` (per device, per browser). A shared real-time global arena is planned
  via **Supabase / Cloudflare Worker**.
- Artist names are plain text on color blocks; no photos, no official logos.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8080
```
