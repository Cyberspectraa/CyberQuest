# The Fractured Island — Main Seven personal quests (CyberQuest 0.3.0-alpha.29)

The seven quests start through friendship dialogue. Kai's historical quest ID remains in saves even though the task now uses a lantern.

## Missed quests

With CyberNpc 0.45.42, a successful NPC departure moves accepted, unfinished personal quests to **Chronicle → Missed**. This includes quests ready to hand in. The entry explains who left. The server clears tracking for that quest and removes it from active objectives. There is no XP, completion credit or reputation penalty. Other quests stay active, completed quests stay resolved, and undiscovered quests stay hidden.

The server checks online players after a recorded departure and checks returning players at login. It preserves accepted progress in `CyberQuest.MissedPersonal` for recovery if the departure ledger is restored. A recovered quest does not take over the current HUD objective.

| NPC | ID | Quest | Objectives |
| --- | --- | --- | --- |
| Kai | `kai_choso_plush` | A Light in the Window | Craft a lantern and discuss leaving a light on |
| Katie | `katie_yarn` (existing) | A Little Yarn | Craft 64 `cybernpc:yarn` |
| Elara | `elara_lost_route` | The Lost Route | Craft map; compare notes about dangerous paths |
| Rowan | `rowan_welcome_meal` | A Table for Strangers | Craft 8 bread; discuss a welcome meal |
| Felix | `felix_fair_deck` | A Fair Hand | Craft 12 paper; discuss the old cards |
| Nadia | `nadia_failsafe` | The Last Failsafe | Craft 2 repeaters; plan a failsafe test |
| Orin | `orin_star_notes` | A Sky Worth Remembering | Craft spyglass; discuss the sky |

## Multiplayer check

1. Have two players accept Katie's quest. Track it on one player and log the other out. Leave an unrelated quest active.
2. Approach the Rift with Katie, close the farewell, then ask her to stay. Both quests must remain available.
3. Lead her back, confirm the goodbye and wait for the actual crossing. Verify the missed entry and HUD on the first player, then log the second player back in and check their Chronicle.
4. Repeat with a completed personal quest and one never accepted. Verify the completed entry and reward totals stay unchanged and no hidden quest is revealed.
