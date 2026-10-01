# FAQ

### I can't find a certain creature.

Check its biomes on [Spawning](Spawning). Some creatures are rare by design (bear, gorilla, panther, eagle). Fireflies only come out at night, and with Season System butterflies only fly in spring and summer. Operators can run `/wildcreatures spawntest creature` in the right biome to see whether the creature can spawn there (see [Commands](Commands)).

### There are too many or too few animals.

Change `spawns.globalSpawnWeightMultiplier` in `config/wildcreatures.json` and restart. `3.0` is the default, `1.5` halves all spawns, `6.0` doubles them. Single creatures can be tuned with their own weight, or turned off. See [Configuration](Configuration).

### A bear (crocodile, panther) attacks me when I try to breed it.

Hold its food in your hand **before** you walk up to it. Predators ignore players that hold their food, as long as you do not hit them. See [Breeding and Babies](Breeding-and-Babies#approaching-predators).

### My raccoon won't breed.

Raccoons and otters only breed when **both** parents are tamed. Tame two first, see [Taming](Taming).

### How long until a baby grows up?

Two Minecraft days (40 minutes of play) by default. Feeding the baby its food speeds it up. The time can be changed with `breeding.babyGrowUpTicks`.

### What happened to ducklings?

Since 2.0, ducklings are baby ducks. Old ducklings in your world turn into baby ducks automatically when they are loaded.

### Do beavers destroy my trees or house?

No. Beavers gnaw on logs and sometimes drop a stick, but they never remove a block.

### Do I need Fabric API on NeoForge or Forge?

No. Fabric API is only needed for the Fabric version. GeckoLib is needed on every loader. See [Installation](Installation).

### Does the mod have to be on the server and the client?

Yes, on both.

### Creatures don't appear in freshly generated chunks on NeoForge 26.3.

This comes from a bug in the NeoForge 26.3 beta. Creatures still spawn while you play, a few moments after the chunk is loaded. Details on [Spawning](Spawning#neoforge-263).

### Can I use the drops in my modpack recipes?

Yes. All items are normal items with IDs like `wildcreatures:shark_tooth` and can be used in data pack recipes, loot tables and tags. The full list is on [Items and Drops](Items-and-Drops).

### Where do I report bugs or suggest new creatures?

On our [Discord](https://discord.gg/NvfR6FNXys). Several features of 2.0, like tamable raccoons and the new icons, came from player feedback.
