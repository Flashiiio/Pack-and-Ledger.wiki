🇩🇪 [Deutsche Version](Protokoll)

The module stores its logs in the world compendium **Pack & Ledger – Logs**, which only the GM can open. These include activities such as picking up and stowing items, torn containers, trades, discoveries, opened chests and meals. Character changes and the module's warnings and errors are recorded there too.

New log entries are stored by the logged-in GM. Activities and character changes require *Write the log* to be enabled; coin monitoring has its own switch.

- **Log tab:** A dedicated sidebar tab shows the GM up to 300 entries from the last 24 hours as cards. The view updates automatically and can be filtered by activities, coins and characters. Spell warnings are also visible; technical warnings and errors appear in the log window. A dot indicates new entries.
- **Log window:** Shows activities, character changes and technical messages for one day or all days. It provides search and filters by message type, user and character. Individual entries or whole days can be deleted. Loaded entries can be downloaded as a text file; the currently filtered entries can be exported as CSV. Coin movements appear in their own coin log.
- **Retention:** Older entries can be deleted automatically after a configurable number of days.

![Log](images/log.png)

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

| Setting | Default | Description |
| --- | --- | --- |
| **Write the log** | On | Saves activities, character changes, warnings and errors in the "Pack & Ledger – Logs" compendium. Only the GM can open it and read entries in the log window. New entries are saved only while a GM is logged in. Technical warnings from players are forwarded to the GM. |
| **Log retention (days)** | 0 | Deletes older activity and coin log entries when the GM logs in. This value sets their maximum age in days. 0 = keep all entries. |
