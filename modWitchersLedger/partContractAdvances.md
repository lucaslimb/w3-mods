# Witcher’s Ledger · Contract Advances

## What Geralt can do

At Vivaldi Bank in Novigrad, Geralt can ask Vimme Vivaldi for an advance on an accepted witcher contract. Vivaldi quotes a portion of the expected crown payment, shows the fee, and explains how much will be withheld when Geralt collects the reward. Geralt can check the outstanding advance or repay it early at the bank.

Start with a short list of hand-picked contracts and one outstanding advance at a time. Choose contracts with a clear accepted state and a predictable cash payout. Keep Vivaldi’s existing currency exchange and vanilla loan accessible through their original dialogue options.

**Testing ownership.** The mod author runs all in-game tests, including any compiler check that requires launching The Witcher 3. The AI assistant may inspect files, verify implementation, compile with standalone tools, and run tests outside the game. Record gameplay results after the mod author reports them.

## Interface localization

Ship English (`EN`) and Brazilian Portuguese (`BR`, pt-BR) from the first playable version. Follow the game’s selected **text language** so the interface works with either speech language. Cover Vivaldi’s dialogue options, contract selection, proofs, advance amounts, quotes, insurance terms, claim decisions, ledger entries, repayment confirmations, payout notices, and error messages.

Use the game’s localization lookups with unique mod keys and matching entries in both languages. Reuse the game’s localized names and terminology where available. Use complete translated templates for contract names, crown amounts, fees, and repayment status so word order and plural forms work in both languages. Package both language resources with the mod. [REDkit Localized Strings Editor](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/6329166/TOOL%2BLocalized%2BStrings%2BEditor)

Before handoff, the AI assistant can compare localization keys and placeholders across both languages. The mod author tests the full flow in each game text language and checks terminology, accents, dynamic values, and text fit.

## How the advance works

1. **Present the contract and any supporting proof.** An accepted journal entry qualifies Geralt for standard terms. A recorded agreement with the client confirming the reward can earn better terms. For each pilot contract, verify the exact quest state or existing document that proves the agreement before offering the better rate. Vivaldi explains which proof he accepted. Geralt shows any document and keeps it.
2. **Choose an amount.** Offer a small, medium, and maximum advance at one third, two thirds, and all of the maximum amount, rounded down to whole crowns. The maximum is one third of the verified minimum crown reward, capped at 150 crowns. Hide zero-value and duplicate choices. The standard fee is 10% of the selected advance, rounded up. As a starting rule, verified proof of the agreed reward lowers it to 8% without raising the principal cap.
3. **Review the quote and choose optional insurance.** Show the gross advance, fee, optional premium, crowns paid today, total to repay, and the amount Geralt would keep from the expected contract reward. Confirm the contract and proof are still valid and that the contract has never financed another advance. Record the chosen terms before paying Geralt.
4. **Settle at the contract payout.** Withhold the advance and fee from the designated crown reward when it is paid. Give Geralt the remainder and show the deduction. Preserve any experience, items, and bonus crowns. Early repayment at the bank clears the balance so the reward can be paid in full.

For example, on a contract guaranteed to pay 300 crowns, Vivaldi offers **33, 66, or 100 crowns**. If Geralt takes 100 at the standard rate without insurance, he receives **100 now** and **190** when the client pays. If the contract fails without valid insurance, the same 110 crowns remain due at Vivaldi. The balance blocks another advance and stays fixed until Geralt repays it.

## Optional contract insurance

- **Define coverage before payment.** On a contract with a verified failure outcome, Vivaldi offers insurance when he quotes the advance. Start with a premium of **15% of the principal**, rounded up and withheld from the upfront payment. The quote names the covered outcomes and fixes the insurance payout at the original principal plus its advance fee. Hide insurance if the premium would leave zero crowns to pay upfront.
- **Claim for a covered failure.** Geralt returns to Vivaldi after a supported quest state confirms that the job ended without the designated reward. Vivaldi pays the quoted insurance value into the ledger. It first clears the outstanding advance. Any remainder reimburses crowns Geralt already repaid, including an early settlement. The claim closes the debt and lets Geralt apply for another advance. A reported claim is payable once.
- **Define when the policy ends.** A successful payout closes the policy and the advance settles normally. An unfinished contract cannot trigger a claim. Declining the client’s reward or deliberately abandoning a job is excluded wherever the quest data can distinguish those outcomes. Enable insurance only when a covered failure can be identified reliably. An uncovered failure leaves any outstanding debt payable at the bank.

At the standard rate, insuring the 100-crown advance costs **15 crowns**, so Geralt receives **85 upfront** and the policy covers **110**. If he reports a covered failure with the full advance still outstanding, the 110 clears the debt. If he already repaid all 110 before the covered failure, Vivaldi returns 110 crowns to Geralt.

## What to verify before implementation

- Trace the accepted state, payout event, and failure branches of each pilot contract on the installed Remastered build. Choose a contract only when its specific monetary reward can be adjusted and its minimum payout covers the debt. Keep contracts with uncertain payout paths out of the pilot.
- Store the stable contract key, accepted proof, principal, fee, amount repaid, settlement status, premium, quoted coverage, and claim status in the save. Keep an insured policy eligible for a claim after early repayment until the supported contract outcome is known. Record that the contract has already financed an advance. The mod author verifies map travel and save/load persistence.
- Apply settlement at the exact reward event. The ledger should close once even if dialogue resumes after a reload. If a supported contract ends without the designated payment, leave the debt payable at Vivaldi.
- Check how a banking dialogue option can be added to Vivaldi’s normal conversation. The installed scripts include bank-related scene functions, but the contract dialogue and settlement entry points still need verification. See `content/content0/scripts/game/scenes/scene_functions.ws` in the game install.

## WitcherScript implementation

Use the installed Remastered PC scripts as the baseline. The Steam build inspected for these plans is `26940956`. Put new loose scripts under `mods/modWitchersLedger/content/scripts/local/` in the game install. Prefix shared bank symbols and localization keys with `ModWitchersLedger`. Keep advances and pawns in separate records behind one Vivaldi interaction. The source paths below are relative to the game install.

**Loose script paths.** Use `content/scripts/local/` for newly named scripts, including annotation-based method changes. Mirror the vanilla path only when shipping a whole-file replacement. For example, vanilla `content/content0/scripts/game/gui/menus/inventoryMenu.ws` maps to `mods/<ModName>/content/scripts/game/gui/menus/inventoryMenu.ws`. Use the exact vanilla filename and the copy from the target build for a replacement. Check for conflicts with mods that replace the same file. [CDPR annotation guide](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/36241598) · [Remastered field guide](https://gist.github.com/v1ld/2b9bad413bc7fc3d1c453a58ea7c153e)

| Installed source | Role |
| --- | --- |
| `content/content0/scripts/game/npc/npc.ws` and `content/content0/scripts/game/npc/merchantNPC.ws` | The two `OnInteraction` handlers show that the normal **Talk** action enters dialogue. The merchant override also replenishes funds. Identify Vivaldi’s actual entity, class, and stable tag before choosing a hook. |
| `content/content0/scripts/game/gui/data/PopupData.ws` | `SliderPopupData` and `ConfirmationPopupData` are candidates for the amount selector and final quote. The latter dispatches acceptance and cancellation through callbacks. |
| `content/content0/scripts/game/journal.ws` | Resolve a supported contract or objective with `GetEntryByTag`, then inspect `GetEntryStatus`. `GetQuestRewards` can help trace candidate reward names. A journal entry alone does not establish the client’s agreed amount or which branch actually pays. |
| `content/content0/scripts/game/scenes/scene_functions.ws`, `content/content0/scripts/game/commonGame.ws`, and `content/content0/scripts/game/rewards.ws` | `GiveRewardToPlayer` delegates to the native `GiveReward`. `GetReward` exposes an `SReward` with separate gold, items, XP, and achievement fields. `NegotiateMonsterHunt` reads the gold field when it builds the haggling popup. These methods are starting points for tracing a specific payout. |
| `content/content0/scripts/game/quests/quest_function.ws` | `FactBasedRewardQuest` shows a different reward path that computes crowns and grants them directly through the inventory. Verify which path each pilot contract really uses. |
| `content/content0/scripts/game/player/player.ws` and `content/content0/scripts/game/facts.ws` | Player `GetMoney`, `AddMoney`, and `RemoveMoney` handle crown changes. Permanent, namespaced `FactsSet` records are a storage candidate. Verify round trips for the stored values before attaching money movement. |

1. **Identify one contract and its proof.** Record the verified journal tag, agreed-reward proof, minimum crown payout, exact reward call, and distinguishable failure states. Check every ending where the client pays, refuses, or offers a reward Geralt can turn down. Leave insurance unavailable until you can identify a covered failure separately from success and excluded choices. The installed loose scripts expose helpers, but the pilot quest’s scene and branch wiring still need verification.
2. **Build the quote and Vivaldi entry point.** Calculate small, medium, and maximum principal, proof-based fees, premiums, and the net payment in pure helpers. Probe a script-driven popup on an explicit interaction scoped to Vivaldi first. Preserve the normal **Talk** path and its merchant side effects. A native conversation choice is a separate scene-authoring task, and the exact no-REDkit entry point still needs a compile and playtest.
3. **Settle only the verified award.** Keep the vanilla award responsible for XP, items, achievements, and negotiated bonus crowns. If a verified script-owned payout can supply the crown deduction narrowly, use that boundary. If the only usable path is a synchronous script call that grants the normal reward, probe recording the balance before and after that specific call and deducting the debt only from the verified award’s crown gain. Skip unrelated calls and any reward that bundles other crown sources without a way to isolate the designated payment. Keep the existing negotiation multiplier intact. The generic native `GiveReward` declaration does not establish a usable script override.
4. **Persist the policy and claim.** Store the chosen contract, proof, principal, fee, premium, repayments, and settlement and claim states. Check the exact outcome again on claim confirmation. Clear only this advance, reimburse eligible prior repayments once, and close the policy so reopening the popup or reloading cannot pay it again. Prove the successful no-insurance payout first, then add proof pricing and insured failure.
5. **Prepare both languages.** Use matching English and Brazilian Portuguese keys for the amount choices, proof, premium, policy exclusions, award deduction, and claim result. Verify key and placeholder parity outside the game. The mod author runs startup compilation and the contract flow in game when required.

## In-game playtest by the mod author

Verify the three amount choices and compare quotes with and without proof of the agreed reward. Take an advance, spend it, complete the contract, and confirm the exact reward deduction. In a second run, repay early and collect the full reward. Test insured and uninsured failures, a covered failure after early repayment, and an excluded outcome. Check the premium deduction, successful claim, and availability of a new advance after the claim. Reload before and after claiming to verify the payout happens once. Test an attempt to finance the same contract twice and verify that unrelated quests pay in full.
