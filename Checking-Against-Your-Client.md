Type `/kc verify`. It checks, in your client, everything that couldn't be confirmed when the addon was written and opens a report window (click in the box, Ctrl+A, Ctrl+C to copy):

- which client functions and events exist in this patch;
- every spec ID against the client, plus any client spec the addon doesn't know (e.g. Devourer's real ID);
- every class, raid buff and dungeon spell ID (exists, and whether its in-game name matches);
- this season's dungeon list (by map ID) and icons, your keystone, and (run it inside a dungeon) zone detection;
- this week's affixes and how each was matched;
- the key-completion function run history relies on, and how many keys are recorded;
- your Group Finder listing and applicants (whether applicants expose their spec);
- Group Finder search results (run it after searching for a Mythic+ dungeon): whether members' specs can be identified, and that the listing marker and tooltip hooks are attached;
- your party's specs, and (inside a key) whether the game hid any party information from addons;
- the functions the addon can do without, and what you'd lose if one is missing (your rating on the Sign Up line, reading your talents, noticing when chat is blocked, the leader check on Invite, requesting the season's dungeon list);
- (inside a key, with Mythic Dungeon Tools) whether enemy forces can be read, so the boss window can follow your route;
- what is still marked unconfirmed in the data.

For the most complete report, run it while hosting a listing with at least one applicant and while in a party. It changes nothing; the last report is also saved in the SavedVariables file.

`/kc verify season` is for updating the addon: one copyable block with the game's current Mythic+ dungeon pool (challenge and instance map IDs, timers), each dungeon's bosses from the encounter journal with their abilities' spell IDs, and this week's affixes, each marked as already in the addon or NEW. Open the Group Finder's Mythic+ tab first so the game has loaded the list.
