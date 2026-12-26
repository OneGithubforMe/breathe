# Breathe

One slow breathing exercise, to calm down and think clearly. The circle grows for 4 seconds as you breathe in and shrinks for 6 seconds as you breathe out, on repeat. There is nothing to press. It works offline after the first visit.

## Put it on an iPhone

1. Open the page in Safari.
2. Tap Share, then Add to Home Screen.
3. Open it once from the new icon while you are online, so it saves itself for offline use.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole page. To change the timing, edit `IN` and `OUT` near the bottom. |
| `sw.js` | Saves the page for offline use. Raise the version number after any change. |
| `manifest.webmanifest`, `icon-*.png` | Name and icon on the home screen. |

There is no build step. To run it locally: `python3 -m http.server`, then open `http://localhost:8000`.
