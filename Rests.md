🇩🇪 [Deutsche Version](Rasten)

The GM calls a rest for the group using the *Rest* button below the player list and chooses:

- whether it is a short or long rest and which characters participate;
- which characters are away from the group entirely. Absent characters do not join the rest, and their supplies and magic items are unavailable for that rest;
- whether the rest counts as a new day and whether world time advances by the rest's duration;
- whether temporary hit points are removed and which characters have changes to their hit point maximum reset;
- whether an external food or water source is available, such as an inn or a river. How much it provides is configured in the module settings;
- whether Alchemy Jugs provide food, water or automatically whichever supply is expected to run out sooner that day (only if a character or store with the group carries an Alchemy Jug).

Players cannot change these options. By default, only the GM can start rests; this restriction can be disabled. Hit points, hit dice, spell slots and other recovery are still calculated by the dnd5e game system. A short rest opens its rest dialog.

**When the GM calls a long rest that requires food or water**, the participating players allocate supplies in a shared window:

1. By default, the players decide who gets which food and water. If they need help, the GM can use *Suggest an allocation* to request a proposal from the module. A setting allows the module to propose an allocation from the start. The proposal considers external sources, supported magic sources, accompanying stores and the supplies of player characters present with the group, including characters who are not resting themselves.
2. Anyone participating can add sources and change sources and quantities. After each change, everyone must agree again.
3. The rest begins once all participating players have agreed. The GM can also start it without everyone's agreement or cancel it. If no players are involved, the GM starts the rest.
4. The allocated supplies are consumed and the characters carry out their rests. If enabled, world time advances by the rest's duration once for the entire group.

**Exhaustion from hunger and thirst** is taken into account at long rests and can be disabled separately. The module credits food and water already consumed that day. Daily requirements, the saving throw DC and the limit for days without food are configurable. With the default settings:

- **Less than half the daily water requirement:** The character gains one level of exhaustion, or two levels if already exhausted.
- **At least half, but less than the full water requirement:** A Constitution saving throw against difficulty class (DC) 15 determines whether the character gains this exhaustion.
- **Food:** Eating some food, but no more than half a ration, adds half a day without food. Eating nothing adds a whole day. The limit is three days plus the Constitution modifier, treating the modifier as at least +1. Exceeding that total gives the character one level of exhaustion. Eating more than half a ration resets the days-without-food counter.
- **Recovery:** With too little water or no more than half a ration, exhaustion is not reduced during that rest.

Water is counted in pints. By default, a waterskin with four pints covers a character's daily requirement. The rest system can be disabled in the *Provisions* settings tab.

![Rests](images/rests.png)

![Rests](images/rest-meals.png)

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

| Setting | Default | Description |
| --- | --- | --- |
| **Use the rest system** | On | The GM calls rests with the button below the player list. At a long rest the characters eat and drink from the group's provisions. |
| **Only the GM starts rests** | On | Players cannot rest on their own. Rests the GM calls and dnd5e's rest requests still work. |
| **Advance world time** | On | Default when calling a rest: advances world time by the rest’s duration, according to the dnd5e rest variant. |
| **Propose meals automatically** | Off | Proposes a food and water allocation when the GM calls a long rest. When disabled, players allocate supplies themselves; the GM can request a proposal when needed. |
| **External food source** | None | Share of the daily food requirement covered by an external source when enabled in the rest dialog. No items are consumed. |
| **External water source** | None | Share of the daily water requirement covered by an external source when enabled in the rest dialog. No items are consumed. |
| **Exhaustion from hunger and thirst** | On | Applies exhaustion from insufficient food or water during long rests. This section explains the rules; the thresholds and saving throw DC can be adjusted here. |
| **Saving throw DC for insufficient water** | 15 | Constitution saving throw DC when a character has met at least half, but less than all, of their daily water requirement. 0 = no saving throw and no exhaustion from this check. |
| **Days without food** | `3+max(1,@abilities.con.mod)` | Formula for the number of days a character can go without food before gaining exhaustion. The formula can use the character’s data. |
