# Merchant Negotiation · Part II · Special Orders

## First playable version

Add **Special Orders** to the merchant side of the shop menu alongside [Negotiate](partNegotiation.md). If a merchant has sold out of an item they normally carry, Geralt can pay a deposit and return to that merchant after the quoted pickup date. The merchant sources the item at a small premium over its default value and holds it for Geralt.

Start with one general merchant or innkeeper from Part I, three ordinary goods from that shop’s verified assortment, and one active order per participating store. Order one unit at a time. Use reproducible stock such as food, drink, or ingredients. Exclude unique and quest items, gear variants, Gwent cards, diagrams, and formulae. Include a second rarity in the pilot if the chosen merchant normally carries a reproducible item at that tier. Higher tiers apply only to eligible stock. Expand to more merchants and quantities after the pilot.

**Testing ownership.** The mod author runs all in-game tests, including any compiler check that requires launching The Witcher 3. The AI assistant may inspect files, verify implementation, compile with standalone tools, and run tests outside the game. Record gameplay results after the mod author reports them.

## Interface localization

Ship English (`EN`) and Brazilian Portuguese (`BR`, pt-BR) from the first playable version. Follow the game’s selected **text language**. Translate the shop action, catalogue, stock states, rarity labels, sourcing fee and lead-time explanations, quote, receipt, status notices, cancellation terms, and errors. Reuse official item names and use complete localized templates for crown amounts, due dates, and refund messages. Package both language resources, verify matching keys and placeholders outside the game, and have the mod author test both text languages in game.

## What Geralt can order

- Use a small, authored catalogue keyed by the same stable merchant identifiers as Part I. Verify that each listed item belongs to that merchant’s normal stock. A merchant selling out does not erase the item from the special-order catalogue.
- Check the merchant’s live quantity by item definition after the normal shop refresh. Offer an order only when the quantity is zero across all stacks of that definition. An item hidden by a category filter or displayed on another tab is still in stock.
- Show in-stock items as **Buy normally** or omit them from the order list. Offer **View order** for an item Geralt already ordered. If normal stock returns after Geralt places an order, keep the paid reservation and the terms he accepted. He can still buy the regular stock or cancel under the quoted terms.

## Price, deposit, and pickup

| Term | Starting rule |
| --- | --- |
| Order price | The item’s default definition price plus the rarity-based **sourcing fee**, rounded up to whole crowns. The quoted total is fixed when Geralt confirms. |
| Deposit | **25% of the order price**, rounded up. Credit it against the final price. |
| Pickup date | The rarity-based lead time starts at confirmation. Show the exact in-game day and hour. |
| Reservation window | **Three in-game days** after the order becomes ready. Show the last pickup day and hour before Geralt pays. |
| Cancellation before pickup opens | Refund the full deposit. |
| Cancellation after pickup opens, or expiry | Refund half the deposit, rounded down. The merchant keeps the remaining amount as a late cancellation fee. |

### Rarity sets the sourcing terms

| Item rarity | Additional order fee | Ready after confirmation |
| --- | ---: | ---: |
| Common (1) | +10% | 24 in-game hours |
| Masterwork (2) | +15% | 48 in-game hours |
| Magic (3) | +20% | 72 in-game hours |
| Relic (4) | +30% | 96 in-game hours |
| Set (5) | +40% | 120 in-game hours |

Apply the fee to the default definition price and round up once to get the order total. Calculate the 25% deposit from that total. The three-day reservation window starts at the quoted ready time for every tier. The quote shows rarity, base price, sourcing fee in crowns, full price, deposit, balance, and pickup window. Once Geralt confirms, these terms stay fixed even if ordinary stock returns or its price changes.

At a base price of **40 crowns**, a Common item costs **44 crowns** and is ready in **24 hours**. Geralt pays **11 upfront** and **33 at pickup**. If he cancels after it is ready, he recovers **5** and the merchant keeps **6**. An eligible Relic item at the same base price costs **52 crowns**, with **13 upfront**, **39 at pickup**, and a **72-hour** wait.

These values are for playtesting. Compare each pilot item’s quote with its normal shop buy and sell prices. If an item’s normal shop markup makes special ordering cheaper than buying it in stock, choose a different item for the pilot so the same rarity schedule applies consistently. Omit definitions with a nonpositive price or a total too low to leave a balance after the deposit. Negotiation and bulk promotions apply to ordinary stock. Count a completed special order as one ordinary qualifying purchase day for Part I’s loyalty rules. A deposit alone earns no loyalty credit.

## Order lifecycle

1. **Place the order.** Show the item, rarity, sourcing fee, total, deposit, balance due, pickup and expiry times, and cancellation terms. Recheck the shop, item eligibility, zero stock, available crowns, and the open-order limit at confirmation. Save the accepted terms and debit the deposit once.
2. **Track arrival.** Make the receipt accessible away from the issuing shop in a compact orders view or another verified script-driven surface. Show the merchant and settlement, item and rarity, paid deposit, amount due, and exact pickup window. Issue one localized ready notice. If waiting or travel skips the entire window, show the expiry result when gameplay resumes.
3. **Collect.** At the issuing store, confirm the quoted balance and confirm that the reservation is still valid. Insufficient funds leave the order ready until the cutoff. Collect the balance and grant exactly one unit when the handover succeeds. Use the confirmed item definition and price, even if the normal store has since restocked or changed its price.
4. **Cancel or expire.** Reconcile expiry before computing any refund. Credit a cancellation refund when confirmed. If the order expired while Geralt was away, show the refund due on the orders view and allow collection at the issuing shop before placing a new order there. Persist the owed amount and refund status so opening the menu or reloading cannot pay it twice. If a saved item definition is no longer supported, make the full deposit refundable and grant no substitute item.

## WitcherScript implementation

Use the installed Remastered PC scripts as the baseline. The Steam game build previously checked for Part I is `26940956`. Put new loose scripts in `mods/modNegotiate/content/scripts/local/` in the game install and prefix order-specific symbols, save keys, and string keys with `ModNegotiateOrders`. Share the store identity and existing shop extension point with Part I. Keep order state separate from negotiation quotes.

**Loose script paths.** Put newly named scripts, including annotated method hooks, under `content/scripts/local/`. A whole-file replacement must mirror the exact vanilla path after `content/content0/`, under the mod’s `content/`. For example, vanilla `content/content0/scripts/game/gui/menus/inventoryMenu.ws` maps to `mods/modNegotiate/content/scripts/game/gui/menus/inventoryMenu.ws`. Use the matching game build for any replacement and check conflicts with other mods that edit the same file.

| Installed source path relative to the game | What the code establishes |
| --- | --- |
| `content/content0/scripts/game/gui/menus/inventoryMenu.ws` | The shop setup calls the merchant inventory’s `UpdateLoot()` before initializing the shop inventory adapter. A successful `BuyItem` calls `ShopRemoveItem` when the source row reaches zero. Open **Special Orders** as a shop-level action after the stock refresh so it works without a selected row, even when the ordinary grid is empty. |
| `content/content0/scripts/game/components/inventoryComponent.ws` | `GetItemQuantityByName` checks stock by definition across rows. `GetItemQualityFromName(itemName, out min, out max)` reads the definition’s quality range without a live stock instance. `AddAnItem` creates inventory items by definition and returns item IDs. It can return an existing item for some singleton definitions, so restrict the pilot to ordinary goods and verify a quantity increase of exactly one on handover. |
| `content/content0/scripts/game/gui/_old/components/guiPlayerInventoryComponent.ws` | `GetItemRarityDescriptionFromInt` maps quality values 1–5 to the game’s localized rarity labels. Reuse those labels in both supported languages. |
| `content/content0/scripts/game/definitionsManager.ws` | `CDefinitionsManagerAccessor.GetItemPrice(itemName)` is the definition-price lookup for an absent stock item. `GetItemLocalisationKeyName` supplies the key for its official display name. The ordinary shop instead prices a live instance through its inventory. |
| `content/content0/scripts/game/gui/_old/components/guiShopInventoryComponent.ws` | `GiveItem` moves a live stock item, charges its full modified shop price, and credits merchants with finite funds on success. A special order has no ordinary stock row and already has a deposit. Keep its settlement on the dedicated orders path and follow the finite-funds behavior when releasing the merchant’s proceeds. |
| `content/content0/scripts/game/gui/data/PopupData.ws`, `content/content0/scripts/engine/gameTime.ws`, and `content/content0/scripts/game/facts.ws` | Existing context-menu and confirmation classes are UI candidates. `GameTimeToSeconds(theGame.GetGameTime())` provides the clock for exact pickup and expiry. Namespaced permanent facts are a candidate for bounded save records. Verify their range and persistence across save, load, and map travel. |

1. **Prove the entry point and a one-item catalogue.** Verify the merchant’s stable tag and its normal assortment. Run stock eligibility only after its native stock update. If Part I wraps the same input method, route both actions through the same hook so they do not compete. Check the menu on keyboard and controller.
2. **Resolve rarity, calculate, and persist the quote.** Initialize both quality outputs to an unknown value before calling the definition lookup. Use the tier when the outputs agree and fall within 1–5. Some ordinary goods have no defined quality attribute. Assign Common in the authored catalogue only after checking that the live item classifies as Common. Leave ambiguous ranges outside the pilot because the actual generated rarity could differ from what Geralt was quoted. Save the merchant key, item definition, resolved rarity, sourcing fee, locked total, deposit, pickup time, expiry time, state, reminder flags, and any refund due. Do not key a reservation by the old stock instance ID. Use a saved catalogue index or another verified stable representation for the definition. Keep save keys stable across versions.
3. **Reserve the entitlement outside ordinary stock.** Mark the order ready based on its saved timestamp. Materialize one ordinary item from the verified definition on confirmed collection. This keeps normal restocks, customer purchases, and shop inventory resets from touching the reservation. The pilot simulates sourcing through the wait and fee. It does not need a persistent hidden item inventory.
4. **Settle once.** Revalidate the issuing shop, live player, deadline, definition, and available crowns before committing. Hold the deposit in the order record until collection or cancellation. On successful collection, close the order, debit the balance, credit the agreed proceeds to a finite-funds merchant, and refresh crowns, inventory, and loyalty. Test item-grant failure, duplicate clicks, and save boundaries before enabling the purchase flow. If a grant fails, leave the reservation ready and keep the balance refundable or uncharged. If the result is uncertain, reconcile the prior transaction before allowing another grant. Never use the normal shop checkout to collect an order balance.

## In-game playtest by the mod author

| Check | Expected result |
| --- | --- |
| Open an enrolled shop while an eligible item is in stock, then buy the last unit | No order is offered while any stack remains. The separate order list can still show the item after the ordinary row disappears. |
| Compare quotes for verified items at different rarities | The sourcing fee and ready time follow the tier. For a 40-crown definition, Common quotes 44 total, 11 deposit, and 24 hours. Relic quotes 52 total, 13 deposit, and 72 hours if the catalogue has a verified Relic entry. |
| Confirm a Common order after previewing or closing the quote | Closing the quote moves no crowns. A second confirmation cannot deduct the deposit twice. The receipt keeps the agreed sourcing fee and pickup window after reload. |
| Return early, then cross the pickup time by waiting or travelling | The early visit shows time remaining. The order becomes ready once at the stated time and the receipt survives reload. |
| Return after normal stock has replenished | Geralt can still collect the reserved unit at the locked price. Ordinary stock and its regular price behave normally. |
| Try another merchant, then collect with exactly 33 crowns at the issuing shop | The other shop cannot hand over the item. Successful collection charges exactly 33 and grants one unit. Loyalty records one completed purchase. |
| Try to collect with insufficient funds, then retry | No item or additional charge on failure. The order remains available until expiry. |
| Cancel before readiness, cancel when ready, and miss the deadline | Full early refund and the stated late refund. The cutoff applies at the displayed time. Reopening or reloading cannot duplicate the refund. |
| Test with Part I enabled in both text languages | Special Orders and Negotiate remain separately accessible. Labels, item names, dates, and crown totals render correctly in English and Brazilian Portuguese. |

## After the first verifications

Expand the participating merchants and their authored catalogues first. Consider bulk orders only after verifying exact quantity delivery and partial failure recovery. Different lead times by shop or region can follow once the rarity-based quotes and reminders are reliable.
