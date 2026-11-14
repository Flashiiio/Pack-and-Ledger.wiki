🇩🇪 [Deutsche Version](Behälter)

- When stowing items, Pack & Ledger checks the weight and item count limits configured on the container. Increases to the quantity or weight of items already inside are checked too. A limit of 0 means unlimited capacity.
- Nested containers and their contents count toward capacity. The module also checks the limits of parent containers. The "weightless contents" property is respected when calculating weight.
- Ammunition containers hold only their ammunition. A quiver holds up to 20 arrows, a crossbow bolt case up to 20 crossbow bolts. A Quiver of Ehlonna has three compartments, usable at the same time: 60 arrows, bolts or similar ammunition, 18 javelins or similar, and 6 long weapons such as bows, spears or quarterstaffs. Its contents weigh nothing, so it weighs 2 lb however full it is. Arrows and crossbow bolts go only into these containers, not into a backpack or any other container. Ammunition containers can never be overfilled, so they never tear. They are worn on the body and cannot be stowed in a backpack or another container.
- The module provides additional containers in the world compendium "Pack & Ledger Containers": needle case (blowgun needles), sling bullet pouch (sling bullets), ammunition pouch (firearm bullets), dart case (darts), javelin quiver (javelins) and throwing knife sheath (throwing knives and daggers). Each accepts only its designated ammunition. Its capacity sets the maximum quantity and can be changed by the GM. Whether they are used is up to the GM: sling bullets, needles, darts and the like may still go into any container.
- Waterskins hold only water (such as "Water (Pint)"), and no more than their capacity of 4 pints. They can never be overfilled, so they never tear. The GM can refill a single waterskin with *Refill* in its context menu in the inventory.
- By default, the module prevents overfilling. Optionally, overfilling can be allowed with a configurable risk: exceeding capacity may tear the container. This requires the character to have a token on a scene and a GM to be logged in. The items inside are then scattered around the token as item piles. Before overfilling, the player is asked to confirm and warned that the container may tear.
- Torn containers cannot hold additional items. Use *Repair container* in the item's context menu to make them usable again.

![Containers](images/containers.png)

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

| Setting | Default | Description |
| --- | --- | --- |
| **Enforce container capacity** | On | Prevents stowing items if this would exceed a container’s weight or item count limit. Parent containers are checked too. Waterskin and ammunition container rules apply regardless of this setting. |
| **On overfill** | Block | "Block" rejects storing the item. "Overfill with tear risk" allows it with a warning. Each time something is stored in an overfilled container it may tear, scattering all of its contents on the map around the token. |
| **Maximum overfill (%)** | 0 % | Maximum percentage by which capacity may be exceeded, including in "Overfill with tear risk" mode. 0 = no limit. |
| **Tear risk factor** | 1 × | Tear chance in % = overfill in % × factor. With factor 1 a container overfilled by 25% tears with a 25% chance and always tears at 100% overfill or more. |
| **Ammunition containers hold only their ammunition** | On | A quiver holds only arrows (up to 20); a crossbow bolt case holds only bolts (up to 20). A Quiver of Ehlonna can hold 60 arrows, bolts or similar ammunition, 18 javelins or similar items, and 6 long weapons such as bows, spears or quarterstaffs at the same time. Its contents are weightless. Arrows and crossbow bolts must be stowed in one of these suitable containers. The module’s additional ammunition containers also accept only their designated ammunition; using them is optional. All ammunition containers are worn on the body, cannot be stowed in other containers and cannot be overfilled. They therefore never tear. |
