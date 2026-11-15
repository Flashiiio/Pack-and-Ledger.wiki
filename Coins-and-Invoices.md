🇩🇪 [Deutsche Version](Münzen-und-Rechnungen)

The **coin log** records manual coin changes and coin movements through item piles, trades and invoices. It stores the time, responsible user, amount and balances before and after the change, where available for the operation.

Automatic monitoring of manual changes applies to actors in the Actors sidebar owned by at least one player. The separate data of unlinked tokens is not automatically monitored. Changes made by the GM can be excluded from this monitoring.

- Many changes in a short time can be flagged as suspicious.
- After a player changes coins, the GM can add a reason.
- The coin log window shows saved changes and invoice events as a table for one day or all days. It provides filters, search and a detail view. Entries can be deleted; the displayed list can be downloaded as CSV or copied to the clipboard as JSON.

If a balance in the **character sheet's coin fields** is insufficient for a particular denomination, the module can use other coins and calculate change. Automatic conversion must be enabled, and the character must have enough coins in total.

For example, a character has two gold pieces and no silver pieces. Entering `-5` in the silver field deducts five silver pieces, leaving one gold piece and five silver pieces. The GM can allow change to include platinum and electrum.

The GM sends **invoices** from the token controls or an actor sheet's header to player-owned actors. Up to five simultaneous drafts per GM are supported. Prices can be entered as, for example, `5 gp 2 sp` or `3 gold 4 silver`; templates can be managed by category. Sending requires a player with owner permissions to be logged in and a sufficient coin balance to pay.

The receiving player can pay or decline the invoice. When paying, the module checks the current coin balance again, calculates change and posts a private chat receipt for the actor's owners and the GM.

![Coins and Invoices](images/coins-invoices.png)

## Group fund savings goals

For each purpose in the group fund, use **Edit purpose** to set a savings goal in gold pieces. A progress bar shows how much is already reserved. When the group reaches the goal, a chat message announces it.

Leave the goal blank or enter 0 to remove it. Lowering an existing goal does not trigger a success announcement.

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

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
