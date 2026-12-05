# Conveyor.io — Factory Warfare

A single-page factory-building survival game. Build miners, smelters, assemblers and conveyor lines, survive five two-minute rounds, and out-profit a rival factory in a live market.

**Play online:** https://muammar-rafiqi.github.io/conveyor.io/

The game is a self-contained `index.html` plus the pixel-art assets it uses. It does not need a build step. It is published on GitHub Pages from the `main` branch.

## Run it

The default asset loader uses relative `./assets/` paths, so any static file server works:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

You can also open `index.html` directly in a browser. Running through a local server is recommended so the Kenney Future display font and the in-game asset picker behave consistently.

## Controls

| Input | Action |
| --- | --- |
| Drag with Belt `1` | Draw conveyor lines, corners auto-route |
| `2`–`7` | Select Splitter, Silo, Miner, Smelter, Assembler, Generator |
| `R` | Rotate the selected building / facing |
| `U` | Upgrade tool |
| `X` / Right-click | Demolish (75% refund) |
| `Q` / click a machine | Inspect, swap recipes, toggle silo mode |
| `Enter` | Restart after a game over |

## Asset packs

The game ships with a curated subset of the supplied packs in `assets/`:

- **Workshop & Factory Pixel Tileset** — conveyors, machines, floor tiles, crates, generator, container.
- **Pixel Ores & Resources Pack** — iron, copper, silicon (diamond) and gold ore sprites.
- **Game-Icons SVGs** — item, tool and category icons (recoloured to the game palette).
- **Kenney UI Pack: Space Expansion** — panel frame, crosshair and Kenney Future display font.
- **Kenney Input Prompts** — keyboard keycaps for the build dock.

The **ASSETS** button opens the Asset Manager. It shows which packs are loaded and includes a visual sprite picker for every building, floor and ore slot. Dropping any of the original `.zip` packs onto the page auto-detects and loads it. The full Workshop tileset (120 tiles) becomes available in the picker once its zip is dropped.

### Credits & licences

Assets remain the property of their creators and are included as part of this game:

- Workshop & Factory Pixel Tileset by **PT Diip Selamanya** — commercial use allowed; the tileset files may not be resold or redistributed as an asset pack.
- Pixel Ores & Resources Pack — free and commercial use; not for redistribution as an asset pack or for AI/ML training.
- Icons from **Game-icons.net** (CC BY 3.0) — attribution required.
- **Kenney** (Tiny Factory, Sci-Fi RTS, UI Pack: Space Expansion, Input Prompts) — CC0.

The source `.zip` archives are intentionally not committed; only the assets used by the game are included.

## Project layout

```
index.html            Game shell, simulation, rendering and asset manager
assets/buildings/     Belt, splitter, silo, miner, smelter, assembler, generator, sell dock
assets/floors/        Coast, mid-island and centre-zone floor tiles
assets/ores/          Iron, copper, silicon and gold ore
assets/icons/         Recoloured item/tool/category SVG icons
assets/keycaps/       Keyboard prompt images
assets/ui/            Panel frame, crosshair, display font, favicon
```
