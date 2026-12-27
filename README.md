# Procedural Ruined Buildings

**A Blueprint + PCG generator of ruined buildings for Unreal Engine 5.9.**
Place one actor, set the style, size, damage and seed, and get a unique ruin with rooms, stairs, rubble, soot and loot points. No C++.

![Three building styles: wooden house, concrete block, brick house](images/cover.jpg)

> **Get it on Fab:** [FAB LINK COMING SOON](https://www.fab.com/)
>
> This repository holds the documentation only. The asset files are sold on Fab and are not included here.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Parameters](#parameters)
- [Loot points](#loot-points)
- [Bake to Static Meshes](#bake-to-static-meshes)
- [Make your own style](#make-your-own-style)
- [Technical notes](#technical-notes)
- [FAQ](#faq)
- [Support and license](#support-and-license)

## Features

- **Three styles in one actor:** brick house (1-4 storeys), concrete block (1-9 storeys), wooden house (1-2 storeys)
- **Damage from 0 to 100:** the same building, from intact to levelled
- **Seeds:** every seed gives a different building and a different collapse
- **Interiors:** rooms with doorways, stairs between storeys, collapsed floors
- **Walkable by design:** collapsed floors and rubble are kept clear of doorways and stairs
- **Fire damage:** adjustable soot on walls and rubble
- **Loot points:** spawn your own actor, or read the transforms
- **Bake tool:** turn a finished building into regular Static Meshes

**One building, damage 0, 42, 72 and 94**

![The same brick house at four damage levels](images/damage.jpg)

**The same settings, four different seeds**

![Four different ruins made with four seeds](images/seeds.jpg)

**Soot 0, 0.35, 0.65 and 1**

![The same concrete building at four soot levels](images/soot.jpg)

| Rooms | Stairs |
| --- | --- |
| ![Ruined rooms with partitions](images/rooms.jpg) | ![Broken wooden stairs](images/stairs.jpg) |
| **Concrete block with soot** | **Wooden house at high damage** |
| ![Burnt concrete facade](images/concrete_soot.jpg) | ![Collapsed wooden house](images/wooden_ruin.jpg) |

## Requirements

- Unreal Engine 5.9
- Plugins, both included with the engine:
  - **Procedural Content Generation Framework (PCG)**: required
  - **Editor Scripting Utilities**: needed for the bake tool

## Quick start

1. Open the project from Fab. To use the asset in your own project, enable the two plugins above and copy `Content/RuinedBuildings` into the `Content` folder of your project.
2. Drag `Content/RuinedBuildings/Blueprints/BP_RuinedBuilding` into your level.
3. Change the parameters in the **Details** panel. The building is rebuilt right away.

Two maps are included:

- `Maps/Demo_RuinedBuildings`: a street of ten buildings
- `Maps/Overview_RuinedBuildings`: every module in a labelled grid

![Demo street with three styles](images/street.jpg)

## Parameters

| Group | Parameter | Range | Default | What it does |
| --- | --- | --- | --- | --- |
| Building | Building Style | list | Brick House | Brick House, Concrete Block, Wooden House or Custom |
| Building | Custom Style | asset | none | Your own style asset, used when Building Style is Custom |
| Building | Floors | 1-4 / 1-9 / 1-2 | 2 | Storeys. The limit depends on the style: brick / concrete / wood |
| Building | Width | 2-8 | 3 | Width in 3 m modules |
| Building | Length | 2-8 | 4 | Length in 3 m modules |
| Building | Damage | 0-100 | 45 | 0 is intact, 100 is levelled |
| Building | Seed | any integer | 1 | Changes the layout and the collapse |
| Building | Window Density | 0-1 | 0.65 | Share of wall bays that get a window |
| Building | Build Roof | on / off | on | Builds the roof |
| Style | Interior Finish | list | Painted Walls | Bare plaster, painted walls or old wallpaper |
| Style | Glass Amount | 0-1 | 0.45 | Share of windows that still hold glass |
| Interior | Room Density | 0-1 | 0.6 | How many partitions split the storeys into rooms |
| Fire | Soot | 0-1 | 0 | 0 is clean, 1 is burnt out |
| Fire | Soot Radius | 1 = most of the building | 1 | Reach of the fire |
| Debris | Debris Amount | 0-2 | 1 | Rubble around and inside the building |
| Loot | Loot Amount | 0-1 | 0.5 | Share of undamaged rooms that get a loot point |
| Loot | Show Loot Markers | on / off | on | Shows the points in the editor. Always hidden in game |
| Loot | Loot Class | actor class | none | Actor spawned on every loot point when the game starts |

## Loot points

The yellow markers in the editor show where loot can appear. There are two ways to use them:

- **Simple:** set **Loot Class**. One actor of that class is spawned on every point when the game starts.
- **Custom:** read the `LootPoints` array from `BP_RuinedBuilding`. It holds world transforms for your own spawner.

## Bake to Static Meshes

Baking is optional. Use it when you want to edit a building by hand or move it to a project without the generator.

1. Give the building a clear name in the Outliner. The baked assets use this name.
2. Select one or more buildings.
3. Right-click and choose **Scripted Actor Actions > Bake To Static Meshes**.
4. Choose **Keep Original**. When it is on, the generator actor stays in the level, hidden. When it is off, the actor is deleted.

The result is saved in `/Game/RuinedBuildings/Baked`: one mesh per storey, plus a separate mesh for the glass. Loot points become Target Points with the tag `RuinLoot`.

Baking a large building can take a minute or more. Baking again under the same name replaces the earlier meshes.

## Make your own style

1. Duplicate one of the data assets in `Content/RuinedBuildings/Styles`.
2. Replace the meshes in its lists with your own. Several meshes in one list are picked at random.
3. Set **Building Style** to **Custom** and choose your asset in **Custom Style**.

Module rules:

- Grid: 300 x 300 cm, storey height 300 cm
- Walls: pivot at the bottom start corner, the wall runs along +X, outside is -Y
- Floors, stairs and collapsed floors: pivot in the centre of the 3 x 3 m bay

![All modules in the overview map](images/overview.jpg)

## Technical notes

- 201 modular meshes, plus demo props
- 43 textures: 42 at 2048 x 2048 and 1 at 1024 x 1024
- Nanite is on for all building modules except glass, which is translucent
- Repeated modules are drawn as instances
- Collision is included
- Lighting: the project uses Lumen and Virtual Shadow Maps
- Soot uses vertex colour. If you replace vertex colours, the soot pattern changes

## FAQ

**Can I change a building while the game is running?**
The generator is made for use in the editor. Changing buildings during play is not a tested workflow.

**The rubble did not refresh after my script changed several values.**
Change **Seed** once. This rebuilds the rubble.

**Do I have to bake the buildings?**
No. Buildings work in game without baking.

**How do I hide the yellow markers?**
Turn off **Show Loot Markers**. They are never visible in game.

**Was AI used to make this asset?**
Yes. The models, textures, Blueprints and this documentation were made with an AI assistant.

## Support and license

- Questions and bug reports: open an issue in this repository.
- The asset is licensed through Fab. See the license on the Fab product page.
- The text and images in this repository describe the product. All rights reserved.
