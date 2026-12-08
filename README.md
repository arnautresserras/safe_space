# Racó

Marta's evening wind-down: tuck a worry into the jar, pack a bento, breathe with the moon.
A static web app. No build step, no backend. Everything stays on the phone.

## Publish on GitHub Pages

1. Create a new repository (e.g. `safe_space`) and upload **everything in this folder**, including the
   hidden `.nojekyll` file (it stops GitHub from processing the site).
   - Web upload: "Add file → Upload files", drag the folder contents in.
   - Or from a terminal:
     ```bash
     git init && git add -A && git commit -m "Racó v1"
     git branch -M main
     git remote add origin git@github.com:arnautresserras/safe_space.git
     git push -u origin main
     ```
2. Repository **Settings → Pages → Build and deployment**: Source = "Deploy from a branch",
   Branch = `main`, folder = `/ (root)`. Save.
3. After a minute it is live at `https://arnautresserras.github.io/safe_space/`.

Note: on a free plan, a Pages site is public to anyone who has the URL. The page itself only
contains the greeting; her notes and labels never leave her phone (they are kept in the
browser's local storage on that device).

## Install on her iPhone

1. Open the URL in **Safari** (it has to be Safari for home-screen apps on iOS).
2. Share button → **Add to Home Screen** → Add.
3. Open it from the new "Racó" icon. It runs full screen and works offline after the first open.

## Updating

Edit the files, push, then open `sw.js` and bump `VERSION` (e.g. `raco-v2`).
Without the bump, the phone keeps serving the cached copy. After pushing, she may need to open
the app twice for the new version to appear.

## What's in here

| File | What it is |
| --- | --- |
| `index.html` | The whole app (markup, styles, script) |
| `home.webp`, `dusk.webp`, `night.webp` | Backgrounds for the three steps |
| `manifest.webmanifest` | App name, icon and full-screen settings |
| `sw.js` | Offline cache |
| `icons/` | Home-screen and browser icons |

## Known limitations

- **Sound stops when the screen locks.** iOS suspends web audio in the background.
  The sleep screen has "Enfosqueix la pantalla" to dim it instead. Fixing this properly is
  the main reason for the native (Expo) version.
- **Spoken words need a Catalan voice** on the device (Settings → Accessibility → Spoken
  Content → Voices → Catalan). Without one, words only show on screen.
- **Fonts** come from Google Fonts on first launch and are cached after that; if the first
  launch is offline, a system font is used until the next online launch.
