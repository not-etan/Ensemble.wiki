> ⚙️ **Settings, affixes, history and slash commands.**

### What to check (Settings > What to check)

Every need, grouped like Needs, with a switch per group and per need: untick one (for example Soothe or Bleed cleanse) to leave it out of every check, rating, suggestion, plan and listing marker. Also: raid buffs & synergy, this week's affixes, tank-buster requirements, hide low-severity requirements, count optional talents.

### Weekly affixes

This week's affixes are read from the game and filtered by key level (+5 to +11 the week's Xal'atath's Bargain, +7 Fortified or Tyrannical, +10 both, +12 Xal'atath's Guile instead of the Bargain). Needs shows "Affixes at +N" with each active affix and its advice, and the utility they call for appears in the matching need's row, tagged "(affix: ...)". Those needs flow into the analysis, the assignments and applicant ratings. The level comes from the Applicants tab's setting, then the key that is running in that dungeon (so it's right inside someone else's key too), then your own keystone; when unknown it assumes +10 and says so.

### History

Every Mythic+ key you start is recorded on your own machine when it ends (timed with its upgrade, over time, or abandoned if you leave): dungeon, level, time against the timer, deaths, affixes, the group's specs and the gaps it had. The right side compares your timed rate with and without each gap once there are at least three finished keys on each side, plus a per-dungeon summary. Filter by dungeon, untick "Record my keys" to pause, or clear it (two clicks); `/ens reset confirm` also clears it. A `/reload` or reconnect inside a key keeps the run. Keeps the last 500 keys; practice runs are skipped. Each finished key gets a **lesson** line ("Over time with no Bloodlust / Heroism and no Poison dispel...", "Timed despite no battle rez"). The list shows the newest 50 keys; "Show 50 more" adds the next 50.

### Boss splits

Each key also records when every boss died on the key's timer and the deaths in each stretch (from the key's own objectives, as Blizzard's tracker shows them, or the boss kill itself). If the key's timer can't be read, the bosses are listed in the order they died, without times. The run shows a "Bosses:" line, each boss with the difference from your best timed run of that dungeon (amber slower, green faster). The run compared is your fastest timed run at the same key level, or at the nearest level you've timed (the higher one on a tie), so a +15 isn't measured against a +8; hover the line to see which run it is. An over-time key with no utility gaps says where the time went: "the most time went between Merektha and Galvazzt (+4:00 vs your best timed +12, 4 deaths there)". A boss that died during a loading screen or a `/reload` is marked with `*`: its time is when it was seen. Failed pulls show on the same line: "wiped 2x, best 12%" is two wipes on that boss, the lowest health it reached (from the game's report of the bosses at the end of a pull; for a fight with several bosses, the one with the most health left), including a boss you never killed. Anything the game hides inside a key is left out.

### Season changes

The addon checks the game's Mythic+ dungeon list against its own data. If they stop matching (a new season), you get one chat warning naming what changed and a banner under Needs until the data is updated.

### Window size and text size

Drag the bottom-right grip to resize the window. A bigger window gives the panels more room; the text stays the same size. Text size is its own setting: Settings > Appearance > Text size (80% to 125%). A button label too long for its button at a larger size uses a slightly smaller size (never smaller than at 100%), so it isn't cut short. The boss window and the Group Finder applicant panel always sit on top of the main window. Click "Unlocked/Locked" in the title bar or tick "Lock window" in Settings to stop moving and resizing.

### Colors

Settings > Appearance sets the accent color with a color wheel, a hex box (e.g. `#A78BFA`), ten presets or "Use my class color". The accent colors the window's "A Mythic+ Companion" subtitle, the active tab, headings and highlights. Changes apply instantly.

### Settings

One window with sections down the left: *General* (presets, which group Composition and Plan show, the Essentials view on every tab, explanations, auto dungeon, auto-open on listing, minimap button, the tour and tips), *What to check*, *Group Finder* (applicant panels and tooltips, past keys together, listing markers, the Sign Up line), *Fill group* (how complete the group must be, reserved slots, the musts per dungeon, who can be invited, one player per class in each role, past keys, Auto-fill), *Saved players* (people you play with: add, default spec, more specs, remove; kept on this computer for all your characters, never in `/ens report`, party posts or share strings), *Party chat*, *Boss cards* (auto-open, all roles, fade in combat, lock, text size), *Appearance* and *Data* (record keys, clear history, reset everything, copy a bug report, Sources). Resetting everything (also `/ens reset confirm`) wipes saved comps, the planner comp, every setting, run history, saved players and reserved slots, boss-card edits, Bloodlust timing, boss order, Fill group musts, the tips you've seen and the error log, and clears this session's hand-picked assignments and boss progress; it can't be undone. Hover any option for a one-line explanation; each section has its own *Reset section*. **Presets:** *Learning* or *Expert*, then adjust anything. The addon is also listed in Blizzard's Options > AddOns.

> [!WARNING]
> Resetting everything can't be undone.

### Slash commands

| Command | What it does |
|---|---|
| `/ens` | Open or close the window |
| `/ens minimap` | Show or hide the minimap button |
| `/ens report` | Check the addon against your game and build a report to copy |
| `/ens reset confirm` | Reset all saved data and settings |
| `/ens help` | List these commands |

Everything else (tabs, the planner or your party, the dungeon, lock, text size, the applicant panel, the glossary, What's new, sources, the tour, best key and the boss window) is done with the window's own buttons and Settings.

---

← [[🗝️ Plan|Plan]] · [[🐉 Boss Cards|Boss-Cards]] →
