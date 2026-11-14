🇩🇪 [Deutsche Version](Gegenstandshaufen)

- Physical items such as equipment and consumables can be dragged onto the map. They form a new item pile or are added to an existing one. Players can only move items from inventories they own or piles within reach.
- Players open a pile only when their character stands within the configured reach. If the character moves away, the window closes.
- Characters within the configured reach can pick up individual items, whole stacks or the entire contents, as far as the inventory rules allow. The GM is exempt from the reach check.
- Coins can also be dropped and picked up. They can be placed into or taken out of containers while those containers are in a pile.
- Coins lying in an item pile can be shared out equally among the group's player characters with one click, denomination by denomination. What cannot be shared out equally goes to the character who shares them out. A preview shows who gets what before anything changes. The other players are told in the chat what they received.
- Empty piles are deleted automatically by default. Chests with a configured lock remain even when empty. Automatically generated pile names do not include quantities.

**Hidden piles** can be discovered within the configured search range with a sufficiently high Perception check. By default, passive Perception is also checked when a player-owned token moves. A discovered pile becomes visible to everyone. When the GM moves a pile, players do not see its movement ruler.

**Locked chests** can be opened with a matching key in the inventory or a successful thieves' tools check. The GM sets the matching key's name and the difficulty class. A Mystery Key has a 5% chance of success and is consumed on success. Each character can try it once per lock; locking the chest again resets these attempts.

**In the pile window**, the GM can:

- rename the pile, for example to "Suspicious sack";
- hide or lock the pile and set its coin balance;
- mark items as unidentified so players only see their unidentified name and description.

A button in the token controls also lets the GM place a coin pile anywhere on the map.

Potions and scrolls that the GM drags onto the map from the Items sidebar or a compendium are placed as unidentified by default. Existing unidentified names and descriptions are preserved; if they are missing, the module supplies names such as "Unknown potion" or "Unknown scroll". The actual name remains visible to the GM in the pile window. Items dropped from character inventories retain their existing identification status.

![Item Piles](images/item-piles.png)

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

| Setting | Default | Description |
| --- | --- | --- |
| **Drop items onto the map** | On | Items dragged from a sheet onto the map land on the ground as a pile. Double-click a pile to open it. |
| **Pile reach (squares)** | 1 squares | How far a token may be from a pile to open it, take from it or drop something. 1 = adjacent. 0 = unlimited. Does not apply to the GM. |
| **Remove empty piles** | On | Removes a pile from the map once its last item was taken. |
| **Mark potions and scrolls as unidentified** | On | Potions and scrolls the GM puts into a pile from the sidebar or a compendium appear to players as “Unknown potion” or “Unknown scroll” until the GM identifies them. What players drop from their inventory stays as it is. |
| **Passive Perception finds piles** | On | When a player character moves within reach of a hidden pile and their passive Perception meets the DC, the pile becomes visible. Active Perception checks always work. |
| **Discovery range (squares)** | 6 squares | How close a character must be to a hidden pile to discover it. 0 = unlimited. |
| **Default discovery DC** | 15 DC | Perception DC for hidden piles that have no DC of their own set in the pile window. |
| **Default lock DC** | 15 DC | DC of the thieves' tools check for chests that have no DC of their own set in the pile window. |
