🇩🇪 [Deutsche Version](Charakter-Tracker)

The character tracker logs changes to player characters' stored data with their values before and after the change. This includes hit points, spell slots, resources, inventory, item uses and concentration. Changes in quick succession are grouped together. By default, all player-owned characters are tracked, including unlinked tokens; tracking can optionally be limited to characters assigned to players.

Changes made by the GM and confidential fields such as the biography are excluded by default. Both options are configurable. Coin changes appear in the separate coin log.

**Spells:** When the module detects a spent spell slot from a dnd5e usage card, it adds the spell cast to the log. For example, below "Level 3 spell slots: 3 → 2", it shows "cast: Fireball (level 3)". If it detects a use that requires a spell slot without one being spent, a warning appears. Manually changed spell slots cannot be associated with a spell this way. Hovering over a spell link shows a preview; clicking opens the spell.

**Snapshots** are saved states of a character. The GM opens the snapshot window using *Character snapshot* in the character sheet header and saves a snapshot there. *Save all characters* in the log window creates snapshots of all tracked characters. Existing snapshots are replaced.

The snapshot window compares the saved state with the current one. The GM can restore individual differences or all displayed differences to the saved state. This includes restoring deleted items or removing newly added ones. The character's coin balance and fields excluded from comparison in the settings are not restored.

![Character Tracker](images/character-tracker.png)

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

| Setting | Default | Description |
| --- | --- | --- |
| **Track characters** | On | Writes changes to the stored data of player characters (hit points, spell slots, resources, inventory, item uses …) with the value before and after to the log (filter "Characters"). Coins are in the coin log. |
| **Hide the GM's changes** | On | Do not log changes made by GMs or assistants. |
| **Track all player-owned characters** | On | All characters a player owns. Off: only the assigned player characters. Unlinked tokens count as characters of their own. |
| **Track concentration** | On | Log concentration effects and include them in the snapshot comparison. |
| **Track spells** | On | Adds the spell associated with a spent spell slot to the log. If the module detects a spell that requires a slot without one being spent, it logs a warning. |
| **Include confidential fields** | Off | Also log and restore the confidential fields. They may contain personal text. |
| **Confidential fields** | `system.details.biography, system.details.trait, system.details.ideal, system.details.bond, system.details.flaw, system.details.appearance` | Comma-separated field paths, e.g. system.details.biography. These fields and their subfields are excluded while "Include confidential fields" is disabled. |
