# Isle of Fortune — Island RPG

A browser-based 3D island RPG built with Three.js. Explore the coast, meet islanders, gather supplies, complete quests, develop your character and build a reputation.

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
- **Shift** — sprint while stamina remains
- **E** — gather a resource, speak with Mira, or use a nearby point of interest
- **C** — open the character sheet
- **J** — open the quest journal
- **I** — open the backpack
- **ESC** — release the mouse and close open panels
- **Character Studio** on the title screen — change your explorer's name, skin tone, hairstyle, hair colour, shirt colour and shorts colour

## RPG systems

- A redesigned human-style character rig with a face, hair, layered clothes, hands, articulated arms and legs, boots and a travel pack.
- Mira, the Pathfinder, offers island lore, starter-job guidance, and gathering advice through a multi-choice conversation.
- Calder, the island merchant, explains selling and opens the upgrade shop through his own dialogue options.
- Tavi, the coast fisher, offers a repeatable conversation and a side quest: deliver 3 wood for 45 coins and 35 XP.
- NPCs have visible nameplates, proximity prompts, and short greeting animations. Press **E** near a resident to talk, then choose a response.
- Choose a path: **Wayfarer**, **Ranger**, **Warden** or **Merchant**. Each path has a gameplay bonus.
- Gain levels and earn attribute points and skill points.
- Improve Strength, Agility, Vitality and Focus.
- Develop Forager, Trailblazer and Merchant skills, each with three ranks.
- Complete the starter quests: Timber for the Trail, A Solid Foundation and A Curious Collector.
- Sprint using stamina, discover island regions, gather wood/stone/berries, find treasure shells, sell supplies and buy upgrades.
- Your character appearance, class, level, resources, quests, attributes and skills are saved in the browser with localStorage.

## Publishing with GitHub Pages

Open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub Pages publishing must be enabled in the repository settings.

## Startup reliability and testing status

- The title-screen buttons have parser-time fallback handlers, so they remain responsive even while the 3D engine is loading.
- The Three.js module tries jsDelivr first and unpkg as a fallback. If both fail, the title screen displays a startup error instead of silently failing.
- The title screen displays a build marker so a deployed website can be compared with the current `main` version.
- The HTML was checked for duplicate IDs and missing static DOM references; the module and fallback script passed syntax checks.
- A full live-browser play-through has not yet been completed. Movement, camera feel, collisions, NPC proximity, quest rewards, progression, and saving still need hands-on verification.

## System interface theme

The complete game UI uses an original holographic RPG presentation: translucent deep-navy glass panels, cyan/ice-blue illuminated borders, restrained glow, subtle scanline texture, high-contrast system typography and short panel-entry animations. The theme is applied across the in-game HUD, status display, inventory, trade interface, character sheet, quest log, appearance settings, interaction prompts, notifications and title screen. The interface is responsive for smaller screens.
