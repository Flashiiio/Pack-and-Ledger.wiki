🇩🇪 [Deutsche Version](Einstellungen)

The GM manages all module settings in a single window with tabs organized by topic. Players have no separate module settings. Notifications can be limited to important messages.

Open it under **Game Settings → Configure Settings → Pack & Ledger**. Name patterns are regular expressions (case is ignored); the *Detection* tab has a field to test them against an item name.

![Settings](images/settings.png)

## General

Exemptions for the GM, notifications and the log.

| Setting | Default | Description |
| --- | --- | --- |
| **Exempt the GM** | Off | The GM may ignore all limits. |
| **Notifications** | Important only | Important only: warnings (e.g. no room, out of range) and declined or cancelled trades All: also messages about picking up, auto-stowing, tidying, completed trades and new log entries Applies to all players and the GM. |
| **Write the log** | On | Saves activities, character changes, warnings and errors in the "Pack & Ledger – Logs" compendium. Only the GM can open it and read entries in the log window. New entries are saved only while a GM is logged in. Technical warnings from players are forwarded to the GM. |
| **Log retention (days)** | 0 | Deletes older activity and coin log entries when the GM logs in. This value sets their maximum age in days. 0 = keep all entries. |

## Containers

How much fits into backpacks, pouches and other containers, and what happens when they are overfilled.

| Setting | Default | Description |
| --- | --- | --- |
| **Enforce container capacity** | On | Prevents stowing items if this would exceed a container’s weight or item count limit. Parent containers are checked too. Waterskin and ammunition container rules apply regardless of this setting. |
| **On overfill** | Block | "Block" rejects storing the item. "Overfill with tear risk" allows it with a warning. Each time something is stored in an overfilled container it may tear, scattering all of its contents on the map around the token. |
| **Maximum overfill (%)** | 0 % | Maximum percentage by which capacity may be exceeded, including in "Overfill with tear risk" mode. 0 = no limit. |
| **Tear risk factor** | 1 × | Tear chance in % = overfill in % × factor. With factor 1 a container overfilled by 25% tears with a 25% chance and always tears at 100% overfill or more. |
| **Ammunition containers hold only their ammunition** | On | A quiver holds only arrows (up to 20); a crossbow bolt case holds only bolts (up to 20). A Quiver of Ehlonna can hold 60 arrows, bolts or similar ammunition, 18 javelins or similar items, and 6 long weapons such as bows, spears or quarterstaffs at the same time. Its contents are weightless. Arrows and crossbow bolts must be stowed in one of these suitable containers. The module’s additional ammunition containers also accept only their designated ammunition; using them is optional. All ammunition containers are worn on the body, cannot be stowed in other containers and cannot be overfilled. They therefore never tear. |
| **Recover ammunition after combat** | On | Tracks the selected ammunition types during combat. After combat, the GM decides what to recover through a chat card visible only to GMs. |
| **How much ammunition comes back** | Half | Calculates recovery per stack: Half rounds down (7 arrows → 3 returned); Roll determines the amount with a die roll (7 arrows → 1d7). The method selected at combat end applies to the entire card. |
| **Ammunition to recover** | Arrows, crossbow bolts | Only these kinds of ammunition are counted and recovered. |

## Body slots

What may be carried directly on the body. Everything else has to go into a container.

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

## Detection

How the module assigns items to body slots.

| Setting | Default | Description |
| --- | --- | --- |
| **Trinket: equipment types** | `trinket, ring, rod, wand` | Equipment types (dnd5e keys, separated by commas) that count as trinkets. Default: trinket, ring, rod, wand. Spellcasting focuses such as a crystal, orb, rod or wand have these types in dnd5e. |
| **Trinket: consumable types** | `potion, trinket` | Consumable types (separated by commas) that count as trinkets. Default: potion, trinket. This makes potions and the healer's kit count as trinkets. |
| **Free: name pattern (regex)** | `unarmed\|waffenlos\|unbewaffnet` | Items whose name matches this regular expression take no slot and never need to be stowed. Natural weapons (type "Natural", e.g. Unarmed Strike, claws, bite) are always free. |
| **Clothing: name pattern (regex)** | `\brobe\b\|\bgewand\|kleidung\|clothes\|costume\|kostüm\|vestments` | Items whose name matches this regular expression count as clothing instead of trinkets. This applies even if they were imported e.g. as a consumable of type "trinket" (e.g. Robe, Vestments). |
| **Jug pattern (regex)** | `krug\|jug\|flask\|flasche\|waterskin\|wasserschlauch\|bottle\|vial\|phiole` | Containers whose names match this regular expression count as jugs instead of backpacks. To change an individual item’s classification, right-click it and choose "Set inventory slot". |
| **Trinket: name pattern (regex)** | `ring\|focus\|fokus\|holy symbol\|heiliges symbol\|healer\|heiler\|potion\|trank` | Items whose name matches this regular expression also count as trinkets regardless of type (e.g. Holy Symbol, Arcane Focus, Healer's Kit). |

## Map & Trade

Item piles on the map and trading between characters.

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
| **Trading between characters** | On | Adds a Trade button below the player list. Both sides put items and coins into a trade window; once both accept, everything is swapped. The GM trades for NPCs without a player. |
| **Trade range (squares)** | 1 squares | How far apart the trading partners' tokens may be at most. 1 = adjacent. 0 = no limit. Does not apply when the GM trades on both sides. |
| **Shop badge on merchant tokens** | On | Shows a coin badge in the top-right corner of visible merchant tokens. When the shop is closed, it is grey and translucent. It stays hidden on tokens with secret disposition. |

## Coins

Coin change logs, calculations in coin fields and invoices for players.

| Setting | Default | Description |
| --- | --- | --- |
| **Log coin changes** | On | Writes every coin change of a player character to the coin log: who, when, how much, before and after. Coins from item piles, trades and invoices are included. |
| **Include the GM's changes** | On | Also logs coin changes made by the GM. Off: only changes by players. |
| **Ask for a reason** | On | After a player changes coins, asks the GM for a reason, such as a reward or correction. The answer is saved in the log. |
| **Suspicious change threshold** | 3 changes | This many changes by one player to the same character in a short time are flagged as suspicious (a warning in the log). 0 = never. |
| **Suspicious change time window** | 1 s | Time window in seconds for counting changes made by one player to the same character. |
| **Calculate with other denominations** | On | Allows calculations using other denominations in coin fields, e.g. "-50 copper" in the gold field. dnd5e already supports entries such as "+10" and "-5" for the field’s own denomination. |
| **Make change automatically** | On | If one denomination is insufficient, the module uses other coins and calculates change. The total value must cover the payment. Example: with 2 gp, entering "-5" in the silver field leaves 1 gp and 5 sp. |
| **Change in platinum** | Off | Allows platinum coins as change in coin fields and invoices. When disabled, no platinum is issued as change. |
| **Change in electrum** | Off | Change may be given in electrum. |
| **Invoices** | On | The GM can send invoices to player characters (button in the token controls and in the header of the character sheet). The player pays or declines. |
| **Group fund** | Separate button on coin piles | Reserves coins for shared purposes such as "General" or "Boat". Coins stay in the character’s purse. Use the character sheet or the group inventory’s "Group fund" tab to reserve, release or distribute them. Spending reserved coins displays a warning first. "Separate button" adds a coin pile button that reserves coins for "General". "Always" reserves all coins a group character takes from a pile. "Off" disables the group fund and its warnings. |

## Characters

Track changes to player characters, save snapshots and restore them.

| Setting | Default | Description |
| --- | --- | --- |
| **Track characters** | On | Writes changes to the stored data of player characters (hit points, spell slots, resources, inventory, item uses …) with the value before and after to the log (filter "Characters"). Coins are in the coin log. |
| **Hide the GM's changes** | On | Do not log changes made by GMs or assistants. |
| **Track all player-owned characters** | On | All characters a player owns. Off: only the assigned player characters. Unlinked tokens count as characters of their own. |
| **Track concentration** | On | Log concentration effects and include them in the snapshot comparison. |
| **Track spells** | On | Adds the spell associated with a spent spell slot to the log. If the module detects a spell that requires a slot without one being spent, it logs a warning. |
| **Include confidential fields** | Off | Also log and restore the confidential fields. They may contain personal text. |
| **Confidential fields** | `system.details.biography, system.details.trait, system.details.ideal, system.details.bond, system.details.flaw, system.details.appearance` | Comma-separated field paths, e.g. system.details.biography. These fields and their subfields are excluded while "Include confidential fields" is disabled. |

## Body weight

Count part of the character's own body weight towards the carried load.

| Setting | Default | Description |
| --- | --- | --- |
| **Count body weight toward encumbrance** | Off | Counts part of the character’s body weight as carried weight, so the encumbrance threshold is reached sooner. Uses the biography’s "Weight" field, e.g. "180 lb" or "82 kg". |
| **Body weight share (%)** | 25 % | Percentage of the body weight that counts toward the carried load. At 25% and 180 lb body weight, 45 lb count as carried. |

## Provisions

The group’s food and water, accompanying stores and meals during long rests.

| Setting | Default | Description |
| --- | --- | --- |
| **Group provisions** | On | Shows the group's food and water (button in the token controls) and lets characters eat and drink from it during a long rest. |
| **Take automatically at a rest** | On | Applies when a player starts a long rest on their own: whatever is missing is taken from the group's provisions without asking. Off: the player chooses in a dialog. At a rest the GM calls, the group shares out the meals together. |
| **Food per day** | 1 | Rations a character needs a day. |
| **Water per day** | 4 pints | Pints of water a character needs a day (a waterskin holds 4). |
| **Food (name)** | `^(rations?\|ration \(1 day\)\|tagesration\|ration\|proviant\|reiseproviant)\b` | Items whose name matches this regular expression count as food. |
| **Water (name)** | `^(waterskin\|water \(pint\)\|wasserschlauch\|wasser)\b` | Items whose name matches this regular expression count as water. |
| **Use the rest system** | On | The GM calls rests with the button below the player list. At a long rest the characters eat and drink from the group's provisions. |
| **Only the GM starts rests** | On | Players cannot rest on their own. Rests the GM calls and dnd5e's rest requests still work. |
| **Advance world time** | On | Default when calling a rest: advances world time by the rest’s duration, according to the dnd5e rest variant. |
| **Propose meals automatically** | Off | Proposes a food and water allocation when the GM calls a long rest. When disabled, players allocate supplies themselves; the GM can request a proposal when needed. |
| **External food source** | None | Share of the daily food requirement covered by an external source when enabled in the rest dialog. No items are consumed. |
| **External water source** | None | Share of the daily water requirement covered by an external source when enabled in the rest dialog. No items are consumed. |
| **Exhaustion from hunger and thirst** | On | Applies exhaustion from insufficient food or water during long rests. This section explains the rules; the thresholds and saving throw DC can be adjusted here. |
| **Saving throw DC for insufficient water** | 15 | Constitution saving throw DC when a character has met at least half, but less than all, of their daily water requirement. 0 = no saving throw and no exhaustion from this check. |
| **Days without food** | `3+max(1,@abilities.con.mod)` | Formula for the number of days a character can go without food before gaining exhaustion. The formula can use the character’s data. |
