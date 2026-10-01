# Commands

All commands start with `/wildcreatures`. Everything except the help needs operator rights (permission level 2).

| Command | What it does |
|---|---|
| `/wildcreatures` | shows a short help |
| `/wildcreatures reload` | reloads `wildcreatures.json`. Behavior and breeding values apply right away, spawn settings and stats after a restart. |
| `/wildcreatures debug` | shows a few loaded config values in chat, to check that your changes were read |
| `/wildcreatures spawntest <category> [attempts]` | checks natural spawning around you (see below) |

## spawntest

`<category>` is one of:

| Category | Creatures |
|---|---|
| `creature` | land animals, crabs on beaches |
| `water_creature` | shark, orca, jellyfish, mussel, crabs in the ocean |
| `ambient` | butterfly, firefly |

`[attempts]` is the number of random spots to test, from 1 to 5000 (default 200). The spots lie within 64 blocks around you, in loaded chunks only.

For every spot, the command looks up which creatures the biome can spawn and runs the same checks the game uses for natural spawning: the right ground or water, light level, space for the creature and its own spawn rules. The result is a list like this:

`wildcreatures:deer: 84/71`

The first number says how often the deer was in the spawn list of the tested spots, the second how often the spot would really have allowed a deer to spawn. If the second number is 0 everywhere, something stops that creature from spawning there, for example a config switch, the wrong biome or a modded biome that is not in a vanilla biome tag.

Vanilla animals show up in the list too, which is handy for comparing.

Tip: fireflies only count as valid at night.
