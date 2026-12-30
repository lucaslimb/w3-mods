# Witcher’s Ledger · Pawn Counter

## What Geralt can do

At Vivaldi Bank in Novigrad, Geralt can hand over a spare sword or piece of armor for crowns and choose how long Vivaldi will hold it. He can redeem the exact item at the agreed price before the deadline. If he misses it, Vivaldi takes ownership and lists the item at a higher price. Geralt can buy it back whenever he can afford it.

Start with one open pledge at a time. Accept unequipped weapons and armor from Geralt’s inventory. Exclude quest items and items the game disallows selling or transferring. Forfeited items have their own sale listings and free up the active pledge slot.

**Testing ownership.** The mod author runs all in-game tests, including any compiler check that requires launching The Witcher 3. The AI assistant may inspect files, verify implementation, compile with standalone tools, and run tests outside the game. Record gameplay results after the mod author reports them.

## Interface localization

Ship English (`EN`) and Brazilian Portuguese (`BR`, pt-BR) from the first playable version. Follow the game’s selected **text language** so the interface works with either speech language. Cover Vivaldi’s dialogue options, item selection, appraisals, deadline choices, extension offers, quotes, pawn receipts, reminders, forfeiture notices, buyback listings, and error messages.

Use the game’s localization lookups with unique mod keys and matching entries in both languages. Reuse the game’s localized names and terminology where available. Use complete translated templates for item names, prices, deadlines, and remaining time so word order and plural forms work in both languages. Package both language resources with the mod. [REDkit Localized Strings Editor](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/6329166/TOOL%2BLocalized%2BStrings%2BEditor)

Before handoff, the AI assistant can compare localization keys and placeholders across both languages. The mod author tests the full flow in each game text language and checks terminology, accents, dynamic values, and text fit.

## How pawning works

1. **Have Vivaldi appraise the item.** Select **Pawn an item** in Vivaldi’s dialogue. Show the piece’s localized name, rarity, condition, fitted upgrades, and appraised sale value. Vivaldi explains which of these properties actually affected the appraisal. Geralt can review the appraisal and walk away before pledging. Keep enough of the item description in the receipt and buyback listing for Geralt to recognize the same piece later.
2. **Choose a deadline and review the quote.** The payout is 60% of the appraised sale value, rounded down. Longer terms cost more to redeem. Show the payout, fee, redemption price, exact deadline, and post-deadline buyback price for each term. The chosen term starts when Vivaldi pays Geralt. Skip items that would pay zero crowns.
3. **Hand it over.** Move the exact item into bank custody. Pay the quoted crowns once the transfer succeeds. Add a pawn receipt to the ledger with the item, redemption price, deadline, and remaining in-game time.
4. **Redeem it before the deadline.** If Geralt can afford the price and the item can be returned, give back the same item, including its condition, upgrades, and other instance-specific properties. Deduct the agreed price and close the pledge. If he is short on crowns, show the amount he still needs and the time remaining. He can try again until the deadline.
5. **Buy it back after forfeiture.** At the deadline, any unredeemed item becomes Vivaldi’s property and appears under **Buy Back Pawned Items**. Start with a fixed sale price of **125% of the redemption price**, rounded up. Keep the exact item listed indefinitely. Only a successful purchase by Geralt removes the listing.

| In-game redemption term | Redemption fee on the payout |
| --- | ---: |
| 3 days | 10% |
| 7 days | 15% |
| 14 days | 20% |

Round each fee up to a whole crown. These rates are starting values for playtesting. For example, Vivaldi values a spare sword at 250 crowns. Geralt receives **150 crowns** regardless of term. It costs **165** to redeem within 3 days, **173** within 7 days, or **180** within 14 days. With the 7-day term, Vivaldi lists the sword for **217 crowns** if Geralt misses the deadline.

## Extend an active pledge

Geralt can ask Vivaldi for **one extension before the deadline**. As a starting offer, pay **5% of the original payout**, rounded up, to add **7 in-game days** to the current deadline. Vivaldi shows the fee and new cutoff before Geralt confirms. Charge the extension upfront and keep the quoted redemption and buyback prices. The pawn receipt updates immediately, and a new 24-hour reminder applies to the extended deadline. If Geralt is short on crowns or the deadline has passed, the extension is unavailable. For the 150-crown payout in the example, the extension costs **8 crowns**.

## Deadline and reminders

- **At confirmation**, show the exact remaining term, the in-game day and hour when redemption closes, and what Vivaldi will charge afterward.
- **While the pledge is open**, keep the receipt available and show the remaining time whenever Geralt views the pawn ledger. Send one HUD notification when the pledge is within 24 in-game hours of expiring.
- **At expiry**, mark the pledge forfeited and send one HUD notification with the item name and its new buyback price. If meditation or travel jumps past the deadline, show the forfeiture notification when control returns.
- Use elapsed game time, including time spent meditating, travelling, or waiting. Check the deadline again when the player loads a save, opens Vivaldi’s services, or confirms redemption. A transaction at or after the deadline uses the buyback price. Persist reminder state so loading a save after a reminder does not display it again.

## What to verify before implementation

- Find a reliable sell-value reference for equipment on the installed Remastered build. Verify which item properties actually affect the value. The appraisal can list the selected item’s other properties for identification without claiming a price adjustment the calculation never made.
- Identify a persistent inventory or container designed to hold the original item instance across map travel and save/load. Keep forfeited items in persistent custody and sell them through a dedicated list, where normal merchant restocks and NPC purchases cannot remove them. The mod author verifies this with an upgraded item during the playtest.
- Make forfeiture a one-time change from an active pledge to a sale listing. The item remains in custody during the transition. Save the appraisal, current deadline, prices, status, extension use, reminder state, and item reference. Recheck the deadline, item, and available crowns at confirmation. A failed handover pays nothing. A failed extension, redemption, or buyback charges nothing and keeps the current record intact.
- Decide how to recover both pledged and forfeited gear before uninstalling and document the steps. Keep the pawn ledger separate from the contract-advance balance.

## WitcherScript implementation

Use the installed Remastered PC scripts as the baseline. The Steam build inspected for these plans is `26940956`. Put loose scripts under `mods/modWitchersLedger/content/scripts/local/` in the game install. Use the same Vivaldi entry as Contract Advances and prefix pawn-specific symbols and localization keys with `ModWitchersLedgerPawn`. The source paths below are relative to the game install.

**Loose script paths.** Use `content/scripts/local/` for newly named scripts, including annotation-based method changes. Mirror the vanilla path only when shipping a whole-file replacement. For example, vanilla `content/content0/scripts/game/gui/menus/inventoryMenu.ws` maps to `mods/<ModName>/content/scripts/game/gui/menus/inventoryMenu.ws`. Use the exact vanilla filename and the copy from the target build for a replacement. Check for conflicts with mods that replace the same file. [CDPR annotation guide](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/36241598) · [Remastered field guide](https://gist.github.com/v1ld/2b9bad413bc7fc3d1c453a58ea7c153e)

| Installed source | Role |
| --- | --- |
| `content/content0/scripts/game/components/inventoryComponent.ws` | `GetAllItems`, `GetSlotForItemId`, `IsItemQuest`, and item tag checks support collateral selection. `GetItemQuality`, `GetItemDurabilityRatio`, `GetItemEnhancementItems`, and the price getters are candidates for an appraisal and its display. Verify which value the chosen pricing call actually uses. |
| `content/content0/scripts/game/components/inventoryComponent.ws` and `content/content0/scripts/game/gui/_old/components/guiBaseInventoryComponent.ws` | `GiveItemTo` transfers a real item between two inventory components and returns a destination item ID. The GUI inventory adapter uses this transfer path. The underlying script can also request an autosave when a quest or high-quality item enters Geralt’s inventory. |
| `content/content0/scripts/game/gameplay/containers/playerStash.ws` | `W3Stash.OnInteraction` sets stash mode and opens `InventoryMenu`. This demonstrates the stock stash interaction. It does not establish a second private, persistent inventory for the bank. |
| `content/content0/scripts/game/gui/data/PopupData.ws` and `content/content0/scripts/game/player/player.ws` | Reuse item information and existing confirmation UI where possible. Use the player money API to issue advances, collect fees, and settle redemption and buyback. |
| `content/content0/scripts/engine/game.ws`, `content/content0/scripts/engine/gameTime.ws`, and `content/content0/scripts/game/player/r4Player.ws` | Read `GetGameTime` and convert with `GameTimeToSeconds` for exact cutoffs. `DisplayHudMessage` provides an existing notification path for localized deadlines and forfeitures. |

1. **Prove custody first.** Find a private persistent inventory that can be addressed from the bank after a save/load and area travel. Transfer one test item in and out with `GiveItemTo` and record the returned destination ID rather than assuming the original ID carries over. Verify the identity, condition, runes or glyphs, and other instance data. Avoid using the live merchant stock or exposing the pledged item through Geralt’s regular stash. A dedicated container resource may be needed if no script-accessible candidate is proven.
2. **Build the appraisal and quote.** Filter the player’s inventory to supported unequipped weapons and armor. Exclude quest, protected, and non-transferable items. Compare the normal seller-side pricing path against the reference price before choosing a basis. Show condition and socketed upgrades as item details, and describe them as price factors only if the tested appraisal uses them. Calculate the three deadline quotes and the extension fee independently of the UI.
3. **Move goods and crowns once.** Recheck the item and the deadline when Geralt confirms. Validate the destination ID after a custody transfer and keep the pledge and forfeiture record separate from the bank’s debt ledger. Check the autosave side effect of item return when designing persistent transaction state. Verify that a reload cannot leave a returned weapon with an open pledge, charge twice, or mint a second copy. If custody or recovery is unproven, keep live item transfers disabled.
4. **Reconcile deadlines and listings.** Store the due time, extension use, reminder state, agreed prices, and custody reference. Compare against current game time on menu entry, before accepting any transaction, and from a verified gameplay-ready check for notifications. Forfeiture changes the listing state while the item stays in custody. Buyback removes the listing only after the correct item is transferred and the charge succeeds. Update the receipt and reminder when the one allowed extension is purchased.
5. **Prepare both languages.** Ship the same English and Brazilian Portuguese keys for appraisals, term selection, extensions, reminders, and buyback. The mod author tests the inventory round trip, saved deadlines, and both locale flows in game.

## In-game playtest by the mod author

Compare appraisals on similar items, then pawn an upgraded weapon and check the fees and cutoffs across terms. Extend an active pledge, verify the fee and updated reminder, reload, and confirm a second extension is unavailable. Redeem just before the deadline, then repeat and arrive exactly at the cutoff. Check that insufficient funds leave the pledge open before expiry and that meditation or travel past the deadline creates exactly one buyback listing. Save and reload, travel out of Novigrad, and wait through a normal merchant restock. Confirm that the listing survives and buying it returns the same item with its condition and upgrades. Check that an open pledge blocks a second one, while a forfeited listing stays available after Geralt makes a new pledge.
