# Isle of Fortune: Rebirth — Fantasy Island RPG

A browser-based 3D fantasy island RPG built on the existing Three.js game foundation. The current Rebirth build focuses on a brighter tropical starting island, playable race selection, the first real combat encounter, and the first combat quest while retaining the existing NPCs, shops, gathering, progression and browser saves.

## Run locally

Serve the folder over HTTP rather than opening `index.html` directly.

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Run:

```bash
python -m http.server 8000
```

4. Open http://localhost:8000 in a modern browser.

An internet connection is needed to load Three.js from jsDelivr (with unpkg as a fallback).

## Controls

- **WASD / arrow keys** — move
- **Mouse** — rotate the camera (click the world to capture the mouse)
- **Space** — jump
- **Shift** — sprint while stamina remains
- **F** or **left mouse button** — sword attack
- **Q** — use the selected race's active racial skill (18-second cooldown)
- **E** — gather, speak with an NPC, board the boat, or interact with a nearby point of interest
- **C** — character sheet
- **J** — quest journal
- **I** — inventory
- **ESC** — release the mouse and close open panels
- **Character Studio** on the title screen — change name, appearance, race and Beastkin lineage

## Rebirth features currently in the build

### Sunhaven starting island
- Brighter blue sky, clearer daylight, saturated green grass, turquoise water and pale golden sand.
- Added village cottages, a small plaza feel and glowing crystal landmarks.
- Existing palms, rocks, bushes, instanced flowers, dock, trader stall, treasure shells, NPCs and boat remain.
- Existing regional discovery, NPC dialogue and shop systems are preserved.

### Playable races
The character creator offers ten selectable races: Human, High Elf, Forest Elf, Orc, Beastkin, Fairy, Dragonkin, Merfolk, Dwarf and Celestial. The character model receives race-specific visual traits such as pointed ears, tusks, beast ears/tail, fairy wings, dragon horns/tail, fins, dwarf beard and celestial halo. Beastkin can select Wolf, Fox, Cat, Rabbit or Bear lineage. Race selection is saved in browser storage.

Each race has a usable Q ability:
- Human — Adaptation: temporary weapon and movement boost.
- High Elf — Arcane Affinity: damaging arcane pulse and short damage boost.
- Forest Elf — Nature's Blessing: healing and brief protection.
- Orc — Warrior's Fury: temporary melee damage boost.
- Beastkin — Predator's Instinct: movement and damage boost.
- Fairy — Fairy Flight: short glide/float and movement surge.
- Dragonkin — Dragon's Breath: close-range area damage.
- Merfolk — Ocean's Grace: healing, stamina recovery and movement boost.
- Dwarf — Iron Resolve: brief damage reduction.
- Celestial — Radiant Pulse: area damage, healing and brief protection.

### First combat loop
- A sword is equipped on the player character.
- Use **F** or **left mouse** to attack nearby wild slimes.
- Four wild slimes patrol/chase and attack when close.
- Defeating slimes awards coins and XP; defeated slimes respawn.
- The **Slime Trouble** quest tracks defeats and pays a reward after three slimes.
- Player health, defeat recovery and racial defensive abilities are connected to the existing HUD.

### Existing RPG systems retained
- Character paths: Wayfarer, Ranger, Warden and Merchant.
- Character levels, XP, attributes and skill points.
- NPCs Mira, Calder and Tavi with dialogue and Tavi's rowboat repair quest.
- Quest journal, inventory, resource gathering, selling and upgrade shop.
- Rowboat boarding and steering.
- Character appearance, progression, resources and quest progress are saved with localStorage.

## Still planned / not yet implemented

This is an incremental overhaul, not the finished 32-section master plan. The following remain future work:
- A full world map and multi-island destination/travel system.
- Fully built Verdantwild, Coralreach, Emberpeak, Cloudspire and Crystalbloom islands.
- Elemental spell schools and weapon classes beyond the current starter sword.
- More enemy families, boss encounters and advanced enemy attack patterns.
- Full equipment/armour loot, equipping and rarity progression.
- Full animation sets, jump/landing polish, dodge/block and combat hit reactions.
- A full 3D rotatable race preview and deeper race-specific body rigs, outfits and customization.
- Ambient audio, per-island music and environmental soundscapes.

## Publishing with GitHub Pages

Open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub Pages publishing is a separate repository setting and has not been enabled by this code change.

## Verification status

- Both inline scripts pass JavaScript syntax parsing.
- Static checks found no duplicate HTML IDs and all direct `$('id')` references now resolve, except `skill-points-note`, which is created dynamically before use.
- The game has **not** had a full live-browser play-through in this environment. Race changes, combat feel, enemy damage, quest rewards, collisions, saves and frame rate still require hands-on browser verification. Do not treat syntax validation as a gameplay test.
