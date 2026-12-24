# Museum of Us — Vercel-ready project

A walkable 3D memories museum game built with Three.js. This is a plain
static site: no build step, no framework.

## Why the previous deployment looked broken

The old ZIP wrapped everything inside an extra `museum-of-us-full-project/`
folder. On Vercel, `index.html` ended up at the site root **without** its
`css/`, `js/` and `assets/` folders next to it, so every stylesheet, script,
photo and video returned 404 — the page showed plain unstyled text, no 3D
canvas and broken images.

This ZIP fixes that: `index.html` and all folders sit at the **ZIP root**.
When you upload, the repository root must look exactly like this:

```text
index.html            <- at the root, NOT inside another folder
vercel.json
package.json
README.md
css/style.css
js/game.js
js/vendor/three.min.js
assets/characters/    boy-face.png, girl-face.png, girl-face-surprised.png (+ sheets)
assets/photos/        p1.jpg … p10.jpg, birthday.jpg
assets/video/         100days.mp4, 200days.mp4, birthday.mp4
docs/                 frame scripts
run-windows.bat / run-mac-linux.sh
```

All references in `index.html` and `js/game.js` are relative paths
(`css/style.css`, `js/game.js`, `assets/...`), so they work at any domain
root as long as the folders above are uploaded together.

## Deploy on Vercel (exact steps)

### 1. Put the files on GitHub

1. Extract this ZIP on your computer.
2. Open the extracted folder. You should immediately see `index.html`,
   `css`, `js`, `assets`, `vercel.json` — if you see only one folder inside,
   open that folder instead.
3. On GitHub, open your repository (or create a new empty one).
4. If the repo already contains the old broken upload, delete the old files
   first (or just use a fresh repo) so no stale `index.html`-only copy stays.
5. Click **Add file → Upload files**.
6. Drag **everything inside the extracted folder** into the upload area —
   all files **and** the `css`, `js`, `assets`, `docs` folders.
   Do **not** upload the ZIP file itself, and do **not** upload only
   `index.html`.
7. Wait for the upload to finish, then check the file list: the repo root
   must show `index.html`, `vercel.json`, `css`, `js`, `assets`.
   If `css`/`js`/`assets` are missing, the site will be broken again —
   re-upload those folders.
8. Click **Commit changes**.

### 2. Import into Vercel

1. In Vercel: **Add New → Project**, import the GitHub repository.
2. Use exactly these settings:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./`
   - **Build Command:** leave empty / off (no build command)
   - **Output Directory:** `./`
   - **Install Command:** leave empty / default
3. Click **Deploy**.

The included `vercel.json` already declares no framework, no build command
and output directory `.`, plus cache headers for the photos/videos, so the
defaults above are enough.

### 3. Check the live site

Open your `*.vercel.app` domain. You should see the dark opening screen
"Museum of Us" with both character photos and a gold **Begin the walk**
button over the 3D house scene. If you instead see plain black text on
white, the `css`/`js`/`assets` folders did not reach GitHub — repeat
step 1.6–1.8 and redeploy.

> Note: GitHub's web upload accepts files up to 25 MB each; the largest
> video here is about 6 MB, so everything uploads fine.

## Run locally

Do not open `index.html` directly with `file://` — browsers can block the
local textures and videos. Serve the folder instead:

- Windows: double-click `run-windows.bat`, or in PowerShell inside this
  folder run `py -m http.server 8000`
- macOS/Linux: `./run-mac-linux.sh`, or `python3 -m http.server 8000`

Then open <http://localhost:8000>.

## Controls

- Laptop/desktop: `W A S D` or arrow keys to walk, drag the mouse to move
  the camera, `E` to interact.
- Mobile/touch: on-screen joystick to walk, drag a finger for the camera,
  tap `Enter` to interact.

## Editing guide

- Page structure and overlays: `index.html`
- Colours, HUD, buttons, overlay styling: `css/style.css`
- 3D environments, characters, animations, frame flow: `js/game.js`
- Photos, character images, videos: `assets/` (keep the same filenames,
  or update the paths in `index.html` / `js/game.js`)
