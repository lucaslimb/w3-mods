# Merchant Negotiation for The Witcher 3

## First playable version

Add **Negotiate** to the merchant’s side of the shop screen. Geralt selects an item and requests a discount from **5% through 100%, in 5-point steps**. The merchant can accept, counter with a smaller discount, or refuse. At 100%, the merchant gives Geralt the item for free if the request succeeds. The regular **Buy** action remains available if Geralt walks away from the deal.

Start with one general merchant and one innkeeper. Negotiate for one stock entry at a time and let Geralt choose a quantity when it is stackable. Keep haggling on purchases of ordinary stock, such as equipment, food, drink, and ingredients. Leave sales, services, quest items, Gwent cards, and recipes or diagrams outside the initial negotiation flow. Expand to other shops after confirming how each shop supplies a stable identity and opens its trade menu.

**Testing ownership.** The mod author runs all in-game tests, including any compiler check that requires launching The Witcher 3. The AI assistant may inspect files, verify implementation, compile with standalone tools, and run tests outside the game. Record gameplay results after the mod author reports them.

## Interface localization

Ship English (`EN`) and Brazilian Portuguese (`BR`, pt-BR) from the first playable version. Follow the game’s selected **text language** so the interface works with either speech language. Cover the shop action, quantity and offer controls, odds hints, stock explanations, bulk promotion, counteroffers, confirmations, merchant responses, and error messages.

Use the game’s localization lookups with unique mod keys and matching entries in both languages. Reuse the game’s localized names and terminology where available. Use complete translated templates for prices, discounts, quantities, and odds so word order and plural forms work in both languages. Package both language resources with the mod. [REDkit Localized Strings Editor](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/6329166/TOOL%2BLocalized%2BStrings%2BEditor)

Before handoff, the AI assistant can compare localization keys and placeholders across both languages. The mod author tests the full flow in each game text language and checks terminology, accents, dynamic values, and text fit.

## Acceptance chance

For discounts of 5–20%, add the offer’s base chance, the item’s rarity modifier, the store’s region modifier, Geralt’s repeat-business bonus, and the stock modifier. Clamp the result to 5–95%. All modifiers are in percentage points. For discounts of 25–100%, use the same merchant and item’s calculated odds at 20% as the starting point and apply the multiplier below. This keeps the context factors relevant at high discounts. These are starting values for playtesting.

| Requested discount | Base chance |
| --- | ---: |
| 5% | 80% |
| 10% | 60% |
| 15% | 35% |
| 20% | 15% |

| Requested discount | Multiplier on the 20% offer’s odds | Requested discount | Multiplier on the 20% offer’s odds |
| --- | ---: | --- | ---: |
| 25% | 80% | 65% | 15% |
| 30% | 70% | 70% | 12% |
| 35% | 60% | 75% | 9% |
| 40% | 50% | 80% | 7% |
| 45% | 40% | 85% | 5% |
| 50% | 33% | 90% | 3% |
| 55% | 26% | 95% | 1% |
| 60% | 20% | 100% | 0.2% |

| Item quality shown by the game | Modifier | Store region | Modifier |
| --- | ---: | --- | ---: |
| Common (1) | +5 | Velen | +5 |
| Masterwork (2) | 0 | Novigrad | 0 |
| Magic (3) | −5 | Skellige | −5 |
| Relic (4) | −15 | Other or unmapped | 0 |
| Set (5) | −20 | | |
| Unrecognized | 0 | | |

Count one qualifying day per store when Geralt completes a purchase there. Count regular and negotiated purchases. Give him **+5 points per previous qualifying in-game day**, capped at +15. Buying more items on the same day earns the same credit. Today’s purchase starts contributing the following day.

For example, a request for 10% off a common item in Velen, after two prior shopping days, has an 80% acceptance chance at normal stock. A set item under the same conditions has a 55% chance.

For a common item in Velen with normal stock and the maximum repeat-business bonus, a 20% discount has a 40% chance. A 100% discount under the same conditions has a **0.08% chance**, about 1 in 1,250 attempts. Even with stronger modifiers, cap a 100% offer at **0.10%**, or 1 in 1,000 attempts. Calculate the final chance in basis points, round down, and roll a uniform integer from 1 through 10,000. The offer succeeds when the roll is at or below the calculated threshold. Apply the 5% floor only to the 5–20% calculation.

Show all 20 steps with the proposed total and odds hint. Disable steps that save zero crowns or round to the same total as a smaller eligible offer, which has better odds. Use **Extremely unlikely** for odds below 1%, **Unlikely** from 1% to below 35%, **Possible** from 35% to below 65%, and **Likely** from 65% upward.

## Stock and counteroffers

- **Stock affects the odds.** Use the number the shop actually has before the sale. On eligible stackable goods, pilot **−5 points** for the last unit, **0** for 2–9 units, and **+5** for 10 or more. Give non-stackable items a neutral default and mark a few shop-specific pieces as scarce only when the merchant’s stock supports that description. Show a reason such as “I’ve only got one left” or “I’ve more of this than I can sell.” The stock modifier depends on what the shop holds. The bulk promotion depends on how much Geralt offers to buy.
- **Quote one counteroffer.** On a refused paid offer, find the nearest smaller eligible discount that yields a higher total for the same quantity. Use the original roll against that discount’s acceptance threshold. If it passes, show the counteroffer and the total after the bulk promotion. Otherwise, refuse. A 100% request has only an acceptance or refusal.
- **Let Geralt decide.** He can accept the counteroffer, decline it, or use the regular purchase action. Declining a counteroffer ends bargaining for that day. An unused counteroffer survives reopening or reloading under the same terms as an accepted quote. Stock changes never trigger a second roll.

## Bulk promotion

Apply an automatic promotional discount when Geralt negotiates for several units from the same stock entry. The promotion adds percentage points to the requested discount. Roll acceptance using the requested discount before applying the promotion.

| Units in the offer | Extra discount |
| --- | ---: |
| 1 | 0 percentage points |
| 2–4 | +2 percentage points |
| 5–9 | +4 percentage points |
| 10 or more | +6 percentage points |

For example, if an item costs 20 crowns, buying five units at a requested 10% discount earns another 4 points through the promotion. The confirmation shows **86 crowns for five units**, with the same acceptance odds as a 10% offer on one unit.

Calculate the listed total as unit price × quantity, then apply the combined discount and round the total up once to a whole crown. Cap the combined discount at 99% on paid offers and charge at least one crown. A 100% offer gives away exactly one unit. Disable that step when the selected quantity is greater than one and show the single-unit requirement. The selected quantity must be in stock. Show the quantity, requested discount, promotion, and final total before submission. Changing quantity after acceptance requires a new offer, subject to the daily limit.

## Store identity and save data

1. Identify two pilot merchants from the game data and map their candidate identifiers to mod-owned store keys and regions. During the playtest, the mod author confirms that each identifier stays distinct across reloads and area travel. Use the store’s configured region, especially where different settlements share world data. Enable negotiation for additional merchants once their keys are verified.
2. Use `GameTimeDays(theGame.GetGameTime())` for the day boundary. Keep per-store records for the last successful purchase day, the capped number of qualifying days before that purchase day, and the last offer’s day and outcome. When a purchase succeeds on a later day, roll the previous purchase day into the capped count and record the new day. When reading the bonus on a later day, count the last purchase day even if Geralt has yet to buy anything that day.
3. Prefer namespaced, versioned game facts for the pilot’s bounded integer records. Verify that the chosen facts API persists through save and reload and treats a missing record distinctly from day zero. Store one set of keys per merchant and update it in place.
4. Spend the store’s one attempt for the day when Geralt submits a valid offer. Persist refusals, accepted quotes, and counteroffer terms. A quote belongs to one store, one stock entry, and the exact submitted quantity until used or the game day changes. Record the quoted total, the listed unit price, the quantity, and enough item identity to revalidate the quote after reopening the shop or loading a save. Verify that the item identifier survives those transitions. Expire the quote if the item cannot be matched uniquely, its listed unit price changes, or the store has fewer units left than quoted. The day’s attempt remains spent. A failed purchase due to insufficient funds leaves a valid quote available for retry.

## WitcherScript implementation

The local Steam manifest reports build ID `26940956`, the launcher selects `remasteredEdition`, and the DX12 executable reports Windows file version `5.0.17.31492`. Use this install’s scripts as the baseline. Put the implementation under `mods/modNegotiate/content/scripts/local/` and prefix new symbols and localization keys with `ModNegotiate`. Compile loose scripts on the installed build before relying on Remastered scoped overrides or packaging a precompiled script. [REDkit changelog](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/12058625/Changelog) · [Remastered field guide](https://gist.github.com/v1ld/2b9bad413bc7fc3d1c453a58ea7c153e)

**Loose script paths.** Use `content/scripts/local/` for newly named scripts, including annotation-based method changes. Mirror the vanilla path only when shipping a whole-file replacement. For example, vanilla `content/content0/scripts/game/gui/menus/inventoryMenu.ws` maps to `mods/<ModName>/content/scripts/game/gui/menus/inventoryMenu.ws`. Use the exact vanilla filename and the copy from the target build for a replacement. Check for conflicts with mods that replace the same file. [CDPR annotation guide](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/36241598) · [Remastered field guide](https://gist.github.com/v1ld/2b9bad413bc7fc3d1c453a58ea7c153e)

| Installed source | Role |
| --- | --- |
| [inventoryContext.ws](../../content/content0/scripts/game/gui/inventoryContext.ws#L512) | `W3ExternalGridContext` owns the external item-grid input and calls `OnBuyItem` in shop mode. Prototype a dedicated action here and verify it on keyboard and controller. |
| [inventoryMenu.ws](../../content/content0/scripts/game/gui/menus/inventoryMenu.ws#L3092) | `CR4InventoryMenu` has the active shop NPC and shop inventory. Its `BuyItem(item, quantity): bool` handles a purchase and refreshes the UI. Use its successful result to credit repeat business. |
| [guiShopInventoryComponent.ws](../../content/content0/scripts/game/gui/_old/components/guiShopInventoryComponent.ws#L57) | `W3GuiShopInventoryComponent.GiveItem` checks funds, delegates inventory transfer, then debits Geralt and credits the merchant on success. Put the agreed price at this boundary. |
| [inventoryComponent.ws](../../content/content0/scripts/game/components/inventoryComponent.ws#L5089) · [guiPlayerInventoryComponent.ws](../../content/content0/scripts/game/gui/_old/components/guiPlayerInventoryComponent.ws#L1037) | Read the selected stock entry with `GetItemQuality(itemId)`. Use the installed rarity label mapping. The getter maps a missing or zero quality to Common, so ordinary stock with the default value receives the Common modifier. |
| [PopupData.ws](../../content/content0/scripts/game/gui/data/PopupData.ws#L831) · [hudModuleDialog.ws](../../content/content0/scripts/game/gui/hud/modules/hudModuleDialog.ws#L481) | Prototype offer selection and confirmation with shop-compatible popup data. The lower-price dialogue popup is a reference for presentation and has its own dialogue state and facts. |

1. **Compile a small script first.** Add odds and offer-price helpers with no menu dependencies. Check the example odds, clamp boundaries, promotion thresholds, total-price rounding, duplicate prices, and the zero-crown endpoint. Force rolls just above and at the acceptance threshold to check the rare-offer path without waiting for a lucky roll. Probe the exact method signatures on this build before adding hooks.
2. **Wire the shop action.** Show the action when a valid item in an enrolled shop is selected. Capture the store and item when the popup opens, and recheck them and the selected quantity on submit and confirmation.
3. **Use one total for confirmation and payment.** Scope the accepted total to the confirmed shop instance, selected item, and exact quantity. Treat zero as a valid quoted total by checking quote state independently of price. Send confirmation through `BuyItem` so the stock and UI update through the usual purchase flow. The regular bulk-buy prompt checks affordability at the listed price, so use the negotiation confirmation for the negotiated total. Probe a method-level override of `GiveItem` that supplies the agreed total in place of the regular unit-price-times-quantity calculation. Check that the full quantity is available before transfer and verify that the transfer succeeds for the full quantity before settling the quote. Preserve the base transfer, success handling, merchant-funds behavior, and return value. For a free deal, transfer one unit without changing either party’s crown balance. Clear the purchase context after each attempt and consume the quote only on success. If the installed compiler rejects the override, use a focused override at the matching vanilla relative path and document that merge surface. [CDPR annotation guide](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/36241598)
4. **Connect saved history.** Use a wrapper around the verified purchase method if supported, calling the wrapped method once and recording loyalty only after a successful eligible purchase at an enrolled store.

## In-game playtest by the mod author

| Check | Expected result |
| --- | --- |
| First visit to each pilot shop | The merchant-side action opens on eligible stock with the expected region and zero loyalty. Keyboard and controller can submit and cancel. |
| Common versus set item at the same shop | The same percentage offer yields the expected 25-point difference before clamping. |
| Two successful purchases on the same day, then a visit the next day | The new day shows +5. A different store still shows its own history. |
| Accepted deal with exactly the offered total in Geralt’s purse | The quoted quantity transfers and Geralt pays exactly the confirmation amount. A finite-funds merchant receives that same amount. |
| Bulk quantities of 1, 2, 4, 5, 9, and 10 at the same requested discount | The promotion steps up at 2, 5, and 10 units. Acceptance odds stay consistent while shop stock is the same. The confirmation and transaction use the same rounded total. |
| Last unit, normal stock, and surplus at the same requested discount | The stock hint and acceptance odds change. The bulk promotion still follows the selected quantity. |
| A roll that misses the offer and meets the counteroffer threshold | One counteroffer appears with the same quantity and its own final total. Accepting it charges that total. Declining it ends the attempt, and reloading never rerolls it. |
| One regular purchase and one negotiated purchase on separate days | Each completed purchase credits one qualifying day. |
| Full offer range and a forced acceptance at 100% | All 20 discount steps are visible. At 100%, Geralt can confirm with zero crowns, receives exactly one unit, and neither party’s balance changes. The quote is consumed and the day’s offer is spent. |
| Refusal, cancelled confirmation, or insufficient funds | Refusal keeps the regular price. Cancellation moves no stock or money. Insufficient funds leave the quote available for retry. |
| Shop reopen, save and reload, stock refresh, day change | The same day’s result persists. A valid quote stays bound to its item. Stale quotes expire, and a new day allows a new offer. |
| Regular purchases, sales, and leftover stock | Existing actions still work. Buying through the regular quantity dialog uses its normal price. A bulk quote applies only to the confirmed quantity and expires if stock drops below it. |

The mod author runs this matrix on a disposable save at both pilot stores, checks both selectors with keyboard and controller, and repeats the purchase checks with the intended mod order. The AI assistant can compile with matching standalone REDkit tools when available and document the install path, changed methods or files, and save behavior based on verified results. The local source paths above have been inspected. Compilation, merchant enrollment, and live shop behavior are implementation milestones.
