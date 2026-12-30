# Equinox: Redone v1.0

[Download v1.0](https://github.com/RetchERez/Equinox-Redone/releases/tag/v1.0) · [View the 12-second GIF](https://github.com/RetchERez/Equinox-Redone/releases/download/v1.0/Equinox-Redone-v1.0-Preview.gif)

The download contains BPS and IPS patches for a clean US copy of the game.

Glendaal spends one tick from his life meter on a hit, flashes, and has 90 active frames of immunity, about 1.5 seconds at NTSC speed. He can move, jump, and fight during that window. A hit with one tick left spends it and gives the same chance to escape. The next unprotected hit uses the original defeat sequence.

The red ghost in Ghost Ship room 07-1B now returns on re-entry so its crate can be used to reopen the way back toward the lower deck. The change applies when loading an existing save that already records the room as cleared.

## Dungeon automap

Press **Start** inside a dungeon to pause and open the isometric map. Press **Start** again to resume. Gold marks the current room, cyan marks visited rooms, and cool gray marks unexplored rooms. The map uses each room's footprint and the original paired door positions. Walls separate neighboring rooms. A shared wall opens at an actual mapped doorway. Stacked or non-planar sections can appear apart.

The original save flow records map visits with your save slot. Older saves begin collecting map data when first used with this patch. Visiting a room adds it to the map, including when you revisit an area from an older save.

## D-pad rotation

While the dungeon map is open, press **X** to switch between **Original** and **Rotated**. The label shows your choice. This setting follows the native save slot.

| Press in Rotated mode | Original dungeon movement input sent |
| --- | --- |
| Up | Right |
| Right | Down |
| Down | Left |
| Left | Up |

Action buttons, inventory navigation, and the overworld use their usual controls.

## Inventory

The **Select** inventory uses navy panels, soft white lettering, and a lighter blue selection highlight. The life and magic meters retain their original red and green. The panels use their own colors while the inventory is open.

## Landing shadow

Glendaal's original walking shadow keeps its size and shape and is now solid black. In the air, a 20-pixel-wide black landing shadow marks the highest floor or platform below him and drops to the floor as he clears a platform edge. Traps can still hurt Glendaal. The marker uses two on-screen sprite entries and a spare tile pair. It is skipped if those entries or tiles are unavailable.

## Apply

Extract the clean US retail `Equinox (USA).sfc` first. It is 1,048,576 bytes with CRC32 `96A4D1C0`. Apply either the BPS or IPS file to a clean copy. The two formats produce the same ROM. Use the same save with your patched copy if you want to resume an existing file.

## Testing

Mesen 2.2.1 headless checks used prepared saves to open the map and resume play in all eight dungeons. Additional checks covered visited and unvisited rooms, the current-room highlight, tile memory restoration, native save and reload, all 16 directional input masks, and the landing shadow. Layouts use the ROM’s room extents, blocked floor sections, and paired door offsets. The map is an overview and omits objects, traps, and elevations inside each room. Original hardware and a full campaign were outside this test pass.


Base file SHA-256 `cfd666f0bbabec59613d9fe189db7d0a060a78047bc084c0c365840769047bf2`

Patched file SHA-256 `c146c936c5a2312f50e499cf5c28f888a2e84b77b5cc48514e50e93a697d0f19`

## Screenshots

![Map](screenshots/map.png)
![Inventory](screenshots/inventory.png)
![Landing Shadow](screenshots/landing-shadow.png)
![Damage Recovery](screenshots/damage-recovery.png)

![Walking shadow](screenshots/walking-shadow.png)

See the [legal notice](LEGAL.md).
