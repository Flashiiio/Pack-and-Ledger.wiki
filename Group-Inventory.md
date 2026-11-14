🇩🇪 [Deutsche Version](Gruppen-Inventar)

The group inventory brings together the supplies of player characters and accompanying stores in a window available to everyone. Items remain in their respective inventories. The window opens from the token controls. The standard character sheet also has a tile next to the containers.

- **Overview:** Calculates how many full days food and water will last based on the configured daily requirements. It also shows counts of other supplies, such as torches or lamp oil. To track another kind of item, the GM drags a matching item onto *Track an item*.
- **Characters:** Shows how much food, water and other tracked supplies each character carries.
- **Stores:** Shows the contents of actors the GM has marked as stores in their sheet header, such as a wagon. A switch in the group inventory determines whether a store accompanies the group. Stores left behind do not count toward available supplies; players cannot change, deposit or withdraw anything in them. The GM can still edit them.

Items are sorted by category: water, food, potions, poisons, scrolls, trinkets, ammunition, weapons and other items.

The module recognizes food and water as consumables of type "food" with the property "Nutritious" (food), "Hydrating" (water) or both. With older dnd5e versions, the subtype "food", "water" or "both" counts instead. For consumables and loot items, it also checks the name patterns in the settings.

For items with charges, the module counts the remaining charges across the entire stack; otherwise, it counts quantity. For example, five full waterskins with four pints each provide 20 pints of water.

Food is consumed in half rations: if a character eats only half a ration, the module remembers the partly eaten ration and deducts it only once the second half has been eaten. The group inventory then shows the supply as, for example, 2.5 rations.

When individual waterskins in a stack are emptied, the module separates the empty ones from those still containing water. Empty waterskins remain in the inventory. The GM can refill them using *Refill waterskins* in the group inventory overview, or a single one with *Refill* in its context menu. Waterskins that are containers (dnd5e 2024) are filled up with pints of water. This applies to characters and stores with the group; refilled stacks are merged again.

**Magic sources** also count toward the calculation of remaining supply days. When allocating supplies during a rest, the following applies with the default daily requirements:

- An *Alchemy Jug* provides either half a ration each for up to five people per day or a full day's water each for up to 16 people per day.
- A *Tankard of Plenty* provides a day's water for up to two people per day. Its holder is served first.

Daily use resets at dawn according to Foundry's world time. Calling a long rest with the *New day* option also makes magic sources available again. The supply forecast assumes that Alchemy Jugs provide whichever food or water is needed each day.

![Group Inventory](images/group-inventory.png)

![Group Inventory](images/group-fund.png)

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

| Setting | Default | Description |
| --- | --- | --- |
| **Group provisions** | On | Shows the group's food and water (button in the token controls) and lets characters eat and drink from it during a long rest. |
| **Take automatically at a rest** | On | Applies when a player starts a long rest on their own: whatever is missing is taken from the group's provisions without asking. Off: the player chooses in a dialog. At a rest the GM calls, the group shares out the meals together. |
| **Food per day** | 1 | Rations a character needs a day. |
| **Water per day** | 4 pints | Pints of water a character needs a day (a waterskin holds 4). |
| **Food (name)** | `^(rations?\|ration \(1 day\)\|tagesration\|ration\|proviant\|reiseproviant)\b` | Items whose name matches this regular expression count as food. |
| **Water (name)** | `^(waterskin\|water \(pint\)\|wasserschlauch\|wasser)\b` | Items whose name matches this regular expression count as water. |
