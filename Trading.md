🇩🇪 [Deutsche Version](Handel)

The *Trade* button below the player list lets two characters exchange items and coins. Trading with NPCs is also supported; the GM handles NPCs without a player.

Both sides assemble their offers in a shared window and see changes immediately. Every offer change resets both acceptances. Once both sides accept, the module checks the offers and transfers the items and coins. If the recipient does not have enough room, the trade is rolled back. The completed trade appears in chat.

By default, the participating tokens must be within trading range. The range is configurable. When the GM trades on behalf of both sides, this check is skipped.

![Trading](images/trading.png)

## Merchants

The GM can set up an NPC as a merchant. Players buy and sell in a shop window. The GM sees the basket live and must agree to each deal. For merchants, the *Trade* button opens this shop window.

### Setting up a merchant (GM)

Open the NPC sheet and click **Merchant setup** in the header.

**General**

- **Is a merchant:** turns the shop on.
- **Shop name** and **Picture:** replace the NPC's name and portrait for players (in the shop, in messages and on the chat card).
- **Description:** shown at the top of the shop next to the picture.
- **Players can view items:** Players can click an item's name to view its sheet without editing it. Unknown properties of unidentified items remain hidden. Enabled by default.
- **Opening hours:** Choose Always open, Closed or By opening hours. For scheduled hours, set the opening time, closing time and closed days using the world's calendar and clock. Players cannot enter outside these hours, but shopping already in progress can be completed. The GM can open the shop at any time.
- **Description in the GM's shop window:** Also shows the shop description in your own window. Enabled by default.

**Prices**

- **Markup %:** Percentage added when selling to players. 0 means list price, 20 means 20% more. Negative values reduce the price.
- **Buy-back %:** Percentage of the list price paid for players' items. The default is 50, meaning half the list price.
- **Valuables at list price:** loot of these kinds (default gems and art objects) is bought and sold at its full list price.

**Money & stock**

- **Buys nothing:** players cannot sell anything to the shop.
- **Unlimited funds:** The merchant can afford any buy-back without changing their purse. When disabled, payments are taken from or added to the merchant's actual coins.
- **Funds after restocking:** Restock sets the purse to this amount. If all fields are blank or 0, the purse stays unchanged. This amount has no effect when funds are unlimited.

You will also find **Templates** and **Restock** at the bottom of the dialog.

### Managing stock

Double-click the merchant's token to open the GM's shop window. **Merchant setup** at the top right returns to the settings. Use the menu in the window header to open the NPC sheet.

Stock is shown on the left. For each item, you can set:

- **Quantity:** how many pieces are in stock.
- **∞ (Unlimited):** the stock never runs out.
- **Price:** A positive amount sets a fixed price in gp. Blank or 0 uses the list price with markup, shown in grey.
- **Items per price** (pencil button): Number of items covered by the price. Example: 1000 for a price of 1 gp per 1,000 ball bearings. This setting stays with the item after purchase.
- **Maximum stock** (pencil button): Quantity up to which Restock replenishes the item. Higher quantities are kept. Items without a maximum are skipped when restocking.
- **Limited time** (pencil button): Offer duration in days and hours of game time, starting now. After expiry, the item is hidden from players and marked "expired" for you. Blank or 0 means permanently available.

**Restock** in Merchant setup replenishes missing stock up to each item's maximum and sets the purse to the configured amount. Sold-out goods stay in the stock at quantity 0 so you can restock them later. Players see them again when stock is available.

Drag items into the stock from a compendium, the sidebar or a sheet. This creates a copy. The bin button deletes an item from the stock.

### Offering services

Below the stock, use **Add a service** to offer lodging, meals, stabling or passage, for example. Enter a name, category and price in gp. Click the picture to change it. Use the pencil button to add a description, which players can read by hovering over the service.

Services do not add items to the inventory. They are always available and cannot be sold back. The shop's markup does not apply to them. Discounts and price adjustments in the basket still apply.

### Using templates

Open **Templates** in Merchant setup. On the left are built-in profiles, such as General store, Smith, Inn or Stable, and your custom templates. Profiles include shop settings, a picture, a description and stock from dnd5e compendiums. Some include services. Items have a maximum stock for later restocking.

Profiles prefer compendiums from your rules version (2014 or 2024). Missing items are taken from the other version where available. For ordinary 2024 weapons without descriptions, the module adds rules text for proficiency and mastery. Other items with missing descriptions use the description from the other rules version.

In the preview on the right, select the goods, quantities and services you want. Then choose:

- **Apply shop settings:** Applies settings such as markup, buy-back rates and funds.
- **Apply picture and description:** Applies these details when present in the template. The shop's name and opening hours are kept.
- **Add** extends the existing stock. **Replace** removes all existing goods and services before applying your selection.

The shop changes only when you click **Apply**. Use **Save this shop as a template** to reuse a completed shop for other merchants. **Export** saves custom templates to a file; **Import** brings them into another world. Custom templates with matching names are replaced.

Custom templates are stored in the **Pack & Ledger – Shop Templates** compendium, under the "Pack & Ledger" folder in the Compendium sidebar. Only the GM sees this compendium. Use **Open compendium** to access it. Each template is a folder containing items you can edit, add or delete. A new folder containing items is also recognized as a template. Saving a shop stores its settings, services, picture and description on the template folder.

### Selling creatures (GM)

Drag an animal or other creature's actor from the Actors directory or a compendium into the stock. The shop gets an entry with the creature's name and picture. Dragging the same actor in again increases the available quantity. Player characters and the merchant itself cannot be added.

Creatures use the same settings as goods: quantity, unlimited stock, fixed price, maximum stock, restocking, limited offers and templates. Each basket entry is limited to 20 creatures per purchase.

List prices are preset for the following English actor names. Other names need a fixed price.

| Actor name used for price matching | List price (gp) |
| --- | ---: |
| `Camel` | 50 |
| `Draft Horse` | 50 |
| `Elephant` | 200 |
| `Mastiff` | 25 |
| `Donkey` | 8 |
| `Mule` | 8 |
| `Pony` | 30 |
| `Riding Horse` | 75 |
| `Warhorse` | 400 |

The stable profile includes Riding Horse, Draft Horse, Pony, Mule and Warhorse.

Players find these offers under **Animals & Creatures**. When **Players can view items** is enabled, clicking one opens the creature's sheet without editing it. Players cannot sell their own creatures to a merchant.

Each purchased creature becomes a separate actor in the buyer character's folder. If that character has no folder, the creature appears directly in the Actors directory. The buying player receives ownership. The module places a linked, friendly token as close as possible to the buyer's token.

If the buyer has no token or there is no free space, the creature remains available as an actor. The buyer and GM receive a notice and can place its token later. If the deal fails, the actors and tokens created for it are removed.

### Shop badge on the token

A coin badge in the top-right corner identifies merchant tokens. It is visible only when the token is visible. The badge stays hidden on tokens with secret disposition. When the shop is closed, it is grey and translucent. Disable it with **Shop badge on merchant tokens** in the module settings.

### Shopping (players)

Double-click the merchant's token (no permission on the NPC is needed), or target the merchant and use the *Trade* button. The same range as for trading applies, and an active GM must be online.

The shop's picture, name, description and opening hours are at the top. Goods for sale and a search field are on the left, your own items to sell are in the middle, and the basket with totals is on the right. Limited offers appear under **Limited time only** with their remaining time.

Add goods, services or your own items for sale to the basket. You can change quantities there. When the GM adjusts a price, the previous price appears crossed out beside it.

A merchant serves one customer at a time. While someone else is shopping, you watch: you see the stock and their basket live but cannot change anything. You are told when the merchant is free again.

When you are happy with the basket, click **Agree**. The deal is completed once the GM also agrees. Any change to the basket resets both agreements.

[![Player shop window with goods for sale, personal inventory and basket](images/shop-player.png)](images/shop-player.png)

*Goods for sale are on the left, your own items to sell are in the middle, and the basket with the total and agreement button is on the right. Refused sales are crossed out. A warning appears when you cannot afford the purchase.*

### Taking part (GM)

When a player enters the shop, the merchant's shop window opens for you. Their basket is shown on the right, with every change visible immediately. You can:

- change the **price** of any entry (a blank field uses the suggested merchant price; bundle prices cover the displayed number of items),
- **accept** or refuse what is sold,
- give a **discount** on the purchases in percent,
- take lines out of the basket.

The player sees your changes immediately. **Agree** confirms the deal; **Turn away** ends the player's shopping session. Closing only your own window lets the player continue choosing items. Use **Shops** below the player list to reopen it. It also opens automatically when the player agrees.

[![GM shop window with stock, customer basket, prices and purses](images/shop-gm.png)](images/shop-gm.png)

*Stock is shown on the left; the customer's purchases, sales and total are on the right. The GM can adjust prices and discounts, and accept or refuse items offered for sale. A warning appears when funds are insufficient.*

### The deal

Items and coins are exchanged, with change. A merchant with a limited purse pays from and receives into that purse. The deal appears in the coin log, the activity log and as a chat card.

- Purchases that do not fit in the buyer's inventory are placed in a pile beside their token when piles are enabled.
- Items without a price cannot be bought unless they have a fixed price.
- Containers with contents cannot be sold.
- Bought items never carry "Unlimited" over.

## Related settings

Changed in the module settings (Game Settings → Configure Settings → Pack & Ledger).

| Setting | Default | Description |
| --- | --- | --- |
| **Trading between characters** | On | Adds a Trade button below the player list. Both sides put items and coins into a trade window; once both accept, everything is swapped. The GM trades for NPCs without a player. |
| **Trade range (squares)** | 1 squares | How far apart the trading partners' tokens may be at most. 1 = adjacent. 0 = no limit. Does not apply when the GM trades on both sides. |
| **Shop badge on merchant tokens** | On | Shows a coin badge in the top-right corner of visible merchant tokens. When the shop is closed, it is grey and translucent. It stays hidden on tokens with secret disposition. |
