# IRONVOID: Total Extinction — 2D

Independent 2D adaptation of [MechSim](https://github.com/I-Am-Christian/MechSim). The campaign screens, star systems, factions, economy, conquest, research, logistics and calendar are copied from the original game. The combat runtime has been replaced with a lightweight HTML Canvas 2D battlefield. The original repository is unchanged.

## Play
Serve this repository root with any static HTTP server (for example `python -m http.server 8000`, then visit `http://localhost:8000`). To publish with GitHub Pages, select the main branch and root folder under Settings → Pages. No external graphics library is required for the 2D campaign.

## Tactical controls
- WASD / arrow keys: move the selected unit.
- Mouse: aim; left click or hold to fire; click friendly unit to select.
- Drag: box-select units. Right click: issue a movement order.
- 1: follow. 2: hold. 3: attack. Tab: switch unit.
- Mouse wheel or +/−: zoom. Click minimap: pan.
- X: extract at the green zone after completing objectives.

Human factions field mechs, tanks and infantry; Hive factions field biological units. Individual vehicle crew health, accuracy and experience are saved. Mission objectives, resources and conquest results feed into the existing campaign settlement logic. Campaign saves use a separate localStorage key from the 3D edition.

## Prototype scope
The 2D combat engine uses simplified terrain, collision, projectile, vehicle-health, AI and objective models. It does not yet replicate every 3D subsystem (dismounting, detailed component damage, jetpacks, weather, cave transitions, audio, advanced boss AI or optional 3D extensions). The classic RTS sandbox is copied separately. Live browser and deployment testing remain outstanding.
