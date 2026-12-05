# Groundcraft Demo

Windows demo of **Groundcraft**, an automatic landscape material with runtime paint for Unreal Engine 5.6 to 5.8: grass, dirt, slope, rock, cliff and snow placed by the shape of the ground, and trails, craters and snow painted while the game runs. The demo is a Shipping build with UE 5.8.

**Download:** [Groundcraft_Demo_Win64.zip](https://github.com/filipetessaro/groundcraft-demo/releases/latest/download/Groundcraft_Demo_Win64.zip) (311 MB).
Windows 64-bit, DirectX 12. No engine needed.

Unzip it anywhere and run `GroundcraftDemo.exe`. The first time it opens, it can take longer to prepare its shaders.

The map is a 1 km landscape. Nothing on it was painted by hand except a trail and a few patches: every other layer comes from slope, height and noise.

| Key | What it does |
|---|---|
| 1 to 4 | Realistic, Stylized, Realistic with relief, Stylized with relief |
| WASD, mouse | Fly, look |
| E, Q | Up, down |
| Left mouse | Paint a crater where you look |
| Right mouse | Paint snow where you look |
| C | Clear the paint |
| H | Hide the help |
| Esc | Quit |

Fly low over the grass and you wear a trail into it. That trail and the craters are the plugin's runtime paint, the same one that replicates to every player in a multiplayer game. `DEMO_HOW_TO_PLAY.txt` in the zip has the controls. The demo is single player.

Textures from Poly Haven (CC0).

Documentation: https://apps.tessaroapps.com/groundcraft/docs/

Support: contato@tessaroapps.com
