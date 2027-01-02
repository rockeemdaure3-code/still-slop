# Isle of Fortune: Rebirth — Fantasy Island RPG

A browser-based 3D fantasy island RPG built on the existing Three.js foundation. Rebirth focuses on a brighter tropical starting island, selectable fantasy races, a starter combat loop, NPC quests and meaningful rewards while retaining the existing character progression, shops, gathering and rowboat.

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
- **F** or **left mouse button** — directional basic slash
- **R** — heavy slash (uses stamina)
- **Ctrl** — dodge (short invulnerability window; uses stamina)
- **Hold B** or **right mouse button** — block (reduces incoming damage and drains stamina)
- **Q** — use the selected race's active racial skill (18-second cooldown)
- **E** — gather, speak with an NPC, board the boat, or interact with a nearby point of interest
- **C** — character sheet
- **J** — quest journal
- **I** — inventory
- **ESC** — release the mouse and close open panels
- **Character Studio** on the title screen — change name, appearance, race and Beastkin lineage

## Rebirth features currently in the build

### Sunhaven
- Bright blue sky, clearer daylight, saturated green grass, turquoise water and pale golden sand.
- Added colourful village cottages, small plaza details and glowing crystal landmarks.
- Existing palms, rocks, bushes, instanced flowers, dock, trader stall, treasure shells, NPCs and rowboat remain.
- Existing regional discovery, shop, class paths, XP, attributes and browser save are retained.
- UI restyled with warm parchment, forest-green and gold fantasy colours.

### Ten selectable races
Human, High Elf, Forest Elf, Orc, Beastkin, Fairy, Dragonkin, Merfolk, Dwarf and Celestial are available in the character creator. The in-world character receives race-specific visual features such as pointed ears, tusks, beast ears/tail, fairy wings, dragon horns/tail, fins, dwarf beard and celestial halo. Beastkin can select Wolf, Fox, Cat, Rabbit or Bear lineage. Race and appearance are saved in browser storage.

Each race has a usable Q skill:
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

### Starter combat and quest loop
1. Speak with **Mira** in Sunhaven and accept **Slime Trouble**.
2. Explore the inland paths and fight the wild slimes.
3. Use directional basic slashes (**F / left mouse**) or heavy slashes (**R**). Dodge with **Ctrl**, block by holding **B / right mouse**, and use your race skill with **Q**.
4. Defeated slimes award coins and XP, show a health bar during combat, and drop a glowing Slime Core on the ground.
5. Walk over the core to collect it. Collect three cores and defeat three slimes.
6. Return to Mira and turn in the three cores for **100 coins and 90 XP**.

The quest is explicitly accepted and turned in through dialogue; it no longer silently auto-completes just because the player has defeated enough enemies. Slimes pursue the player, attack at close range, stagger when hit and respawn after defeat. A player's block reduces incoming damage while draining stamina, and a dodge provides a short invulnerability window.

### Existing RPG systems retained
- Character paths: Wayfarer, Ranger, Warden and Merchant.
- Character levels, XP, attributes and skill points.
- NPCs Mira, Calder and Tavi with dialogue and Tavi's rowboat repair quest.
- Quest journal, inventory, resource gathering, selling and upgrade shop.
- Rowboat boarding and steering.
- Character appearance, race, progression, resources and quest state saved with localStorage.

## Still planned / not yet implemented

This is an incremental overhaul, not the finished master plan. Future work includes:
- A complete world map and multi-island destination/travel system.
- Fully built Verdantwild, Coralreach, Emberpeak, Cloudspire and Crystalbloom islands.
- Elemental spell schools and additional weapon categories beyond the starter sword.
- More enemy families, unique bosses and advanced enemy attack patterns.
- Full equipment/armour loot, equipping and rarity progression.
- Full animation sets, dodge/block animation polish, hit reactions and race-specific movement.
- A fully 3D rotatable race preview and deeper race-specific body rigs, outfits and customization.
- Ambient audio, per-island music and environmental soundscapes.

## Publishing with GitHub Pages

Open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub Pages publishing is a separate repository setting and has not been enabled by these code changes.

## Verification status

- The two inline JavaScript scripts pass syntax parsing.
- Static checks found no duplicate HTML IDs or missing direct `$('id')` references.
- Static checks found one keydown, keyup, mousedown and mouseup handler (no duplicate combat input handlers).
- A full live-browser play-through has not yet been completed in this environment. Race selection, melee timing, enemy collisions, core collection, quest turn-in, save persistence and frame rate still require hands-on browser verification. Do not treat syntax validation as a gameplay test.
