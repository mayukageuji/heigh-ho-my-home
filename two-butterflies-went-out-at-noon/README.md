# Two butterflies went out at noon. — Field

One sentence, and every world it became, on one plane.

The original sits at the centre. It is translated into Japanese and Korean, and each of the three sentences passes through rules 01–08 (N+7, frequency, text to sound, code shift, text to motion, other scripts, text to colour, text to form). Every result hangs from its sentence by a line. The further a result sits from the centre, the more it has changed (text: the share of characters changed; pictures and motion: the outer band).

Slide or drag to turn the field, pinch to zoom, hover a result or a line, click to open it. "first view" (or 0, or double-click) brings it back.

A static web page: no server, no build step. Everything is computed in the browser each time the page opens.

## Files

- `index.html` — the whole page (engine, rules and dictionaries are inside it)
- `kuromoji/` — Japanese morphological analyser (kuromoji.js, Apache License 2.0, see `kuromoji/LICENSE-2.0.txt` and `kuromoji/NOTICE.md`) and its dictionary
- `.nojekyll` — tells GitHub Pages to serve the files as they are

## Publish with GitHub Pages

1. Create a new public repository on GitHub (for example `two-butterflies-field`).
2. Upload everything in this folder to the repository root (keep the `kuromoji/` folder as it is).
3. Settings → Pages → Build and deployment → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
4. After a minute or two the page is at `https://<your-user-name>.github.io/two-butterflies-field/`.

Open it over http(s), not by double-clicking `index.html`: the Japanese analyser loads its dictionary files, which browsers block for local files. To try it on your computer: `python3 -m http.server` in this folder, then open http://localhost:8000.

## Loaded from the internet

Fonts from Google Fonts and cdn.jsdelivr.net; fflate (zip library) from cdn.jsdelivr.net.

## Credits

N+7 dictionaries: English, hunspell en_US (SCOWL) © Kevin Atkinson et al. Japanese, JMdict © EDRDG, CC BY-SA 4.0.
