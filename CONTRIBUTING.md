# Contributing to Vortex Play

Thanks for your interest! Vortex Play is a small personal project, so the process is intentionally light.

## How to contribute

1. **Open an issue first** for anything beyond a typo, so we can agree on the change before you build it.
2. **Fork** the repository and create a branch from `main` (e.g. `fix/mobile-seek`).
3. **Keep the architecture**: this is a zero-dependency static site — one `index.html`, no framework, no bundler, no build step. Please don't add a build toolchain or a backend without discussing it first.
4. **Test in a real browser** before submitting: open the page over HTTP (see the README's Getting Started), press Start Listening, switch tabs, and try the feature on a phone-sized viewport (390 px) as well as desktop.
5. **Don't break the player**: playback, seek, shuffle, repeat, and the Media Session handover are the core of the app. Any change touching them needs a manual play-through on the deployed site.
6. **No secrets, ever**: this project has no environment variables or API keys. Don't add any, and don't commit credentials, tokens, or personal data.
7. **Keep it small**: one focused change per pull request, with a clear description of what you changed and how you tested it.

## Reporting bugs

Please include: what you tapped, which browser/device you used, what happened, and what you expected. A screenshot helps a lot.
