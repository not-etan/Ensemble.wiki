> 📥 **Who's applying, and who should you invite?**

While you host a dungeon listing, every applicant (or premade applying together) gets a color-coded fit rating against your current party and the key you're running. The rating answers one question: **how good a pick is this person for this slot?** A listing for anything else (a raid, a quest, PvP or a custom group) gets none of this: no ratings, no panel by the Group Finder, no Fill group or Auto-fill, and the Applicants tab says why it's empty.

| Rating | Color | Fit score |
|---|---|---|
| Great | Green | 80 to 100 |
| Good | Blue | 45 to 79 |
| Fair | Amber | 15 to 44 |
| Poor | Red | below 15 |

### Fit score

Every rating is shown with an icon and the word, plus a score from 0 to 100. With a lot at stake, 100 is as good as the best spec of their role could be for this slot and 0 no better than the weakest. Applicants whose role is already filled are always Poor.

### Group after

A separate line in plain words says whether the group is OK once they join: "Ready", or what's left ("1 missing (Poison dispel), 1 thin (Interrupt), 1 slot open"). It uses the same needs as the Needs panel and is never a second score. It's on every applicant card, each row under the Composition slots (short form, the full line on hover), each row of the panel beside the Group Finder, Compare, the breakdown and Blizzard's applicant tooltip.

### What the score measures

The gaps a player closes for your group, counted by how serious each one is: a critical gap counts 5, a high one 4, a medium one 2 and a low one half a point. A need that is only thin counts less than half of a missing one (a little more from +12), and raid buff synergy adds a little. So a bigger fix still rates higher, but one very heavy mechanic no longer pushes every other useful pick down to Poor: a player who brings your only battle rez reads Good even when someone else covers a critical dispel.

### How much is at stake

The full 0-100 scale is used only when the best and the weakest pick are far apart (more than one high-severity fix). When little separates them, ratings stay close together around 70 instead of being stretched from 0 to 100, and when almost nothing does, the card says there's no real difference and to decide on experience. Experience still counts in the score either way.

### Groups applying together

A premade gets one rating for the slots it would fill, measured against the best and the weakest group that could really fill those slots. It answers "how good is this pair for these two slots", not "how good is each member": once one of them fixes your biggest gap, even the best possible partner adds little, so a pair can rate higher than its two members would alone.

### Critical gaps first

A critical gap is a critical dungeon need that's missing, or a critical gap such as no interrupts. An applicant who **fully** closes one, with a dependable ability of their own, never rates below anyone who doesn't, whatever their experience. One who only **partly** closes it, with a weaker source (a talent, a pet, a long cooldown, a conditional or unconfirmed ability, or a spec the game hasn't shared yet: a Shadow Priest's Mass Dispel, a Warlock's Imp), still gets credit for it, but less: at least halfway between the weakest pick and the best pick that closes nothing, and never raised past that. In Temple of Sethraliss with a Protection and a Fury Warrior at +12, a Shadow Priest covering Imbued Conduction with Mass Dispel alone rates Good, well below the Elemental Shaman's 100.

### Experience

When the key level is known and the game shares it, each applicant's best run of the listed dungeon this season (Blizzard's own per-dungeon score) is weighed against the key level: timed at or above the key = 100, timed up to two below = 80, lower or over time scales down, no run of this dungeon = 30. The score blends it with the pick rating: 10% up to +5, 20% at +6 to +9, 30% from +10. With no key level or no data the score is the utility fit alone, never a penalty. Cards show "best here +14", the breakdown shows both parts ("Utility 82, experience 100").

### Host coaching

An applicant who closes the group's last missing dungeon need is headlined "Fills your only gap: ..." (or "Fills all your gaps: ..."). At keys up to +9, a less experienced applicant who fits well gets a note that it's a good key to give them the run.

### What we need

The "What we need" button (Applicants tab, the panel by the Group Finder, and the Plan tab while you're in a party) opens a short line for your listing's description, such as "LF 2 DPS. Need: Poison dispel, Brez. Nice to have: Kicks.": open roles, then confirmed missing needs, then thin ones, kept to about 120 characters. The game doesn't let addons fill in the listing, so it opens in the copy window.

### Why this score

*Why 78?* under the rating opens the score taken apart: each gap the applicant closes or opens and how many points it counts ("+4 fixes missing battle rez", "+2 shores up Magic dispel for Imbued Conduction"), raid buff synergy, then each step that leads to the final score: where they sit between the best and weakest pick for their role, how much is at stake, how their experience blends in, and the critical-gap rule when it applies. For a group applying together it names the best group it was measured against.

### Waiting time

Every applicant card (and the panel beside the Group Finder) shows how long they've been waiting ("waiting 2:40", amber after 3 minutes), counted from when the addon first saw them (a /reload restarts the count).

### In the Group Finder itself

Hovering an applicant in Blizzard's list adds their fit rating, headline, "Group after:" line and biggest reason to the game's own tooltip (Settings > "Fit ratings in applicant tooltips").

### Breakdown

Click an applicant to see the utility their spec brings, what it adds to your existing classes, where it overlaps, which of the dungeon's requirements it covers, and every gap still left after inviting them with the classes that could cover it.

### Looking ahead

With other slots still open, the headline looks ahead ("OK if the last slot brings Poison dispel, e.g. Balance Druid") and the notes name the best way to fill the rest. The look-ahead doesn't change the rating.

### Key level

Set it with the -/+ buttons (or it's read from your own keystone when it matches).

### Group Finder panel

A compact version of the list docks under the Group Finder window while you host, as wide as the window with applicants in two columns. "Dock right" in its header moves it beside the window instead (single column); "Dock below" moves it back. Drag it anywhere to move it freely; it stays there until you click its "Dock" button, or tick "Keep the panel docked" in Settings. Turn it off in Settings.

### Invite

Each applicant card (and each row under the Composition slots) has an Invite button that invites that application to your group, a premade group as one. It changes to "Invited" afterward. It's off, with the reason in its tooltip, when you're not the leader or an assistant, when the group has no room for them, or when they've already been invited.

> [!NOTE]
> Ensemble only invites when you click.

### Fill group

A band at the top of the applicant cards looks for a full group among your applicants (your party, anyone already invited, and applicants for every open slot: always one tank, one healer and three DPS) that covers what the key needs, and invites it with one click: the **Fill group (4)** button glows while a group passes, the four cards are tagged IN PLAN, and a dot shows on the Applicants tab when you're on another tab. Click the band for the full plan: each player, the group after they join, why this group (the highest total fit of the groups that pass, and the next best; a group applying together has one rating, counted once for each of its players, so a strong pair competes fairly with two single applicants), and who was skipped. When nothing passes yet, the closest group's cards are tagged **CLOSEST** (hover the tag for a one-line summary) and the band says how short it is ("Closest group: short of 1 - passes Standard"). The plan lists that group and each thing it's short of once, with the rule it breaks ("Thin Kick rotation: Strict wants it not thin", "No Bloodlust: a must; nobody applying brings it (Shaman, Mage, Evoker or Hunter)"), says when a lower level would let it through ("would pass at Standard"), and names a group that would pass with a repeat class when that's the only thing in the way (see below). When there aren't enough applicants for a full group yet, it shows the **best so far** for each open slot that has applicants and which slots nobody is applying for. These are shown so you can invite by hand if you want to; Fill group itself still only invites a full group that passes. The line under the dungeon picker adds the pool check: "Pool covers every need", or "Nobody applying brings: Bloodlust". The click plans again on the latest applicants and invites only if the group is the one you saw; right after the plan changes, the button waits a moment so a click never lands on a group you didn't see. If someone declines, the slot reopens and the plan picks a replacement by the same rules. Never a partial group: nothing is invited until a full one passes. Ensemble only invites when you click.

### How complete the group must be

Settings > Fill group sets the level. *Relaxed*: no critical need missing. *Standard*: no critical or high need missing (battle rez is a high need, trash included). *Strict*: nothing medium or worse missing, and no critical or high need thin. *Match the key level* (the default) uses Relaxed up to +6, Standard from +7 and Strict from +12. Needs you untick in What to check stay out. A need only counts when someone brings it from a dependable source: optional talents count (if "Count optional talents" is on), but pets, conditional and long-cooldown abilities, unconfirmed ones and players whose spec the game hasn't shared don't, so a Mass Dispel or an Imp can't make a group pass. A Holy Paladin's Intercession counts as a thin battle rez when no Death Knight, Druid or Warlock is in the group: enough for Relaxed and Standard, not for Strict.

### Always require

On top of the level, each dungeon has its musts: Bloodlust, plus every need the dungeon's boss cards list (Den of Nalorakk: Poison dispel for Toxic Spores, interrupts for Winter's Shroud, Magic dispel for Glacial Torment, Freedom for Rimeshatter). Low-severity ones start unticked. Untick any, or "+ Add a need" from the dungeon's other needs (trash); "Reset needs" puts back Bloodlust and the boss needs. Both buttons sit right under the dungeon's list. They follow the key the Applicants tab is on (your listing, the dungeon you're in, or your pick there), else your keystone, and the note under them says which; you can pick another dungeon to edit, and they're saved per dungeon. A must passes when it isn't missing; Strict also wants it not thin. A missing must stops every level. A must that passes but is thin shows "(thin)" in the plan and is listed with the thin needs.

### One player per class in each role

Fill group never plans two players of one class in the same role (Settings > Fill group, on by default). A Restoration and an Elemental Shaman together is fine; two Shaman DPS (Elemental and Enhancement, say) aren't. It counts your party (you included), players you've invited and reserved slots, so an applicant whose class already holds that role shows as SKIPPED ("same class as Vexa (DPS)"), and a premade that repeats a class in a role is skipped. Between two applicants of one class, the better fit for the group wins (the tiebreaks below only on a tie). When only a repeat would pass, the plan names that group ("Passes Strict with a repeat class: ..."), so you can invite it yourself; your own Invite clicks are never limited.

### Ties

When two applicants (or two whole groups) rate the same, the one with the higher best timed run in this dungeon goes first, then the higher score in this dungeon, M+ rating and item level, then whoever has waited longer. A player with no run of this dungeon counts as none; a premade uses the average of its members. Fill group and every Applicants sort use the same order, and "Why this group" says what broke a tie ("Tied with Tor in Brenna's place: Brenna's best timed here is higher, +14 vs +12"). Talents aren't readable for applicants, so two players of one spec are compared as the same build.

### Who can be invited

A minimum M+ rating and a minimum item level, each from *Suggested for the key* (the rating from timing every dungeon two levels below the key, the item level that a key two levels lower drops at the end of the run, read from the game; both off up to +6), *From my listing* (your listing's own minimums) or *Custom*. The "-" and "+" buttons switch to Custom, starting from the number shown. When the game gives no end-of-dungeon item level (it answers 0 in patch 12.1.5), the suggestion uses this season's loot table instead: 295 at +2 up to 311 at +10 and up, so the suggested minimum stops rising at +12. `/ens report` says which one it used. Also skip players with the game's leaver flag, and players the game sends no rating or item level for. A premade applying together is all or nothing. Skipped applicants stay on the list, dimmed, tagged SKIPPED with the reason.

### Auto-fill

Tick "Auto-fill" on the band to be told when a full group passes, for this listing (Settings > Fill group can turn it on for every new listing). After a short wait (15 seconds by default, so more players can apply) you hear a chime and see the plan: the panel by the Group Finder turns into the plan with Review and Fill group, and when both the window and the Group Finder are closed, a small pop-up shows it instead. Auto-fill never invites by itself: you click Fill group. "Back to list" (or a plan that stops passing) puts the applicant list back. The sound is Ensemble's own chime by default; Settings > Fill group can switch it to the game's ready-check sound (the Play button lets you hear it) or turn it off. With game sound turned off, neither plays.

### One click or one per click

The first fill tries every invite on one click and checks a few seconds later that the game took them all. If it took only some, the button becomes "Invite next (2 of 4)" and invites one player per click from then on, until the next game update. `/ens report` shows how the last fill went, and after a fill that sent every invite on one click it keeps saying so until the next game update.

### Reserve a slot

Hold an open slot for a friend who's joining, so Fill group plans and invites only the rest. Click **Reserve a slot** on the Fill group band (or in Settings > Fill group), pick their spec (required: it decides what the slot brings, and the role follows it) and, if you like, type their name: Saved players matching what you type are suggested first, then your online friends, Battle.net friends (on a Retail character in this region) and guildmates, each tagged with where they're from (guildmates with their M+ rating). **Browse** opens the same people in a list beside the dialog, with a search box and "Show offline". Picking a saved player fills their name and default spec (you can still change it; their specs are listed first); picking anyone else fills their name and narrows the spec menu to their class, since the game doesn't share another player's spec. A person shows once, under Saved players when they're saved. Picking never saves anyone. "Save this player" (ticked) adds a new name, or a spec that isn't on their list yet, to Saved players (up to 100; when the list is full, the reservation still goes through and the dialog says the player wasn't saved). The reserved slot counts like a player for Needs, the strictness check and the musts (dependable sources only, as for applicants). Applicants who only fit that role rate Poor with "the last DPS slot is reserved"; if your friend applies through the listing, their card says the slot is theirs and Invite still works. The band says "Group ready (1 slot reserved for Ann)", or "Every open slot is reserved" when there's nothing left to fill. You can reserve more than one slot (a duo). Players you've already invited count as taking their slot, so a reservation can't take a role an invited player holds. When you invite the friend you named (with any Invite button: Ensemble's, Fill group's or the Group Finder's), their reservation steps aside so the slot isn't counted twice: if the invite times out while you're still listed, it comes back (when the slot is still free); if they decline, it stays released. Nothing is posted to chat either way; the band's "Reserved (N)" count shows it. Unnamed reservations are never released this way. Your friend's card also stays visible with "Hide Poor" on. Realms are matched without spaces or hyphens, so "Ann-Azjol-Nerub" and "Ann-Area 52" work as typed. A reservation ends when that player joins (matched by name and realm), when you release it (the band's "Reserved" button: back to Fill group), when the group is full, or when the listing ends; a `/reload` while you're listed keeps it. Game limits: addons can't change your listing, so players keep applying for the reserved role, and an invite you send your friend outside the Group Finder isn't visible to addons, so you set the reservation yourself.

### Past keys together

From your own History, each applicant card, its breakdown and Blizzard's applicant tooltip say how your keys with them went: "With you: 2 timed, 1 over time" (nothing when you've shared no recorded key). Only keys recorded from 1.5.0 on count (they're saved with each player's name and realm, so two players with the same name on different realms stay apart). Settings > Group Finder sets what counts as a failed key: *Over time only* (the default), *Over time and abandoned*, or *Over time, and abandoned at +12 and up* (at high keys a group often abandons a key it can't time). History can't tell who left or why a key was abandoned. Someone counts as "failed with" when you have more failed keys with them than timed ones, so one bad key never outweighs good ones.

### Past keys in Fill group

Settings > Fill group has "Prefer players I've timed with" and "Players I've failed with: Lower priority / Skip", both off by default. Prefer and Lower priority only choose between groups that already pass: they never make a failing group pass or a passing group fail, so the key's needs always come first. Each player counts 5 points at Relaxed, 3 at Standard, and only breaks ties at Strict (Match the key level follows its level). Skip works like a filter: they stay on the list, dimmed and tagged SKIPPED with the reason ("past keys: 2 over time with you").

### Past keys in the rating (optional)

"Show past keys in pick ratings" (Settings > Group Finder, off by default) adds the same points to the fit score, with a "Past keys" step in *Why N?* after the experience step (when the score can't go past 100 or below 0, the step says so: "+5, capped at 100"). Someone who fully closes a critical gap still never rates below anyone who doesn't. With it off, ratings are exactly as before.

### Compare

Click "Compare" on two applicant cards to see them side by side: fit, utility, experience, M+ rating and item level (the better value in green), the missing utility only one of them brings, the dungeon needs each one closes, their overlaps, and a one-line verdict. Pinning a third replaces the oldest; click "Pinned" to unpin.

### Sort and filter

Sort the cards by Fit (utility plus experience), M+ rating, item level or **Past keys** (players you've timed keys with first); every sort breaks ties the same way (see *Ties* above), and tick "Hide Poor" to hide applicants rated Poor (a player in the Fill plan always shows). The panel beside the Group Finder keeps its fit order.

### Opens on its own

When you list a group for a Season dungeon, the window opens on the Applicants tab automatically (untick "Open Applicants when you list a group" in Settings to stop it). It only triggers when a listing is created, not on edits or `/reload`, and never in combat.

---

← [[🧩 Composition|Composition]] · [[🔎 Groups You Could Join|Groups-You-Could-Join]] →
