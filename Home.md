@ct-martin's notes on MobArena:

# Issues
_Shorthand: GH = GitHub Issue, PR = GitHub PR, DBO = dev.bukkit.org Issue. A `/` indicates they are directly tied (such as cross-referenced), a `,` indicates they are the same thing but independent._

## Has PR
* Prevent teleporting back into arena (GH#313/PR#330)

## Bugs
* Soft restore (GH#242, GH#271)
* Ice/water problematic (GH#249)
* Randomly invincible zombies (GH#255/DBO#1476)
* Enderdragon not dying (GH#273)
* Edge cases with player leave detection (GH#273)
* In hard mode zombies can't break doors (GH#274)
* Player's flying mode not restored (GH#352)
* Doesn't play well with Forge mod mobs (personally I think this should be under "features") (GH#359)
* Restore prev. scoreboard instead of main (GH#366, GH#375, GH#387)
* After disconnet while in lobby, tries to reset (already gone) player's data (GH#389)
* Java 7 is EOL, switch to Java 8 (GH#404)
* Change deprecated API calls (GH#406)

## Enhancements (minor additions)
* Put spectators in spectator mode (GH#213, added comment)
* Wave descriptions for chat (GH#216)
* Make brewing stands RepairableContainer(s) (GH#277)
* Make cauldrons RepairableBlock(s) (GH#277, does this already work?)
* Add a metadata tag to mobs spawned by MobArena (GH#365)
* Support names (instead of numbers) for potion metadata (GH#382)

## Features (major additions)
### Announcements, Chat, similar
* Additional announcements (GH#212, GH#272)
* Use MC's titles for wave numbers (GH#272)
* Use prefix for player arena chat (GH#395)
### Commands
* Command tab-autocompletion (GH#405)
* Command to see who's ready (GH#396)
* Command to mark a player as ready (GH#407)
### Leaderboards
* Leaderboards & statistics (GH#162, GH#283, GH#284)
* Hologram leaderboards (GH#355)
### More flexible rewards
* More item metadata (such as lore) (GH#212, GH#272)
* Allow commands for rewards (GH#334, #346)
* Option to only give rewards of most recent wave w/ rewards (GH#346)
* Specifying whether rewards are all or random one (GH#386)
### Lobby
* Join/leave signs (GH#392, PR#385)
### Waves / Timings
* Sub-waves (GH#259)
* Incrementing wave lengths (GH#261)
* Clear wave(s) before next (GH#262)
* For clearing wave before next, delay after clear (GH#334)
### Waves / Boss & Mob Customization
* Specified mob spawn locations (GH#260)
* Boss-specific spawnpoints (GH#282)
* Multiple bosses in a wave (GH#354)
* Stackable mobs (GH#227)
* Custom mobs (GH#351)
* Allow external `/summon` (GH#275)
* Boss Bar for bosses (GH#370)
### Waves / Other
* Multiple player spawns (GH#371)
### Other
* Option for having players bring their own gear (GH#346)
### Integration requests
* PhatLoots integration (note from me: let them handle loot if enabled?) (GH#219)
* Integration w/ MagicSpells (GH#347)
* Integration w/ MythicMobs (GH#362)
* Pay-to-use doors, etc. (personally think plugin recommendation(s) in docs would be easier) (GH#360)
* Perms for buying classes (personally think should be fixed w/ docs on perms and store plugin recommendation(s)) (GH#345)

## Check back on (was a good reason not to do, but possibly can now)
* Recheck into entity aggro range (GH#264)
* BungeeCord does screwy things w/ chat (GH#311, GH#320)

## Fix with docs
* YAML doesn't like plain `&`s - should use single quotes around strings (only if 1st char of string?) (GH#372)

## Needs more info / should be closed(?)
* Possible compatibility issue with inventory plugin (GH#310, GH#369)
* Arena not working (GH#367)
* Random wolves (GH#378)
* Class signs not working (GH#388)