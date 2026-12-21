# Changelog

All notable changes to Vortex Play, grouped from the actual commit history
(`main` branch). Dates are in UTC, as recorded by GitHub.

## 2026-12-21

### Added

- **Background playback (Media Session)** — the radio keeps playing when the
  browser is minimized or the phone is locked, with song title, artist,
  artwork, and transport controls on the lock screen
  (`0c2b1c9`, `06345e8`).
- **Playlist remove** — remove any song from the playlist, with restore;
  removals persist across reloads (`07aaa69`).

### Changed

- **Default atmosphere** — the site now opens with the Ocean Breeze ambient
  environment active and the Melancholy mood selected (`3bf44d5`).
- **Transparent glass player** — Now Playing card, bottom player bar, and
  expanded Now Playing sheet now use clear glass (2px blur, faint sheen)
  matching the main version, instead of frosted blur (`3bf44d5`).
- **Phone layout fixes** — the bottom mini-player no longer overlaps playlist
  rows, ±10s buttons were added to the phone mini-player, and the header
  Ambient/Search pills are labelled (`465ca40`).
- **Play/pause responsiveness** — play/pause flips instantly with no
  re-buffer on resume; the progress bar is now a real drag-to-seek scrubber;
  ±10s skip buttons added; restart button removed (`17d2306`).
- **Big Play button restored** — the main Play/Pause button is prominent
  again (72px desktop, 54px mobile) on Home, the bottom bar, and Now
  Playing (`07aaa69`).

### Fixed

- **iOS Safari background-audio handover** — the audio session is now primed
  during the play tap with a looping silent clip, so locking/minimizing hands
  over to preview audio instead of stopping outright. Known limit: while
  locked, songs play as their 30-second previews; the full song resumes on
  return (`06345e8`).
- **Start Listening button growing on tap** — the tap-ripple glow that made
  the hero button swell is excluded; the button now keeps a fixed size in
  both states (`0c2b1c9`).
- **Midnight City redesign** — the whole site moved to the Midnight City
  theme (`1977d2e`).
- Removed the About-tab deploy-zip download now that the site is live
  (`07aaa69`).

## 2026-12-20

### Added

- **Initial public release** — Vortex Play deployed to Vercel
  (`https://vortex-play-jade.vercel.app/`) with the full 225-song library,
  full-length YouTube playback with Apple preview fallback, mood stations,
  moods, Ambient Mode, Sleep Timer, Audio Visualizer, Recently Played,
  Favorites, and Add from Spotify (`0aafc74`, `5857eb2`).
