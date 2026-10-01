# Breeding and Babies

Since 2.0, 17 creatures breed and raise babies. Breeding works like with vanilla animals: right-click two adults of the same kind with their food, they show hearts, and a baby appears.

## Breeding food

| Creature | Food |
|---|---|
| <img src="images/items/deer_spawn_egg.png" width="24"> Deer | Wheat, Apple, Sweet Berries |
| <img src="images/items/wild_boar_spawn_egg.png" width="24"> Wild Boar | Carrot, Potato, Beetroot |
| <img src="images/items/bear_spawn_egg.png" width="24"> Bear | Sweet Berries, Glow Berries, Honeycomb, any fish |
| <img src="images/items/owl_spawn_egg.png" width="24"> Owl | Raw Rabbit, Raw Chicken |
| <img src="images/items/raccoon_spawn_egg.png" width="24"> Raccoon | Sweet Berries, Glow Berries, Apple (**tamed only**) |
| <img src="images/items/beaver_spawn_egg.png" width="24"> Beaver | any Sapling, Apple |
| <img src="images/items/duck_spawn_egg.png" width="24"> Duck | Wheat, Melon, Pumpkin and Beetroot Seeds |
| <img src="images/items/eagle_spawn_egg.png" width="24"> Eagle | Raw Rabbit, Raw Cod, Raw Salmon |
| <img src="images/items/gorilla_spawn_egg.png" width="24"> Gorilla | Melon Slice, Apple, Bamboo |
| <img src="images/items/panther_spawn_egg.png" width="24"> Panther | raw meat (beef, porkchop, chicken, mutton, rabbit) |
| <img src="images/items/snake_spawn_egg.png" width="24"> Snake | Egg, Duck Egg, Raw Rabbit |
| <img src="images/items/meerkat_spawn_egg.png" width="24"> Meerkat | Spider Eye, Egg |
| <img src="images/items/flamingo_spawn_egg.png" width="24"> Flamingo | any fish |
| <img src="images/items/crocodile_spawn_egg.png" width="24"> Crocodile | raw meat (beef, porkchop, chicken, mutton, rabbit) |
| <img src="images/items/otter_spawn_egg.png" width="24"> Otter | any fish (**tamed only**) |
| <img src="images/items/crab_spawn_egg.png" width="24"> Crab | Kelp, Seagrass |
| <img src="images/items/orca_spawn_egg.png" width="24"> Orca | any fish |

Raccoons and otters only breed when both parents are tamed. Their babies belong to the same owner. See [Taming](Taming).

**Do not breed:** shark, jellyfish, mussel, scorpion, butterfly and firefly.

## Approaching predators

Feeding a bear, crocodile or panther sounds dangerous. To make it possible, **predators ignore players that hold their food** in the main or off hand. If you hit them first, they fight back as usual.

## Babies

- Every creature has its **own baby model**, not just a shrunk adult: spotted fawns, striped piglets, fluffy owlets, yellow ducklings, cubs, pups and chicks. Baby animations are quicker and bouncier.
- Babies **grow up after 48000 ticks** (two Minecraft days). Vanilla animals need one day. You can change this with `breeding.babyGrowUpTicks` in the [Configuration](Configuration).
- Feeding a baby its food makes it grow up faster, like vanilla babies.
- Babies follow their parents, **never attack** and run away when they get hurt.
- Bred babies never despawn.

## Raccoon litters

Two tamed raccoons have a litter of **1 to 3 babies** instead of a single one. The litter size is set by `breeding.raccoonMinLitterSize` and `breeding.raccoonMaxLitterSize`.

## Ducks and duck eggs

Ducks also have a second way to get babies: they lay a **Duck Egg** every 5 to 10 minutes. Throw it like a chicken egg and a baby duck may hatch: one in 8 eggs hatches, and now and then four babies come out at once.

Before 2.0 there was a separate "Duckling" creature. Ducklings are now simply baby ducks, and old ducklings in your world turn into baby ducks automatically.

## Turning breeding off

Set `breeding.enableBreeding` to `false` in the config. Animals then no longer fall in love. Babies that already exist still grow up.
