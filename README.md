# Memory Master

A mobile-first, installable memory-training arcade. Version 0.1 starts with Number Memory.

## Included
- Number Memory: memorise a number and type it back.
- Increasing difficulty: each cleared level adds one digit, up to 14 digits.
- Best level, games played and current streak.
- Optional sound effects.
- Responsive gaming-arcade visual design.
- Local progress storage; no account or backend.
- Installable PWA and offline app-shell caching.

## Publish with GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and `/(root)`, then Save.
4. After deployment, open https://goutham009-gk.github.io/memory-master/.
5. On Android Chrome, use **⋮ → Install app** or **Add to Home screen**.

## Files
- `index.html` — app shell and Number Memory game.
- `manifest.webmanifest` — install metadata.
- `sw.js` — offline cache and updates.
- `icon.svg` — app icon.
- `.nojekyll` — prevents GitHub Pages Jekyll processing.

## Notes
Statistics are stored locally in this browser using localStorage. Clearing browser site data will clear local statistics. No external libraries, APIs or fonts are required.