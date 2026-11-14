🇩🇪 [Deutsche Version](Plätze-am-Körper)

Physical items outside containers occupy body slots according to their category. Weapons, shields, armor, clothing, tools, backpacks, jugs and small items (called "trinkets" in the module) each have their own configurable limits. These rules apply to player characters by default and can also be extended to non-player characters (NPCs).

- Weapons count individually, even within a stack: five longswords occupy five weapon slots. Daggers are the exception: two daggers share one slot.
- In the other categories, a stack occupies one slot. Trinkets also have a configurable weight limit per item.
- Items without a suitable slot must be stowed in a container unless they are marked as "free". When a newly added item has no permitted body slot, the module can automatically stow it in a container with enough room. New containers themselves are excluded from this automatic stowing.

The module detects an item's category from its type and name. The name patterns for clothing, jugs, trinkets and items that need no slot can be changed and tested directly in the settings. The GM can also assign a category manually or mark an item as "free" (no slot required) or "always stow".

Optionally, a configurable share of the body weight entered on the character sheet can be added to the carried weight.

![Body Slots](images/body-slots.png)

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

| Setting | Default | Description |
| --- | --- | --- |
| **Limit body slots** | On | Limits which and how many items may be carried directly in the inventory (outside of containers). Everything else must be stowed in containers. |
| **Slot limits apply to** | Player characters only | Which actor types are affected by the body slot limits. |
| **Auto-stow** | On | Automatically stows newly added items without a suitable body slot in the first suitable container with enough room. If none is available, the item is rejected. New containers themselves are not automatically stowed. |
| **Max weapons on the body** | 3 | Number of weapons that may be carried directly. Each weapon counts, also within a stack (5 longswords are 5 weapons). Daggers are the exception: two daggers share a slot (1 or 2 daggers take 1 slot, 3 or 4 take 2). |
| **Max shields on the body** | 1 | Equipment of type "Shield". |
| **Max armor on the body** | 1 | Equipment of type light, medium or heavy armor. |
| **Max clothing on the body** | 2 | Equipment of type "Clothing". |
| **Max tools on the body** | 2 | Items of type "Tool" (thieves' tools, artisan's tools, instruments …). |
| **Max backpacks on the body** | 2 | Any container not recognized as a jug. |
| **Max jugs on the body** | 1 | Containers whose name matches the jug pattern. |
| **Max trinkets on the body** | 5 | Small items on the body: rings, spellcasting focuses, holy symbols, potions, healer's kits etc. |
| **Trinket weight limit (lb)** | 5 lb | Only items weighing less than this value per unit count as trinkets. Items at or above this weight must be stowed. 0 = no limit. |
| **Trinket: equipment types** | `trinket, ring, rod, wand` | Equipment types (dnd5e keys, separated by commas) that count as trinkets. Default: trinket, ring, rod, wand. Spellcasting focuses such as a crystal, orb, rod or wand have these types in dnd5e. |
| **Trinket: consumable types** | `potion, trinket` | Consumable types (separated by commas) that count as trinkets. Default: potion, trinket. This makes potions and the healer's kit count as trinkets. |
| **Free: name pattern (regex)** | `unarmed\|waffenlos\|unbewaffnet` | Items whose name matches this regular expression take no slot and never need to be stowed. Natural weapons (type "Natural", e.g. Unarmed Strike, claws, bite) are always free. |
| **Clothing: name pattern (regex)** | `\brobe\b\|\bgewand\|kleidung\|clothes\|costume\|kostüm\|vestments` | Items whose name matches this regular expression count as clothing instead of trinkets. This applies even if they were imported e.g. as a consumable of type "trinket" (e.g. Robe, Vestments). |
| **Jug pattern (regex)** | `krug\|jug\|flask\|flasche\|waterskin\|wasserschlauch\|bottle\|vial\|phiole` | Containers whose names match this regular expression count as jugs instead of backpacks. To change an individual item’s classification, right-click it and choose "Set inventory slot". |
| **Trinket: name pattern (regex)** | `ring\|focus\|fokus\|holy symbol\|heiliges symbol\|healer\|heiler\|potion\|trank` | Items whose name matches this regular expression also count as trinkets regardless of type (e.g. Holy Symbol, Arcane Focus, Healer's Kit). |
| **Count body weight toward encumbrance** | Off | Counts part of the character’s body weight as carried weight, so the encumbrance threshold is reached sooner. Uses the biography’s "Weight" field, e.g. "180 lb" or "82 kg". |
| **Body weight share (%)** | 25 % | Percentage of the body weight that counts toward the carried load. At 25% and 180 lb body weight, 45 lb count as carried. |
