Adding NPCs
=

Creature Definitions
==
Creatures are defined and identified by their names in datatables/mob/creatures.tab, with their associated scripts, conversations, and mobile templates, amongst other parameters listed in their row. Adding a creature that is missing entirely starts here, if the mobiletemplate and conversation scripts are already in existence, otherwise you have to create those first.

Static Spawns
==
Static spawns can be defined/created in several ways. Some are spawned purely using scripts, such as those found in the masterspawner.script files (). Otherwise, those that use spawn_tables, or poi_spawner tables, or any of the other datatables in datatables/spawning generally are used in conjunction with theme_park.dungeon.generic_spawner.

To add a static spawn, first make sure that the worldsnapshot tab you are editing has all of the cells for it's buildings (if any) properly defined. If not, open the worldsnapshot in treexplorer and manually enter each cell below it's parent container's line.

Once done, attach the theme_park.dungeon.generic_spawner script to the parent object, if spawning in a building, or to a spawn_egg or area_spawner object if spawning in the world (TODO: make sure that bit about world spawns is accurate).

Then, under the objvars column, add the following for the spawn table:

    spawn_table|4|relpath/to/table.iff

Make sure that the end of line character is there with separators ( |$| )

Dynamic World Spawns
==
TODO

Instance Spawns
==
TODO: may be spawned by the scripts?