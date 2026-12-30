# Bookseller Research

## First playable version

Add **Commission Research** to Marcus T. K. Hodgson’s conversation at Books and Scrolls in Novigrad. Geralt brings him a question, pays a quoted fee, and returns after the agreed amount of in-game time for a written report. Keep Marcus’s regular shop and existing quest conversations available. [Books and Scrolls in the official guide](https://primagames.com/eguides/the-witcher-3-wild-hunt-the-complete-edition-eguide/secondary-quests/message-from-an-old-friend/the-musty-smell-of-parchment-and-leather)

**Testing ownership.** The mod author runs all in-game tests, including any compiler check that requires launching The Witcher 3. The AI assistant may inspect files, verify implementation, compile with standalone tools, and run tests outside the game. Record gameplay results after the mod author reports them.

## Interface localization

Ship English (`EN`) and Brazilian Portuguese (`BR`, pt-BR) from the first playable version. Follow the game’s selected **text language** so the interface works with either speech language. Cover Marcus’s dialogue options, the catalogue, depth descriptions, commission quotes, journal or receipt text, readiness notifications, map hints, and the full text of every report at both depths.

Use the game’s localization lookups with unique mod keys and matching entries in both languages. Reuse the game’s localized names and terminology where available. Use complete translated templates for topic names, fees, dates, time remaining, and report titles so word order and plural forms work in both languages. Package both language resources with the mod. [REDkit Localized Strings Editor](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/6329166/TOOL%2BLocalized%2BStrings%2BEditor)

Before handoff, the AI assistant can compare localization keys and placeholders across both languages. The mod author tests the full flow in each game text language and checks terminology, accents, dynamic values, and text fit.

## The four pilot commissions

Each commission answers one authored question about existing game content. These titles describe the scope. Select the exact contract, ruin, note, and recipe after verifying their availability and prerequisites on the installed Remastered build. Prices and durations are starting values for playtesting.

| Commission | Available when | What the quick lookup tells Geralt | Quick fee | Quick turnaround |
| --- | --- | --- | ---: | ---: |
| **A creature in the local accounts** | Geralt accepts one supported witcher contract and the investigation is still open. | A likely creature, a sign to look for, and one preparation tip. The clue points toward evidence Geralt can still investigate. | 35 crowns | 8 in-game hours |
| **The old approach to a ruin** | Geralt discovers one selected ruin or reads a relevant document. | One detail about the site’s history and a landmark that helps him find a usable approach. | 55 crowns | 24 in-game hours |
| **Tracing a Witcher-school expedition** | Geralt reads a selected map or note and the associated lead is still relevant. | The school’s connection to the document and a clue that narrows down one search area. Geralt still finds the diagram through exploration. | 75 crowns | 48 in-game hours |
| **A source for a recipe ingredient** | Geralt knows one supported alchemy recipe that calls for the named ingredient. | A verified gathering location or a named supplier. If supply varies, the report says so. | 25 crowns | 6 in-game hours |

Each report contains the original question, a short finding, and a concrete lead. Write the report in Marcus’s voice as new text. Use directions or landmarks for the default clue. Offer **Mark the area on my map** only for a verified location with a compatible discovery state. Research gives information. Rewards, journal stages, and access to gated areas follow their existing game rules.

## Choose research depth

Marcus offers the same four pilot subjects at two depths. Show what each includes, its price, and its pickup time before payment.

| Depth | What Geralt gets | Starting quote |
| --- | --- | --- |
| **Quick Lookup** | A concise answer and one useful lead, as described above. | The listed fee and turnaround. |
| **Full Dossier** | The quick finding, the sources Marcus consulted, and a topic-specific detail Geralt can use. | 50% more crowns, rounded up, and twice the turnaround. |

For a monster, the extra information could be how to distinguish it from a similar creature and a second preparation tip. For a ruin, it could be a safer approach or a warning about a known hazard. A Witcher-school dossier might tie the note to a second landmark or clarify the order of sites. An ingredient dossier could give a backup source along with a useful landmark or a verified vendor condition. Every dossier should have an additional finding that changes what Geralt can do. Offer a dossier only when those findings can be authored and validated.

For example, the monster lookup costs **35 crowns and takes 8 hours**. The dossier costs **53 crowns and takes 16 hours**. The first version fixes the chosen depth at confirmation. The catalogue shows which version Geralt ordered and what he can reread.

## Commission and collection

1. **Browse.** Marcus shows available questions and their fees and turnaround times. A question that depends on a discovery appears when Geralt has the relevant journal entry, note, or recipe.
2. **Confirm.** Select the depth, then show the fee, exact pickup day and hour, and what the research covers. Check available crowns and eligibility again when Geralt confirms. Record the commission and chosen depth and deduct the fee once.
3. **Wait.** Allow one commission at a time, including a finished report awaiting pickup. Count elapsed in-game time, including meditation and travel. Show the topic, paid fee, remaining time, and pickup location in a journal entry or readable receipt that Geralt can check away from the shop.
4. **Collect.** Show a one-time notification when the report is ready. Marcus offers **Collect Research** when Geralt returns. The report waits indefinitely. Collecting it frees the commission slot and adds a readable book or note.
5. **Revisit.** Marcus’s catalogue shows which reports Geralt has already commissioned. Give each collected report a readable copy and a way to reread it without another payment.

If Geralt solves the subject while Marcus is working, the paid commission still finishes. Marcus delivers the report as a reference. Hide an optional marker if the target is already found or its discovery state has changed.

## What to verify before implementation

- **Dialogue and eligibility.** Trace Marcus’s normal shop and quest conversations. Locate a suitable entry for research dialogue and verify the four prerequisite checks against the target game data. Keep the catalogue entries independent so adding a topic does not require rewriting the commission flow.
- **Saved state.** Give every commission a stable ID. Store the current commission, chosen depth, due timestamp, paid fee, reminder status, and which report variants have been collected. Use game time for the deadline and reevaluate readiness after a load, travel, or a long wait. Verify that the saved record persists across maps. See `content/content0/scripts/engine/gameTime.ws` in the game install.
- **Confirmations and duplicate protection.** Cancelling the quote spends nothing. Reopening dialogue preserves the original deadline. Repeated clicks or reloading during collection should never charge twice, hand out duplicate copies, or reset the commission.
- **Report presentation.** Verify the normal readable-item path, including whether an archived copy can be reopened after the inventory copy is gone. Verify the optional map hint for each topic separately.

## WitcherScript implementation

Use the installed Remastered PC scripts as the baseline. The Steam build inspected for these plans is `26940956`. Put new loose scripts under `mods/modBooksellerResearch/content/scripts/local/` in the game install. Prefix new script symbols, save keys, and localization keys with `ModBooksellerResearch`. The source paths below are relative to the game install.

**Loose script paths.** Use `content/scripts/local/` for newly named scripts, including annotation-based method changes. Mirror the vanilla path only when shipping a whole-file replacement. For example, vanilla `content/content0/scripts/game/gui/menus/inventoryMenu.ws` maps to `mods/<ModName>/content/scripts/game/gui/menus/inventoryMenu.ws`. Use the exact vanilla filename and the copy from the target build for a replacement. Check for conflicts with mods that replace the same file. [CDPR annotation guide](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/pages/36241598) · [Remastered field guide](https://gist.github.com/v1ld/2b9bad413bc7fc3d1c453a58ea7c153e)

| Installed source | Role |
| --- | --- |
| `content/content0/scripts/game/npc/npc.ws`, `content/content0/scripts/game/npc/merchantNPC.ws`, and `content/content0/scripts/game/scenes/scene_functions.ws` | The NPC scripts connect **Talk** to dialogue. The shop scene helper resolves the merchant by tag and opens `InventoryMenu`. Find Marcus’s actual tag, dialogue, and vendor identity before selecting a hook. |
| `content/content0/scripts/game/journal.ws` | `GetEntryByTag` and `GetEntryStatus` can test an authored quest or objective. `GetNumberOfCluesFoundForQuest` and `GetQuestHasMonsterKnown` can help distinguish an open investigation from one where Geralt already identified the target. Verify which indicators change on the pilot quest. |
| `content/content0/scripts/game/components/inventoryComponent.ws` | `IsBookReadByName` checks an existing note by its item name. Match the exact Witcher-school document before using the check. `GetBookText` resolves a defined book’s localized title key plus `_text`. |
| `content/content0/scripts/game/player/playerWitcher.ws` and `content/content0/scripts/game/gameplay/alchemy/alchemyManager.ws` | `GetAlchemyRecipes` provides Geralt’s known recipe names. The alchemy manager’s `GetRecipe` exposes recipe data after initialization. Use the known names for eligibility and verify the named ingredient against the recipe data. |
| `content/content0/scripts/game/gui/data/PopupData.ws` and `content/content0/scripts/game/gui/menus/inventoryMenu.ws` | The installed popup classes support text and confirmation. `ShowBookPopup` builds `BookPopupFeedback` around an inventory and an item ID. Use a text popup to prototype report viewing independently of a book definition. |
| `content/content0/scripts/engine/game.ws`, `content/content0/scripts/engine/gameTime.ws`, and `content/content0/scripts/game/facts.ws` | Game time supports the due timestamp. Persistent facts are a candidate for topic, depth, and collection state. Verify their range and survival across saves and area travel. |

1. **Create four explicit topic records.** Give each a stable ID, prerequisite, two report variants, localized titles and body keys, fees, and durations. Resolve the actual journal tag, read-book name, discovery indicator, or recipe name from installed data before enabling a topic. For the ruin, prefer a verified document or discovery fact tied to that specific site. If a marker cannot be verified without advancing other game state, deliver directions as text.
2. **Prototype Marcus’s catalogue.** Use a script-driven popup reached through a verified, merchant-scoped interaction. Keep Marcus’s normal quest and shop interactions intact. Treat a native dialogue choice as a separate scene-authoring task. The catalogue presents both depths with their exact price and due time before taking payment.
3. **Advance research using game time.** Store the topic, chosen depth, fee, due time, notification state, and collection state. Derive readiness from `GameTimeToSeconds(theGame.GetGameTime())` when the catalogue opens or gameplay resumes. Use a verified gameplay-ready check for the one-time notice. Treat pickup as a single saved state change so event retries cannot collect it twice.
4. **Deliver the selected report.** Keep the collected text available in Marcus’s archive using localization lookup at display time. Verify item definitions and the native book-reading path before granting physical reports. If those assets are unavailable in the script-first build, use the archived report popup and receipt view to prove commission and pickup. Keep the native journal and collectible copy as separate integration milestones.
5. **Verify one topic end to end before expanding.** Start with the known-recipe topic and its two localized depths. Check that the dossier reads its own text keys and grants the promised extra clue. Then add the three topics that depend on journal and discovery data. The AI assistant checks code and locale key parity outside the game. The mod author verifies both locales, deadline behavior, and pickup in game.

## In-game playtest by the mod author

| Test | Expected result |
| --- | --- |
| Open Marcus’s shop and quest conversations on eligible and ineligible saves | Existing conversations work. Only eligible research appears. |
| Cancel a quote, try with insufficient crowns, then commission a report | Only the successful confirmation deducts crowns. The receipt shows the correct day and hour. |
| Order the same topic at both depths on separate saves | Each quote has the correct price and due time. After reload, Marcus delivers the selected version. The dossier adds an actionable finding to the quick lookup. |
| Return early, then meditate or travel past the deadline | Marcus shows the time remaining before the deadline. The report becomes ready once, including after a map change or reload. |
| Collect each of the four reports and follow its lead | Each report contains a useful, accurate clue. An optional marker respects the current quest state. |
| Solve a topic while Marcus is still working | The paid report remains collectible and readable. An obsolete marker is omitted. |
| Save before and after collection, then reopen the catalogue | The report is available once, the paid fee stays settled, and the slot frees up after collection. |

The pilot is ready to expand when the mod author confirms that all four clues help in play, pickup timing is clear, and commissions survive travel and reloads.

## After the first verifications

| Enhancement | What to add | What the pilot should establish first |
| --- | --- | --- |
| **A larger regional catalogue** | Add monster folklore, lost places, gear leads, and ingredient sources in Velen, Novigrad, and Skellige. Unlock topics through discovered documents and accepted contracts. | The four pilot prerequisites and reports behave correctly before and after the relevant discoveries. |
| **People and provenance** | Let Geralt present a letter, relic, or painting. Marcus can identify a person, trace a former owner, or point Geralt toward a collector. | Showing a relevant item reliably unlocks a commission and leaves the item available for its own quest or use. |
| **Upgrade a collected lookup** | Bring a quick lookup back and pay the difference to commission the dossier’s additional findings. | The two pilot report depths provide distinct value and the archived lookup remains readable while the upgrade is underway. |
| **Cross-referenced research** | Use a completed report to unlock a follow-up question, such as a ruin’s former occupant or another site linked to a Witcher expedition. | Previously commissioned reports remain easy to find and their completion survives saves. |
| **Multiple commissions and pickup reminders** | Allow two or three open jobs, group ready reports in one pickup conversation, and add an option to suppress reminders. | A single job can pass through confirmation, waiting, and collection without duplicate charges, notifications, or reports. |
| **Additional researchers** | Give a second researcher a distinct specialty, such as Skellige oral histories or Toussaint family records. | Marcus’s service is reliable and topic eligibility can be tied to a particular researcher. |
