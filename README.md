# Vortex Play

> A romantic shuffle-radio web app — 225 Bollywood favourites, mood stations, and ambient listening, playing full-length songs right in the browser.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-vortex--play--jade.vercel.app-7c3aed?style=for-the-badge)](https://vortex-play-jade.vercel.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![No build step](https://img.shields.io/badge/Build-None%20required-brightgreen?style=for-the-badge)](#getting-started)

**[▶ Open the live site](https://vortex-play-jade.vercel.app/)** · [Report an issue](https://github.com/dnjz2rm9f7-lab/vortex-play/issues) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

---

## About

Vortex Play is a personal radio station on the web. It started from a simple idea: take a Spotify "Liked Songs" collection — 225 romantic Bollywood tracks — and turn it into a radio that just plays, like the neighbourhood barbershop radios of the 2000s, with no sign-up, no account, and no app to install.

Open it, press **Start Listening**, and it shuffles through the library. Pick a mood and the whole site — its light, its backdrop, its playlist — changes with it. Turn on an ambient environment and rain, ocean waves, or a midnight city play behind the music. It is a small, focused product: one page, one library, one job — keep the music going.

What makes it interesting from an engineering point of view is that it does all of this as a **zero-dependency static site**. There is no framework, no bundler, and no backend. Full-length playback, background audio, a simulated audio visualizer, and per-device personalization are all done in vanilla HTML, CSS, and JavaScript, with the YouTube IFrame Player API and the Media Session API doing the heavy lifting.

---

## Screenshots

All screenshots are real captures of the live site at <https://vortex-play-jade.vercel.app/> (December 2026).

| | |
| --- | --- |
| **Home — Midnight City, Ocean Breeze ambient, Melancholy mood** | **Mood stations** |
| ![Home](docs/screenshots/01-home-desktop.png) | ![Mood stations](docs/screenshots/02-moods-desktop.png) |
| **Ambient Mode panel** | **Playlist** |
| ![Ambient Mode](docs/screenshots/03-ambient-desktop.png) | ![Playlist](docs/screenshots/04-playlist-desktop.png) |
| **Mobile — Home (390 px)** | **Mobile — Moods (390 px)** |
| ![Mobile home](docs/screenshots/05-home-mobile.png) | ![Mobile moods](docs/screenshots/06-moods-mobile.png) |

> The player itself (Now Playing card, bottom mini-player, expanded Now Playing sheet) is visible on the Home screenshot — clear transparent glass over the Ocean Breeze backdrop. The bottom mini-player only appears once you leave Home for another tab, which is why it is not in the Home capture.

---

## Features

Everything below was verified against the shipped code — no aspirational items.

### Listening

- **Shuffle radio** — press Start Listening and the 225-song library plays on shuffle, auto-advancing from song to song.
- **Full-length playback** — songs play in full through the official YouTube IFrame Player API, embedded in the page. No redirect to YouTube, no sign-in required.
- **Apple Music preview fallback** — if a YouTube embed refuses a song, its official 30-second Apple Music preview plays instead, so the radio never stops. 219 of the 225 songs have a preview; the other 6 are skipped automatically.
- **Play / Pause / Next / Previous, Shuffle, Repeat** — repeat cycles off → whole queue → this song.
- **Drag-to-seek progress bar** with current/total time, plus **±10 second** skip buttons.
- **Search** the full playlist by song or artist.

### Moods & stations

- **5 mood stations** — Romantic Hearts, 90s & Classics, Arijit · Shreya · Atif, English Songs, and Punjabi & Bhojpuri. Tapping a station shuffles only those songs.
- **8 moods** — Midnight, Melancholy, Dreamy, Romantic, Happy, Peaceful, Energetic, Nostalgic. Each mood has its own visual theme, re-tints the whole site, and opens a 12-song playlist drawn only from the existing library.
- **Melancholy rain** — a fine, slanted drizzle with low mist that appears only in the Melancholy mood.

### Personal library (stored on your device)

- **Favorites** — heart any song; it is saved in `localStorage` and survives reloads.
- **Recently Played** — the last 50 songs played, newest first, with tap-to-replay and a clear-history option.
- **Add from Spotify** — search by song/artist (via the public iTunes Search API) or paste a Spotify track link (read via Spotify's public oEmbed endpoint) to add a song to the library. Added songs join the playlist, stations, and shuffle, and persist in `localStorage`.
- **Remove songs** — any playlist row can be removed (with a restore option); removed songs stay removed across reloads.

### Atmosphere

- **Ambient Mode** — five animated environments on canvas: Rainy Window, Midnight City, Ocean Breeze, Cosmic Dreams, and Golden Hour. They crossfade smoothly, stay active while you browse every tab, and can be turned off. The site opens with **Ocean Breeze** active by default.
- **Audio Visualizer** — three styles: Sound Waves, Equalizer Bars, and Circular Spectrum, switching live in the Now Playing card.
- **Transparent glass player** — Now Playing card, bottom mini-player, and expanded Now Playing sheet are clear glass (2px blur) over the ambient backdrop.

### Sleep & background

- **Sleep Timer** — 15, 30, 45, or 60 minutes, or "End of current song", with a live countdown and a gentle fade-out pause when it finishes. One timer at a time; it keeps counting while you browse tabs.
- **Background playback (Media Session)** — minimizing the browser or locking the phone keeps the music going, with the song title, artist, artwork, and Play/Pause/Next/Previous controls on the lock screen.
- **Bottom mini-player** — appears when you leave Home for Moods, Recently Played, Playlist, Favorites, or About, with per-song artwork, progress, and the same transport controls.

### Interface

- **Six tabs** — Home, Moods, Recently Played, Playlist, Favorites, About — with URL-hash routing (`#moods`, `#playlist`, …), so tabs are linkable and the back button works.
- **Responsive** — designed for phone, iPad, and desktop (52 media queries, safe-area insets, 44px minimum touch targets).
- **Accessible** — semantic buttons and dialogs, `aria-label`s, `aria-pressed` states, and visible focus styles.

---

## Tech Stack

| Area | Technology |
| --- | --- |
| Markup / styling / logic | **HTML5, CSS3, vanilla JavaScript** — no framework, no bundler, no npm dependencies |
| Playback | **YouTube IFrame Player API** (full-length songs) + HTML `<audio>` element (Apple Music 30-second previews as fallback) |
| Background audio | **Media Session API** (`navigator.mediaSession`: metadata, playback state, position state, action handlers) |
| Visualizer | **Canvas 2D** — simulated spectrum (see [Challenges](#challenges--technical-decisions)) |
| Ambient environments | **Canvas 2D** (rain, waves, stars, leaves, gradients) |
| Song lookup | **iTunes Search API** (public, no key) and **Spotify oEmbed** (public, no key) |
| Persistence | **`localStorage`** — favorites, recent plays, added/removed songs |
| Fonts | **Google Fonts** — Plus Jakarta Sans, Manrope, Tiro Devanagari Hindi |
| Hosting | **Vercel** (static) |
| Data | All 225 songs embedded in `index.html` as a `TRACKS` array: `[title, artist, previewUrl, durationMs, explicit, youtubeVideoId]` |

There is **no build step, no backend, and no database**. The site is a single self-contained page plus two images.

---

## Project Architecture

```
vortex-play/
├── index.html          # The entire app: markup, CSS, JS, and the 225-song catalog
├── vercel.json         # Vercel headers (Referrer-Policy, Permissions-Policy, ...)
├── _headers            # Same headers in Netlify/Cloudflare format (see note below)
├── README-DEPLOY.md    # Short deployment notes (superseded by this README)
└── assets/
    ├── album.webp      # Default album artwork
    └── sunrise.webp    # Hero/backdrop artwork
```

### Inside `index.html` (~6,700 lines, ~6 MB)

| Section | What it does |
| --- | --- |
| `<head>` + meta | Charset, responsive viewport, `color-scheme: dark`, `Referrer-Policy` meta, description, inline SVG favicon |
| `<style>` (~116 KB) | The whole design system: Midnight City theme, glass panels (2px blur), mood themes, ambient canvas layers, responsive rules (52 `@media` blocks), reduced-motion support |
| HTML body | Header/nav, six tab panels (Home, Moods, Recently Played, Playlist, Favorites, About), Now Playing card, bottom mini-player, expanded Now Playing sheet, Ambient panel, Sleep Timer dialog, Add-from-Spotify dialog, toast |
| `TRACKS` data | The 225-song catalog, one array entry per song: title, artist, Apple preview URL, duration, explicit flag, YouTube video ID |
| Player script | Queue/shuffle/repeat state, YouTube player lifecycle, preview fallback, seek, ±10s, progress loop |
| Media Session script | Lock-screen metadata/artwork, action handlers (play, pause, previous/next, seek ±10s, seek-to), iOS background-audio handover (silent keep-alive loop) |
| Visualizer script | Simulated spectrum on canvas, seeded per song, driven by the player's clock and play/pause/end events |
| Ambient script | Five canvas environments, crossfade, battery-friendly throttling (~30fps, capped pixel ratio, pauses when hidden) |
| Moods / stations script | Mood themes, station filters, Melancholy rain layer |
| Library scripts | Favorites, Recently Played (cap 50), Add from Spotify, remove/restore — all persisted in `localStorage` under the keys `vortex-play:favorites`, `vortex-play:recent`, `vortex-play:added-tracks`, `vortex-play:removed-tracks` |
| Sleep Timer script | Countdown, fade-out pause, "end of current song" mode, single-timer guard |

**State management:** one plain JavaScript state object plus the DOM — there is no state library. Persistence is `localStorage` only, so favorites, history, and added/removed songs live per browser, per device.

---

## Getting Started

### Prerequisites

- Any modern browser (Chrome, Edge, Firefox, Safari).
- For serving locally: **Python 3** or **Node.js** — only to run a static file server. Nothing to install for the app itself: there is no `package.json`, no dependencies, and no build step.

### Run it locally

```bash
# 1. Clone the repository
git clone https://github.com/dnjz2rm9f7-lab/vortex-play.git
cd vortex-play

# 2. Serve the folder over HTTP (pick one)
python3 -m http.server 8000
# or
npx serve .
```

Then open <http://localhost:8000> in your browser.

> **Why HTTP, not `file://`?** The YouTube embed needs the page to be served over HTTP(S) so the browser sends a Referer — opening `index.html` directly from disk breaks full-length playback. `http://localhost` works.
>
> **No build command exists** — and none is needed. If you add tooling later, document its commands here.

### Production build

There is no build step. The file you deploy is the file in the repo: `index.html` (+ `assets/`, `vercel.json`).

---

## Environment Variables

**None.** This project uses no environment variables, API keys, tokens, or secrets of any kind.

- Playback uses public YouTube embeds and public Apple Music preview URLs — no credentials.
- Song lookup uses the public iTunes Search API and Spotify's public oEmbed endpoint — no keys.
- There is deliberately **no `.env.example`**, because there is nothing to configure.

If you add a backend or an API key later, add a `.env.example` listing the variable names only — never commit real values.

---

## Deployment

The live site is deployed on **Vercel** at <https://vortex-play-jade.vercel.app/>.

### Option A — GitHub import (recommended)

1. Push this folder to a GitHub repository (`index.html`, `assets/`, `vercel.json` at the root).
2. On [vercel.com](https://vercel.com), choose **Add New → Project** and import the repository.
3. Framework preset: **Other**. Build command: none. Output directory: the project root. No environment variables.
4. Click **Deploy**. Vercel gives you an `https://…vercel.app` address. Every push to `main` redeploys automatically.

### Option B — Vercel CLI, no GitHub

```bash
npx vercel --prod
```

Follow the prompts (sign in, accept the defaults; framework preset **Other**, no build command). The command prints your `https://…vercel.app` address.

A custom domain can be attached later under **Settings → Domains** in the Vercel project.

### What `vercel.json` does

It sets response headers on every path:

- `Referrer-Policy: strict-origin-when-cross-origin` — the browser sends the site's origin as the Referer, which the YouTube embed requires (see [Challenges](#challenges--technical-decisions)).
- `Permissions-Policy: autoplay=*, fullscreen=*, picture-in-picture=*` — lets the embedded player autoplay and go fullscreen/picture-in-picture.
- `X-Content-Type-Options: nosniff` — basic hardening.

> **Note:** the repo also contains `_headers` with the same values in Netlify/Cloudflare format. Vercel ignores `_headers` — `vercel.json` is authoritative there. The file is harmless but redundant on Vercel; see [Remaining issues](#remaining-issues) in the final report for the cleanup suggestion.

---

## Challenges & Technical Decisions

These are genuine issues found in the code and its history — not invented stories.

### 1. YouTube embeds need a Referer (Error 153)

YouTube's embedded player requires an HTTP Referer from the embedding page. Inside a sandboxed preview frame no referrer is sent, and YouTube answers with Error 153 (`PLAYABILITY_ERROR_CODE_EMBEDDER_IDENTITY_MISSING_REFERRER`). The fix is deployment, not code: serve the site from its own HTTPS origin, set `Referrer-Policy: strict-origin-when-cross-origin` (in `vercel.json` and as a `<meta>` tag), and put `referrerpolicy` on the iframe. That is why the project ships `vercel.json` and why local testing needs `http://localhost`, not `file://`.

### 2. The visualizer cannot use real audio analysis — so it is simulated, honestly

The fallback audio streams from Apple's cross-origin CDN, which does not expose audio for Web Audio analysis; routing it through an `AnalyserNode` without CORS would silence playback. The code says so in a comment, and the visualizer is therefore a **simulated spectrum**: seeded per song and driven by the player's own clock (`audio.currentTime`) and play/pause/end events. It starts on "playing", freezes on "pause", and settles on "ended". It looks alive because it is synchronized to real playback state — it just never pretends to measure the waveform.

### 3. iOS Safari will not let a YouTube iframe play while locked

On iPhone/iPad, Safari pauses an embedded YouTube player the moment the page is hidden. An early implementation tried to start new audio after locking — iOS refuses that outright. The shipped solution primes the audio session **during the user's play tap**: a real, silent one-second clip loops on the `<audio>` element, so the audio session is already active at lock/minimise, and the handover just swaps that already-playing element to the song's preview. Returning to the page resumes the full YouTube song where it would have reached. The honest limit, documented in the code's history: while locked, each song plays as its 30-second Apple preview and the radio moves through previews until you return — iOS does not allow the embedded full-song player itself to run in the background, and no website can bypass that.

### 4. One file, zero dependencies — a deliberate trade-off

The whole app is a single `index.html` (~6 MB, mostly the embedded song catalog). The upside: no build step, no dependency drift, instant deploys, and the site works from any static host. The downside: the file is large, and editing the catalog means editing a 6,700-line file. For a personal project with a fixed library this is a reasonable trade; splitting the catalog into a `songs.json` is the obvious first refactor (see [Future Improvements](#future-improvements)).

### 5. No backend, by design

Favorites, history, and added/removed songs live in `localStorage`. That keeps hosting free and the app private (nothing about your listening ever leaves your device), at the cost of per-browser persistence — favorites on your phone do not appear on your laptop. A server-backed version would be a different project, not a patch.

---

## Future Improvements

Realistic next steps — none of these imply the current features are broken:

- **Split the catalog out of the HTML** — move `TRACKS` into a `songs.json` fetched at load, so the page stays small and the library is editable without touching markup.
- **Open Graph / social meta tags** — the page currently has no `og:` tags or `theme-color`, so links shared on WhatsApp/Instagram show a plain preview. Adding `og:title`, `og:description`, and `og:image` is a small, high-value change.
- **Favicon as a file** — the favicon is currently an inline SVG data URI; a `favicon.svg` file would be cleaner and cacheable.
- **Service worker / PWA** — cache the app shell for instant repeat loads and an installable home-screen icon (audio itself still streams).
- **Keyboard shortcuts** — Space to play/pause, arrows to seek, `N`/`P` for next/previous.
- **Share links** — tab routing already exists (`#moods`, `#playlist`); extend it to deep-link a specific song or mood.
- **Split CSS/JS into modules** — the single `<style>` block and inline scripts are fine at this size, but modules would make contributions easier.
- **Lightweight tests** — a smoke test that the page loads, the catalog parses (225 songs, all with video IDs), and the player state machine transitions correctly.

---

## License

This project is released under the **MIT License** — see [LICENSE](LICENSE).

MIT was chosen because it is the standard permissive license for portfolio projects: anyone may use, modify, and share the code, including commercially, as long as the license notice is kept. That is exactly what a showcase repository wants — maximum openness for recruiters and collaborators, with attribution preserved.

**Important:** the MIT license covers the *code*. The *music* is not covered and is not redistributed: songs are streamed from YouTube (via its official embed) and from Apple's preview CDN. The song catalog in `index.html` contains only titles, artists, durations, and public video/preview identifiers — no audio files are hosted in this repository.

---

## Acknowledgements

- Inspired by the neighbourhood-radio feel of [deluxsalon.in](https://deluxsalon.in/).
- Songs are the owner's Spotify Liked Songs collection, played via YouTube embeds and Apple Music previews.
