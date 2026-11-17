> 🐞 **One command checks the addon against your game and builds a report to paste into an issue.**

Type `/ens report` (or Settings > Data > *Copy a bug report*). One command does both jobs: it checks the addon against your game and builds a report to copy. It opens a window with the report: click in the box, then Ctrl+A and Ctrl+C. It changes nothing, and the last report is also saved in the SavedVariables file. A report and, for anything visual, a screenshot are usually all a fix needs.

The report, most useful first:

### Three lines to fill in

What happened, what you expected, how to make it happen again;

### The header

Addon version, client build and language, the data's date, the time;

### Right now

The open tab, the window size, text size, interface scale and screen size; the dungeon being checked and the key level, each with where it came from; whether you're in a key (its level and affixes); your group's size and how many specs are known; whether Composition shows your party or the planner; hosting (how many applications, the sort, the Fill plan, Auto-fill, reserved slots, as counts); the boss window (open or not, which boss, whether it's on the trash or the card, its size and text); which view each tab is on, the Dungeon tab's role filter, and how many trash rows you've hidden or moved (counts only); your spec and role. The planner slots and the last group checked are **specs only (never player names)**, never counting an applicant you're only previewing;

### Problems

Every check that failed or needs attention, each with the part of the addon it belongs to. None is left out;

### Lua errors

The addon's own recent errors with their first stack lines, how many times each happened, the version that raised them and the tab that was open. The addon keeps its last 10; errors recorded by BugGrabber, if installed, are included too (with BugGrabber installed it handles errors itself, and the report says so when it caught none from this addon);

### Recent activity

The last 25 or so things the addon did this session, with how long ago: tab changes, a listing made or ended, group and application counts, a key starting and ending, boss kills, Fill plan changes, invites sent, switches between your party and the planner. Counts and specs only, never names, and never saved;

- **Settings changed from the defaults** (window position left out) and how many other addons are loaded, naming any that share the same screens (Raider.IO, Premade Groups Filter, ElvUI, Details, WeakAuras and similar);

### Checks

The facts behind the problems list: the game functions, specs, spells, dungeons and affixes the addon relies on, your Group Finder listing, applicants and search results, your party, and (inside a key) what the game hides from addons and whether boss splits can be read. A check that only confirms something exists is folded into a count ("Client functions: 75 present"); a line stays when it carries a value worth comparing (IDs, counts, states); a part that doesn't apply where you are is one line ("Group Finder: not hosting, not checked").

The more is going on when you build it, the more it can check: hosting with an applicant, in a party, inside a dungeon or a key.

The first time in a session that the addon catches an error of its own, it says so once in chat ("Ensemble hit an error: /ens report builds a report."), never in combat or inside a key: it waits until you're out.

Nothing is sent anywhere: you copy it and paste it into your report. The report says whether error capture is active in your client.

> [!NOTE]
> Nothing is sent anywhere. You copy the report and paste it yourself.

---

← [[🐉 Boss Cards|Boss-Cards]] · [[⚖️ License|License]] →
