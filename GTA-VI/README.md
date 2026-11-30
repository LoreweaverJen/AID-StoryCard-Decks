# GTA VI — AI Dungeon Mission Packs

By [LoreweaverJen](https://play.aidungeon.com/search?contentType=scenario&sort=new&username=LoreweaverJen).

Add campaign chapters and optional missions to your existing adventure. New adventures started from the updated scenario already include these cards.

## 📥 Mission Downloads

### Jason Duval

| Deck | Missions | Download |
|---|---:|---|
| Chapter 1 — Just Like Paradise | 22 | [JSON](./Jason/Jason-Chapter-1.json) |
| Chapter 2 — Paradise Lost | 12 | [JSON](./Jason/Jason-Chapter-2.json) |
| Jason Optional Missions | 8 | [JSON](./Jason/Jason-Optional-Missions.json) |

### Lucia Caminos

| Deck | Missions | Download |
|---|---:|---|
| Chapter 1 — Just Like Paradise | 15 | [JSON](./Lucia/Lucia-Chapter-1.json) |
| Chapter 2 — Paradise Lost | 18 | [JSON](./Lucia/Lucia-Chapter-2.json) |
| Lucia Optional Missions | 2 | [JSON](./Lucia/Lucia-Optional-Missions.json) |

### All Characters (Including Custom Character)

| Deck | Missions | Download |
|---|---:|---|
| Shared Optional Missions | 12 | [JSON](./Shared/Shared-Optional-Missions.json) |

Click the JSON link for your desired deck, then select
**Download raw file** to save it to your computer.

### Returning players

- **Jason:** If you already have Chapter 1, download Jason Chapter 2, Jason-exclusive optional missions and shared optional missions.
- **Lucia:** If you already have Chapter 1, download Lucia Chapter 2, Lucia-exclusive optional missions and shared optional missions.
- **Custom Character:** Download shared optional missions only.

Skip any packs you already have. Chapter 1 packs are provided for players missing those cards or wishing to update them. The seven packs contain 89 distinct cards with no overlap. Optional missions span both chapters and retain their individual prerequisites.

## Download and install

1. Click a JSON link above on GitHub.
2. Click **Download raw file** (the download icon in the file toolbar) and save the `.json` file.
3. Open your existing AI Dungeon adventure and navigate to **Story Cards**.
4. Click the three-dot menu (⋯). Export your existing Story Cards first if you want a backup.
5. Select **Import Story Cards**.
6. Choose **Add to existing** — “Keep your current Story Cards and add the imported ones.”
7. Click **Select file** and select the downloaded JSON file.
8. Complete the import. Repeat for each additional pack you need.
9. Check your Story Cards for duplicate mission IDs. If duplicates appear, retain the appropriate updated card, preserving personal edits and the active mission's pin state.

Do not choose the replacement option. All supplied cards are unpinned. Importing cards does not itself update mission progress or activate missions.

## Moving from Chapter 1 to Chapter 2

If you have an older Chapter 1 finale card, update it individually rather than importing the whole chapter again:

- Jason: Discharge Time (J023) should unlock What's in the Bag? (J024).
- Lucia: Discharge Time (L015) should unlock What's in the Bag? (L016).

The updated finale cards are in the respective Chapter 1 JSON files. You can copy their Entry and Notes into your existing finale card if needed, retaining its triggers and pin state. If you have already completed the finale, do not replay it: add the appropriate next mission to Available and Unlocked Missions in Plot Essentials. Preserve completed missions, actual injuries, finances, possessions and consequences. Begin Chapter 2 when ready and when the story circumstances support it.

## Playing missions

Only pin one mission card at a time. Check prerequisites, set the chosen mission as Active and remove it from Available. On completion, follow the card's Notes to update Plot Essentials and unpin it. Ongoing objectives may require leaving a card unpinned. Do not re-credit rewards or reset progress. Shared optional missions can be discovered naturally by all characters; exclusive missions are restricted to the named campaign.

If your adventure lacks a Mission Status block, add one reflecting your actual progress:

```
{Mission Status:
Active: None
Available: None
Completed: None
Failed: None
Unlocked Missions: None
Unlocked Questlines: None
Mission Consequences: None}
```

## Compatibility and limitations

These downloads contain mission cards only, not supporting world cards, scripts or updated Plot Components. Older adventures may lack supporting NPCs, locations, items or mission-management instructions. Starting a new adventure from the updated scenario provides the full experience. Some future questlines referenced in the cards are not yet available. Packs contain spoilers. The Add to existing workflow is based on the creator's current AI Dungeon interface; duplicate handling has not been independently tested.

Unofficial fan-made AI Dungeon adaptation; not affiliated with Rockstar Games or Take-Two Interactive. Includes original adaptation lore.
