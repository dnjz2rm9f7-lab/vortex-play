# Vortex Play — deployment-ready project

Shubham's romantic shuffle radio: all 225 Liked Songs, mood stations, and
full-length playback through one visible player using the official YouTube
IFrame Player API. If YouTube refuses to embed a song, that song's official
Apple Music preview plays as a fallback so the radio never stops. No audio
is extracted from YouTube and the player is never hidden.

## Why it needs its own HTTPS address

YouTube's embedded player requires an HTTP Referer from the embedding site.
Inside the Muse frame no referrer is sent, so YouTube can answer with
Error 153. Served top-level from its own HTTPS domain, the browser sends
the origin as the Referer (this project sets
`Referrer-Policy: strict-origin-when-cross-origin` in `vercel.json`, and the
page carries the same policy plus `referrerpolicy` on the iframe), and the
full songs play inside the page.

## Deploy on Vercel

Option A — GitHub import:
1. Create a GitHub repository and push this whole folder to it
   (`index.html`, `assets/`, `vercel.json` at the repo root).
2. Go to vercel.com, sign in, and choose **Add New → Project**.
3. Import the repository. Framework preset: **Other**. Build command: none.
   Output directory: leave as the project root. No environment variables.
4. Click **Deploy**. Vercel gives you an `https://…vercel.app` address.

Option B — Vercel CLI, no GitHub:
1. Unzip this project and open a terminal in the unzipped folder.
2. Run `npx vercel --prod` and follow the prompts (sign in, accept the
   defaults; framework preset **Other**, no build command).
3. The command prints your `https://…vercel.app` address.

You can attach a custom domain later in the Vercel project under
**Settings → Domains**.

## Test before calling it fixed

Playback is not proven until it is tested on the deployed HTTPS site:
1. Open the deployed `https://` address on the iPad in Safari.
2. Tap **Start Listening** (or any song). The full song should start in the
   visible player on the page, with no redirect to YouTube. If Safari asks
   for a direct tap, tap the play button on the video itself once.
3. Check Pause, Next, Previous, Shuffle (reshuffle), Repeat (off → whole
   queue → this song) and seeking on the progress bar.
4. Let one song finish and confirm the next full song starts by itself.

## Files

- `index.html` — the whole site: UI, playlists, all 225 songs with their
  YouTube video IDs and Apple Music preview fallbacks, and the player.
- `assets/album.webp`, `assets/sunrise.webp` — artwork.
- `vercel.json` — response headers, including the Referrer-Policy YouTube
  embedding needs.
