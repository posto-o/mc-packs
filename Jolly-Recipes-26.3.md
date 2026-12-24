# Jolly recipes · Java 26.3

The current release uses Fabric API and [Jolly Items rc.19](Jolly-Items-26.3.jar) on the dedicated server. Players can use vanilla clients. Put the JAR in the server’s `mods` folder.

Replace the old combined Jolly datapack and the separate Jolly recipe command pack with [Disc Crafting](Jolly-Disc-Crafting-26.3.zip) and [Disc Lengths](Jolly-Disc-Lengths-26.3.zip) in the world’s `datapacks` folder. Leave both ZIPs intact. The mod handles dice rolls and provides `/function jolly:give_recipes`.

Set the server resource pack URL to the raw download of [Jolly Resources](Jolly-Resources-26.3.zip) and update the SHA-1 at the same time. Restart the server after installing the full set.

Resource pack SHA-1 `8118c40c65b0fb04a1f7c9c3ae5cade631e9000b`

Dice now use the red and purple texture. The Core of Desire uses the blue texture. Dice and compressed materials are Rare. The Core and Cruxmotion are Common. Disc 5 retains vanilla rarity. Existing stacks may retain their original item data.

## Compressed materials

Fill all nine slots with the same type of **block** to get one compressed item. Craft it by itself to recover the nine blocks. Pick up the material or its block to discover the compression recipe.

| Input | Output |
| --- | --- |
| 9 diamond blocks | 1 Compressed Diamond |
| 9 lapis lazuli blocks | 1 Compressed Lapis |
| 9 redstone blocks | 1 Compressed Redstone |
| 9 emerald blocks | 1 Compressed Emerald |

## Dice and Core of Desire

Pick up TNT or obsidian to discover this recipe. Leave the corners empty.

| Left | Middle | Right |
| --- | --- | --- |
| — | Obsidian | — |
| Obsidian | **TNT** | Obsidian |
| — | Obsidian | — |

Right-click with Dice in either hand. Each use consumes one die and announces your name and result to everyone. There is no added cooldown. Each number from 1 through 5 has a 19.2% chance. A **6** has a **4%** chance and gives you one **Core of Desire**.

## Cruxmotion

Pick up any of the nine ingredients to discover this recipe. Each craft makes one Cruxmotion.

| Left | Middle | Right |
| --- | --- | --- |
| Sweet berries | Dandelion | Poppy |
| Carrot | **Wither rose** | Potato |
| Wheat | Sugar cane | Beetroot |

## Music Disc 5

This recipe unlocks immediately. You need four Cruxmotions, one of each compressed material and one Core. This replaces the old compass recipe and the nine-fragment recipe.

| Left | Middle | Right |
| --- | --- | --- |
| Cruxmotion | Compressed Diamond | Cruxmotion |
| Compressed Lapis | **Core of Desire** | Compressed Redstone |
| Cruxmotion | Compressed Emerald | Cruxmotion |

## Head textures

The item models use both head layers of the supplied skins. The seven items stack to 64 and cannot be placed as blocks.

[Diamond](https://namemc.com/skin/4c64f1b8f95ea169) · [Lapis](https://namemc.com/skin/ad30d1f97bd7b4c7) · [Redstone](https://namemc.com/skin/157e4ebb7160dbb6) · [Emerald](https://namemc.com/skin/06b6d68a1744f951) · [Dice](https://namemc.com/skin/e27ecc3aa20dc503) · [Core of Desire](https://namemc.com/skin/9262bd1f8ba107cd) · [Cruxmotion](https://namemc.com/skin/efa6b465c6bac12b)
