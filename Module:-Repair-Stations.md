**Repair Stations** is a module provided in Cartographer. It adds an interactable device which can be used to repair items like an anvil. The station will fully repair items in exchange for XP Levels, Lapis Lazuli, and base materials of the item. (With increasing costs the more times it is repaired.)

***

# Getting Started
To get started with Repair Station the mapper can type:
`/trigger give_dev_box`
to give them the Repair Station dev box (as well as other installed dev boxes). The Repair Station dev box contains the placeable Repair Station and Tesseract items, as well as Repair Station upgrades.

You can place a Repair Station and a Tesseract with these. Only one can exist at a time in the world and placing a new one will delete the old one. (You will have to place the Tesseract twice if one already exists due to an unfixable MC bug, once to delete the old, and once to place the new one. In order to delete the chunks must be loaded of the previous station).

# Using a Repair Station
To use a Repair Station, right click on the repair station with a damaged item (only items with durability that are damaged can be repaired) or an upgrade to either repair or upgrade the station.

Once given an item, the station will show the required levels, lapis, and materials required to repair the item.

Left click on the station will attempt to repair the item. The item is only repaired if the clicking player has the repair materials in their inventory. Exact levels are taken from the player in XP amounts, not in total number of levels.

Right clicking will return the item to the player unrepaired.

Once repaired, the XP and Lapis cost will increase by 50% of the current cost. The material cost will never increase. After enough repairs, the repair station will consider an item "Too Expensive" and be unable to repair it. The Repair station considers values above 50 Levels and 25 Lapis Lazuli too expensive.

_These max values can be changed by changing the $xp_maximum and $lapis_maximum ca.repair_station fake player scores._


Items with no specified costs will have a default cost of 8 Levels, 4 Lapis Lazuli, and 2-4 of the Material it is made of.

# Repair Tesseract
The Repair Tesseract is an additional station that will store the players items that reach 0 durability. When an item the player is using would break, the player receives a chat notification instead and the item is sent to the Repair Tesseract. The item can be purchased here for a small cost of the materials the item costs to repair. It will be bought at its lowest durability and can then be repaired at the Repair Station.

The Tesseract is active regardless of if it is in the world or not, but can be disabled via this command.
`/scoreboard players set $no_tesseract ca.gamerule 1`
The Tesseract only activates and begins to work for a player once they walk within 7 blocks of it at least once.

# Repair Station Upgrades
There are 4 upgrade items for Repair Stations. These upgrades will improve various stats of the Repair Station. The items can be obtained by using `/trigger give_dev_box` and there are 4 Upgrade Items. Each can be used on a repair station 4 times. The Repair Station can only be reset by deleting and recreating the Repair Station.

### Mending Moss
Mending Moss reduces the XP cost of the Repair Station by 10% per upgrade.

### Sulfur Simulacrum
Sulfur Simulacrum grants a 10% chance for a repair to be "free". This means that the Repair has no material cost. (XP is unaffected.)

### Repairing Runes
Repairing Runes grant a 10% chance for a Bonus Repair. (This means that the Repair does not increase the XP or Lapis cost of the item.)

### Absorbent Amethyst
Absorbent Amethysts grant a one time +5% Max Durability to the item. This happens the first time the item is repaired by a Repair Station affected by Amethysts. If more Amethysts are later added to the station, the item will NOT gain any additional durability, it will retain the first modified maximum it has.

# Custom Repair Recipes
An item can be given a custom repair material to be repaired with in the repair station. This can be done in the minecraft:custom_data component with the custom_repair field.

An example of a give command with this field is detailed here: `/give @s golden_sword[minecraft:custom_data={custom_repair:{material:"diamond",amount:2}}]`

`material` is the material used to repair. `amount` is the amount of material cost per item.

The following materials can be used as materials: `wooden`, `stone`, `golden`, `iron`, `diamond`, `netherite`, `leather`, `chain`, `turtle_scute`, `armadillo_scute`, `membrane`, `string`, `quartz`, `redstone`, `amethyst`, `copper`, `emerald`, `warped`, `carrot`, `prismarine`, `breeze_rod`, `ink`, `ender`, `gunpowder`, `glowstone`, `blaze_powder`, `blaze_rod`, `slime`, `magma`, `star`, `echo`, `shulker`.

Some of these are abbreviated names for their resources:
- membrane -> Phantom Membrane
- warped -> Warped Fungus
- ink -> Ink Sacs
- ender -> Ender Pearl
- glowstone -> Glowstone Dust
- slime -> Slimeball
- magma -> Magma Cream
- star -> Nether Star
- echo -> Echo Shard
- shulker -> Shulker Shell

# Repair Anvils
Repair Station changes the functionality of vanilla anvils. When an anvil is right clicked, instead of bringing up its normal GUI, it instead brings up 6 buttons on the top of the anvil that can be left clicked. Left Clicking an option will break the anvil and fully repair the item in that slot of the player. This is a bonus repair (meaning repair costs are not increased) and it is portable, as the anvil can be picked up and taken with the player. Additionally, swapping the item slot of an item in the inventory with an anvil will consume one anvil from the stack and repair the item.

# Modified Vanilla Crafting Recipes
Repair Stations modifies the crafting recipe of Chain blocks to make Chains cost 3 Iron Nuggets instead of 1 Iron Ingot and 2 Iron Nuggets. This is so they can serve as the repair station material for Chainmail armor without costing more to repair than traditional Iron Armor.

The original chain recipe is updated to be the same pattern, but 3 iron nuggets in a line crafting 1 chain block. You can also craft 3 iron ingots in the same pattern to make 9 chains, and uncraft chain blocks into iron nuggets.
