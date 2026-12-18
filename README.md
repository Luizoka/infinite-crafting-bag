![Infinite Crafting Bag](docs/cover.png)

# Infinite Crafting Bag

A mod for **The Binding of Isaac: Repentance+** that turns the Bag of Crafting into an ingredient stash with a recipe book.

Normally the bag holds eight pickups and crafts whatever those eight happen to make. With this mod, every ingredient you pick up goes into a stock with no size limit. When you want an item, open the catalog, see every item your current stock can make, choose one, and hold **Q** to craft it.

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3838722180) · Requires [REPENTOGON](https://repentogon.com/)

## Features

- **Unlimited ingredient stock** per player, saved with your run.
- **Recipe catalog** listing the items you can craft right now, with the recipe for each one.
- **Search by name** (case and accent insensitive).
- **Filters** for unlock status and item quality (Q0–Q4).
- **Uses the game's own recipe logic**: results come from REPENTOGON's `CalculateBagOfCraftingOutput`, so they match what the real bag would make in the current run.
- **Works with any character** that has the Bag of Crafting, and with co-op (switch players with **P**).

## Requirements

- The Binding of Isaac: Repentance+
- [REPENTOGON](https://repentogon.com/)

## Installation

**Steam Workshop:** subscribe on the [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3838722180).

**Manual:** copy this folder into the game's `mods` directory, keeping the folder name `infinite-crafting-bag`.

## How to use

1. Pick up ingredients as usual. They go into the stock instead of filling the bag.
2. Press **I** to open the catalog.
3. Pick an item and press **Enter**. The catalog closes and the recipe shows up in the normal crafting HUD. Nothing is spent yet.
4. Hold **Q** for 1.2 seconds to craft. Eight ingredients are removed from the stock and you get the item.

To craft again, select a recipe again. **Backspace** cancels a selected recipe without spending anything.

### Controls

| Key | Action |
| --- | --- |
| **I** | Open / close the catalog |
| **↑ / ↓** | Move through the list (hold to repeat) |
| **Page Up / Page Down** | Jump through the list |
| **Enter** | Select the highlighted recipe |
| **S** | Search by name (Enter confirms, Escape cancels) |
| **R** | Unlock filter: unlocked → all → locked |
| **Q** (in the catalog) | Quality filter: all → 0 → 1 → 2 → 3 → 4 |
| **Tab** | Switch between the item list and your ingredient stock |
| **P** | Next player with the Bag of Crafting |
| **Q** (hold, outside the catalog) | Craft the selected recipe |
| **Backspace** | Cancel the selected recipe |
| **Escape** | Close the catalog |

Controls are keyboard only for now. The in-game text is in Portuguese.

## Screenshots

| Recipe catalog | Ingredient stock |
| --- | --- |
| ![Catalog listing craftable items](docs/screenshots/interface.png) | ![Ingredient stock](docs/screenshots/inventory.png) |
| **Recipe selected** | **Crafting** |
| ![Selected recipe in the crafting HUD](docs/screenshots/selected-item.png) | ![Holding Q to craft](docs/screenshots/crafting-item.png) |

## How it works

The game has no list of "all recipes". It can only answer "what do these eight ingredients make?". So the mod builds every unique combination of eight from your stock and asks the game about each one, keeping the first recipe found for each item.

That search runs a little at a time so the game doesn't stutter: faster while the catalog is open, slowly in the background while it's closed. The catalog header shows the progress (`Combinacoes: 782/782`). It stops at 50,000 combinations, so with a very large and varied stock the list can be incomplete; the header tells you when that happens.

The mod never loads ingredients into the real bag. When you craft, it checks the recipe again, removes the eight ingredients from the stock, saves, and gives you the item.

## Known limitations

- The native crafting animation and some special Bag of Crafting interactions are not reproduced.
- The selected recipe is cleared when you quit and Continue. Your stock is kept.
- If the real bag already has ingredients in it, the mod won't prepare a recipe.
- The **locked** filter only shows locked items that your stock could make. It isn't a full list of locked items.
- Other mods that change item pools, item delivery or input may conflict. `[RGON] (BETA) Tainted Cain Rework` has its own crafting system and hasn't been tested together with this one.
- If the game closes in the middle of a craft, the mod refunds ingredients when it knows the item wasn't given. If it can't tell, it shows a warning and doesn't refund, to avoid duplicating items.

## Development

```
scripts/
  capture.lua       picks up ingredients as they enter the bag
  storage.lua       per-player stock and save data
  recipes.lua       enumerates unique 8-ingredient combinations
  catalog.lua       runs the search against the game and caches results
  catalog_ui.lua    catalog screen and controls
  catalog_input.lua keyboard polling with key repeat
  crafting.lua      recipe selection, hold-to-craft and delivery
```

Tests mock the Isaac API and run with Lua 5.3+ from the project root:

```
lua tests/catalog_spec.lua
lua tests/catalog_ui_spec.lua
lua tests/storage_catalog_spec.lua
lua tests/crafting_spec.lua
```

They don't cover HUD rendering or real recipe results, so changes still need testing in game. Debug output is printed to the console and log with the `[ICB DEBUG]` and `[ICB CRAFT]` prefixes.

The cover image source is in `docs/cover-source/` (HTML + real screenshots).
