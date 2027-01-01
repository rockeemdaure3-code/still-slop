# Isle of Fortune

A browser-based 3D tropical island exploration and gathering game built with Three.js.

## Run locally

The game uses an ES module import for Three.js, so serve the folder over HTTP rather than opening `index.html` directly.

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Run:

```bash
python -m http.server 8000
```

4. Open http://localhost:8000 in a browser.

An internet connection is needed to load Three.js from jsDelivr.

## Controls

- **WASD / arrow keys** — move
- **Mouse** — rotate the camera (click the game to capture the mouse)
- **E** — gather a nearby resource or use an object
- **I** — open or close the backpack
- **Customize Character** on the title screen — change your explorer's name, skin tone, hairstyle, hair colour, shirt colour, and shorts colour
- **Randomize** — generate a new look; **Save appearance** — keep it with your island save
- **ESC** — release the mouse and close open panels

## Gameplay

- Gather wood from palms, stone from rock deposits, and berries from bushes.
- Find golden treasure shells for bonus coins.
- Sell gathered resources from the backpack.
- Buy tool, movement-speed, and backpack-capacity upgrades at the trader's stall near the southern dock.
- Gain XP, level up, complete gathering milestones, and discover four island areas.
- Progress and your character appearance are saved in the browser with localStorage.

## Publish with GitHub Pages

To make the game available as a public webpage, open **Settings → Pages** in this repository, choose **Deploy from a branch**, select **main** and **/(root)**, then save. Once GitHub Pages finishes publishing, the site will appear at:

https://rockeemdaure3-code.github.io/still-slop/

GitHub Pages publishing was not enabled by this code commit.

## Current testing status

The committed JavaScript module passed a syntax check. A full interactive browser play-through has not yet been performed in this environment, so movement, collisions, gathering, upgrades, saving, and visual behavior still need hands-on browser verification.
