# Entity Registry — Categorized

Source: full `minecraft:entity_type` registry dump. ~703 entries total. Accurate as of Alpha 5. Please report to Katu in discord if this list needs updating.

## Mobs

Status: **Hostile** = attacks on sight · **Neutral** = attacks when provoked · **Passive** = never attacks

| Name | Status | Tameable | Breedable | Ambient | Notes | Entity ID |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| Aerolope | Neutral |  | wheat / cloud berries |  | Rams nearby entities goat-style, but only when goats are in range. Not rideable. Give cloudshroom → knocks off a horn (clear/rainy/thunder per type). | delighto_flight:aerolope |
| Allay | Passive |  |  |  | Collects items matching a held item | minecraft:allay |
| Apple Cow | Passive |  | wheat |  | Shear for Apples | apple_cows:apple_cow |
| Arapaima | Passive |  | fish feed |  | Bucketable (babies only; right-click adult with empty bucket → milk bucket). 2-part entity (head + tail). Avoids players. | fintastic:arapaima |
| Armadillo | Passive |  | spider eye |  | Rolls up when threatened | minecraft:armadillo |
| Artemia | Passive |  | dried kelp |  | Bucketable. Schooling. 4 variants (artemia, beavertail, thai, hounen). Hounen variant slowly bonemeal-grows nearby crops. Avoids predator fish. | fintastic:artemia |
| Axolotl | Neutral |  | tropical fish bucket |  | Attacks aquatic hostile mobs on sight | minecraft:axolotl |
| Axolotl Pet Enderman | Passive |  |  |  | Ancient pearl (1/3 chance). 30 HP, 8 atk. Not water-sensitive. Defends owner, retaliates when hit. Not eye-contact provoked. Right-click to store in pearl. | endermanoverhaul:axolotl_pet_enderman |
| Baby Foliaath | Passive |  |  |  | Young-stage mob; harmless | mowziesmobs:baby_foliaath |
| Badlands Enderman | Neutral |  |  |  |  | endermanoverhaul:badlands_enderman |
| Bamboo Creeper | Neutral |  |  |  |  | creeperoverhaul:bamboo_creeper |
| Bat | Passive |  |  | ✓ |  | minecraft:bat |
| Bee | Neutral |  | any flower |  | Attacks when hive disturbed or provoked | minecraft:bee |
| Bee Queen | Neutral |  |  |  | Boss | the_bumblezone:bee_queen |
| Beehemoth | Neutral |  |  |  | Boss | the_bumblezone:beehemoth |
| Beetle | Passive | melon seeds | melon seeds |  | TamableAnimal; can sit; drops carapace + slime ball; carapace used for beetle armor | roots:beetle |
| Bighorn Sheep | Passive |  | wheat |  | Extends vanilla Sheep; shearable (color-matched wool via loot tables); drops mutton | twilightforest:bighorn_sheep |
| Blazefish | Passive |  |  |  | Bucketable (lava bucket); PanicGoal + AvoidEntityGoal(Player); blaze sounds; Nether lava fish | netherdepthsupgrade:blazefish |
| Boar | Passive |  | carrot / potato / beetroot |  | Drops raw porkchop; also tempted by carrot on a stick; 0.2% player-kill chance renames drop to "boarkchop" | twilightforest:boar |
| Bonefish | Passive |  |  |  | Bucketable (lava bucket); schooling (max 6); clears all potion effects on tick; Nether lava fish | netherdepthsupgrade:bonefish |
| Butterfly | Passive |  |  |  | Catchable with Catching Net; passively pollinates crops; cannot breed; no loot or XP drops | longwings:butterfly |
| Butterfly | Passive |  |  | ✓ | 5 color variants; flees frogs and sprinting players; cannot breed; no meaningful player interaction | reanimal:butterfly |
| Cacofey | Passive | Galeberries Cookie |  |  | Flying fae familiar; 3 modes (Follow/Stay/Wander); attune with Hex Focus for auto-harvesting crops; spawns in jungle; 10 HP | hexalia:cacofey |
| Cactem | Neutral |  |  |  | Can trade (like piglins) | cnb:cactem |
| Camel | Passive |  | cactus |  | Rideable | minecraft:camel |
| Capybara | Passive |  | sugar cane / carrot / wheat / apple / melon slice |  | Panics when hurt; no attack goals | reanimal:capybara |
| Cat | Passive | raw cod / raw salmon |  |  | Tameable | minecraft:cat |
| Cat Trader | Passive |  |  |  | NPC trader | milotrader:cat_trader |
| Caterpillar | Passive |  |  |  | Ages into chrysalis block → becomes butterfly; tempted by flowers/fruits; eats crops (mobgriefing-gated); not breedable | mysticsbiomes:caterpillar |
| Catfish | Passive |  | fish feed (same variant) |  | Bucketable (piraiba and devil_goonch adults are not; babies only). 15 variants across 6 models; biome-based. Deals 2 thorns damage to any attacker when hit. | fintastic:catfish |
| Cave Enderman | Neutral |  |  |  |  | endermanoverhaul:cave_enderman |
| Chicken | Passive |  | any seed |  |  | minecraft:chicken |
| Chocolate Cow | Passive |  | wheat, cocoa beans |  | Milkable (chocolate_milk_bucket) | mysticsbiomes:chocolate_cow |
| Cindershell | Neutral |  |  |  |  | cnb:cindershell |
| Cod | Passive |  |  |  | Buckatable | minecraft:cod |
| Coelacanth | Passive |  | fish feed |  | Bucketable (babies only). Deep-ocean spawner; pathfinding favors deeper water. | fintastic:coelacanth |
| Copepod | Passive |  | dried kelp |  | Bucketable. Schooling. 4 variants (2 saltwater, 2 freshwater). Avoids predator fish. Easter egg name detection ("plankton", "sheldon", etc.). | fintastic:copepod |
| Coral Enderman | Neutral |  |  |  |  | endermanoverhaul:coral_enderman |
| Cow | Passive |  | wheat |  |  | minecraft:cow |
| Crab | Passive |  | wheat / chicken / fish |  | Bucketable; passive contact spike damage (cactus-type, not goal-based); dances near jukeboxes | quark:crab |
| Crane | Passive | beetroot_seeds / cordgrass (befriend) |  |  | Befriended cranes attack nearby monsters only (NearestAttackableTargetGoal(Monster)); being hit by player resets befriended; 30 HP, 4 attack | wetland_whimsy:crane |
| Crawfish | Passive |  |  | ✓ | WaterAnimal; no breeding, bucketing, or taming; drops raw crawfish; purely atmospheric | wetland_whimsy:crawfish |
| Crimson Forest Enderman | Neutral |  |  |  |  | endermanoverhaul:crimson_forest_enderman |
| Crocodile | Hostile |  | any meat | Attacks unless player is holding food | reanimal:crocodile |  |
| Crow | Neutral | Seed Mixture | Gold Nugget |  | Full familiar; OwnerHurtByTargetGoal + MeleeAttackGoal (defends owner; toggle-able); harvest/pickpocket/helper commands; shoulder-riding; dyeable; 12 HP | hexerei:crow |
| Crow | Passive | corn kernels |  |  | Eats crops; collects shiny items for nests; shoulder-riding; scarecrows/carved pumpkins repel; drops Crow Feather; has ATTACK_DAMAGE attr but no attack goal | hearthandharvest:crow |
| Cubozoa | Passive |  |  | ✓ | Buckatable. Stings on contact. | betterend:cubozoa |
| Daphnia | Passive |  | dried kelp |  | Bucketable. Schooling. Sinks slightly when stationary. Avoids predator fish. | fintastic:daphnia |
| Dark Oak Enderman | Neutral |  |  |  |  | endermanoverhaul:dark_oak_enderman |
| Deer | Passive |  | sweet berries / cherry |  | Biome-based color variants + spotted flag. "Trusting" mechanic: feeding has 1/3 chance → reduces fear response; trusting deer accept flowers and spread them while walking. | environmental:deer |
| Deer | Passive |  | wheat / wildewheet / cow_food |  | Not tameable; horned variant drops antlers; drops venison + leather | roots:deer |
| Deer | Passive |  | wheat / apple / shika_senbei |  | Actively flees players at 16 blocks; right-click with Shika Senbei heals 4 HP; drops leather + raw venison | twilightforest:deer |
| Desert Enderman | Neutral |  |  |  |  | endermanoverhaul:desert_enderman |
| Dolphin | Neutral |  |  |  | Leads to treasure | minecraft:dolphin |
| Donkey | Passive | by riding | golden apple / golden carrot |  | Rideable | minecraft:donkey |
| Dragonfly | Passive |  |  | ✓ | Can't be leashed. | betterend:dragonfly |
| Dragonfly | Passive | spider eye |  |  | Can't be leashed. Can wear dragonfly armor. Defends owner when tamed. | crittersandcompanions:dragonfly |
| Dragonfly | Passive |  |  | ✓ | 5 color variants; flees frogs and sprinting players; cannot breed; no player interaction | reanimal:dragonfly |
| Duck | Passive |  | seagrass / duckweed |  | Lays duck eggs every 5–10 min (adult only, not in water). "Ducks in a row" following behavior. Avoids players. | environmental:duck |
| Duck | Passive |  | any seed (#minecraft:chicken_food) |  | Semi-aquatic; drops feathers | roots:duck |
| Dumbo Octopus | Passive |  |  |  | Buckatable. Automatically swims to nearby players with low air and replenishes it. | crittersandcompanions:dumbo_octopus |
| Dwarf Frog | Passive |  | fish feed / slime ball |  | Bucketable (tadpole bucket as baby). 4 color variants. Pregnancy mechanic → lays dwarf frogspawn block. Hunts tiny slimes and glow squids; eating spawns variant froglight (red/green/yellow/pink). Surfaces for air. | fintastic:dwarf_frog |
| Dwarf Rabbit | Passive |  | carrot / golden carrot / dandelion |  | Biome-based coat variants; drops vanilla rabbit loot (rabbit's foot, hide, raw rabbit) | twilightforest:dwarf_rabbit |
| Enchanted Golden Apple Cow | Passive |  | wheat |  | Shear for Enchanted Golden Apples | apple_cows:enchanted_golden_apple_cow |
| End Enderman | Neutral |  |  |  |  | endermanoverhaul:end_enderman |
| End Fish | Passive |  |  | ✓ | Buckatable. 8 colour variants. | betterend:end_fish |
| End Islands Enderman | Neutral |  |  |  |  | endermanoverhaul:end_islands_enderman |
| End Whale | Passive | chorus fruit |  |  |  | cnb:end_whale |
| Ender Luggage | Passive |  |  |  | AI chest companion | luggage:ender_luggage |
| Enderman | Neutral |  |  |  | Attacks when looked at | minecraft:enderman |
| Eyeball Fish | Passive |  |  |  | Bucketable (lava bucket); 8 HP; higher movement speed than base; slime sounds; Nether lava fish | netherdepthsupgrade:eyeball_fish |
| Familiar Cat | Passive |  |  |  | Witch familiar (Enchanted mod). Always spawns pre-tamed. 50 HP, 5 armor. Fire/fall/drowning immune. Shift+right-click to dismiss. | enchanted:familiar_cat |
| Featherback | Passive |  | fish feed (same variant) |  | Bucketable. 4 knifefish variants: african brown knifefish, reticulated knifefish, clown featherback, belida. | fintastic:featherback |
| Fennec | Neutral | apple | sweet berries / glow berries |  | HurtByTargetGoal + MeleeAttackGoal; untamed also hunts chickens/rabbits; fights monsters as bodyguard when tamed | roots:fennec |
| Ferret | Passive | chicken | chicken |  | Hunts untamed chickens and rabbits. Wears colored collar. Sleeps, lies on beds, can dig in certain blocks. | crittersandcompanions:ferret |
| Fintastic Cod | Passive |  | fish feed (same variant) |  | Bucketable. Schooling. 4 variants expanding vanilla cod: vanilla, haddock, pollock, whiting_pout. Config-toggleable spawning. | fintastic:fintastic_cod |
| Fintastic Salmon | Passive |  | fish feed (same variant) |  | Bucketable. Boid schooling. 7 variants; 5 size classes affect loot table. HurtByTargetGoal present but no attack goal (flee/avoid goals dominate). Feed quality affects offspring size inheritance. | fintastic:fintastic_salmon |
| Firefly | Passive |  | glowstone dust |  | Flies toward flower blocks. Will despawn. | betternether:firefly |
| Flower Fields Enderman | Neutral |  |  |  |  | endermanoverhaul:flower_fields_enderman |
| Flying Pig | Neutral |  | nether wart |  | Roosts under nether wart blocks. Warted variant drops nether wart on death. | betternether:flying_pig |
| Fox | Neutral |  | sweet berries / glow berries |  | Attacks chickens/rabbits; can be tamed indirectly by breeding | minecraft:fox |
| Foxhound | Hostile | coal (Fire Resistance req.) | any meat | Hostile until tamed | quark:foxhound |  |
| Freshwater Shark | Passive |  | fish feed (same variant) |  | Bucketable. Schooling. 6 variants: bala shark, highfin shark, black labeo, ruby shark, rainbow shark, cigar shark. Biome-based spawning (jungle vs. other). | fintastic:freshwater_shark |
| Frog | Passive |  | slimeball |  |  | minecraft:frog |
| Ghost | Passive | Glow Berries (1/3) |  |  | Flying familiar; tamed with Glow Berries; holds items, strips enchants, wears hats; 3 modes (Sit/Wander/Follow); fire immune; forces chunk loading; 20 HP | ghosts:ghost |
| Giraffe | Passive |  | any leaf block / apple |  | Grazes (crouches to eat); 100 HP; panics when hurt | reanimal:giraffe |
| Glow Squid | Passive |  |  | ✓ | Drops glow ink sacs | minecraft:glow_squid |
| Glowdine | Passive |  |  |  | Bucketable (lava bucket); schooling (max 20); leaps out of lava (LavaFishJumpGoal); emits glow particles; prey of Fortress Grouper; Nether lava fish | netherdepthsupgrade:glowdine |
| Goat | Neutral |  | wheat |  | Rams players | minecraft:goat |
| Goblin Trader | Passive |  |  |  | NPC trader | goblintraders:goblin_trader |
| Golden Apple Cow | Passive |  | wheat |  | Shear for Golden Apples | apple_cows:golden_apple_cow |
| Gourami | Passive |  | fish feed |  | Bucketable (giant/osphronemus model adults not bucketable; babies only). 14 variants across 3 size groups. Surfaces for air (labyrinth fish). Investigates nearby submerged blocks. Three-spot variants cross-breed. | fintastic:gourami |
| Grave Guardian | Neutral |  |  |  | Spawns at graves | tombstone:grave_guardian |
| Guppy | Passive |  | fish feed |  | Bucketable. Schooling. Fully procedural appearance: fin model/color, tail model/color, up to 2 overlay patterns each with color, dorsal fin flag. Any guppy can breed any other. Feed quality affects parent trait inheritance. | fintastic:guppy |
| Hammerhead Pet Enderman | Passive |  |  |  | Ancient pearl (1/3 chance). 50 HP, 6 atk. Defends owner, retaliates when hit. Not eye-contact provoked. Right-click to store in pearl. | endermanoverhaul:hammerhead_pet_enderman |
| Hamster | Passive | cucumber slice |  |  |  | adorablehamsterpets:hamster |
| Happy Ghast | Passive |  |  |  | Rideable | minecraft:happy_ghast |
| Hedgehog | Passive | spider eye / fermented spider eye | spider eye / fermented spider eye |  | Contact spike damage (1 normal, 5 curled) — no active attack goal; carries items on back; rides player's head; spiders flee it; blocks phantom damage | reanimal:hedgehog |
| Highland Creeper | Neutral |  |  |  |  | creeperoverhaul:hills_creeper |
| Hippopotamus | Hostile |  | sugar cane / kelp / seagrass / dried kelp | Attacks unless player is holding food | reanimal:hippopotamus |  |
| Horse | Passive | by riding | golden apple / golden carrot |  | Rideable | minecraft:horse |
| Hydrogen Jellyfish | Passive |  |  | ✓ | Contact damage (3 HP). Explodes violently on death. Immune to most damage. | betternether:hydrogen_jellyfish |
| Ice Spikes Enderman | Neutral |  |  |  |  | endermanoverhaul:ice_spikes_enderman |
| Iron Golem | Neutral |  |  |  | Protects villagers; hostile at low village rep | minecraft:iron_golem |
| Jellyfish | Passive |  |  | ✓ | WaterAnimal; contact sting (3 dmg + Cramps) to anything in bounding box each tick; no targeting goal; 5 color variants; no breed/tame/bucket | reanimal:jellyfish |
| Jerboa | Passive |  | seeds / crops |  | Empty loot table; no drops | roots:jerboa |
| Jumping Spider | Passive | dragonfly wing | dragonfly wing |  | Hunts endermites, silverfish, and untamed dragonflies. Dances near jukebox. 8 variants. | crittersandcompanions:jumping_spider |
| Kiwi | Passive |  | seeds / spider eye / fermented spider eye |  | Lays kiwi eggs periodically; panics when hurt | reanimal:kiwi |
| Kodama | Passive |  |  |  | Bartering mob; right-click/drop amethyst shard → random sapling; spawns at night only; 4 variants; rattles periodically; 6 HP | ghosts:kodama |
| Koi | Passive |  |  |  | Bucketable. Applies Serenity effect to nearby players/endermen every second (configurable range, on by default). Avoids players. Noise-based color variants. | environmental:koi |
| Koi Fish | Passive |  |  | ✓ | Buckatable. Schools up to 6. 21 color variants. Flees from otters. | crittersandcompanions:koi_fish |
| Ladybug | Passive | mushroom | mushroom |  | Healing aura for nearby allies when tamed. | crittersandcompanions:ladybug |
| Lava Pufferfish | Passive |  |  |  | Bucketable (lava bucket); inflates near players/mobs; contact damage (1+puffState) + Wither when puffed — proximity-triggered, no targeting goals | netherdepthsupgrade:lava_pufferfish |
| Leaf Insect | Passive |  | any leaf block |  | Picks up leaf blocks and "barters" them for random drops. Dances near jukebox. 3 variants. | crittersandcompanions:leaf_insect |
| Lilytad | Passive |  |  |  | Shearable (drops flower item per variant). Floats in shallow water. | cnb:lilytad |
| Little Grebe | Passive |  | cod / salmon / tropical fish |  | Babies ride on parent's back. | cnb:little_grebe |
| Lizard | Passive |  | apple slice |  | Lays physical eggs (turtle-style). Dances near jukebox. 10% spawn sad; give apple slice to cheer up. Catchable in net. | cnb:lizard |
| Llama | Neutral |  | hay bale |  | Spits when provoked | minecraft:llama |
| Luggage | Passive |  |  |  | AI chest companion | luggage:luggage |
| Magma Cube Fish | Passive |  |  |  | Bucketable (lava bucket); magma cube sounds; otherwise standard lava fish behavior; Nether lava fish | netherdepthsupgrade:magmacubefish |
| Merchant | Passive |  |  |  | NPC trader | farmingforblockheads:merchant |
| Minipad | Passive |  |  |  | Shearable (drops different items day vs. night). Floats on water. Glows at night. | cnb:minipad |
| Minnow | Passive |  | fish feed (same variant) |  | Bucketable. Schooling. 40+ variants, biome-dependent. Cave variants (Mexican Cave Tetra, Southern Cave Fish) spawn in deep dark. | fintastic:minnow |
| Moon Rabbit | Passive |  |  |  | Extends Rabbit; canBreed() = false; accepts 3 potions in sequence → Moon Rabbit Trophy + Moonshine; non-carrot food inflates (sneezes slimeballs/shards); carrots trigger angry particles | twilightmoonshine:moon_rabbit |
| Moony | Passive |  | fish feed (same variant) |  | Bucketable. Boid schooling. 6 variants (dwarf moony × 2, african moony × 2, silver moony, full moony). Beach/ocean biome spawning. HurtByTargetGoal present but no attack goal (flee/avoid goals dominate). | fintastic:moony |
| Mooshroom | Passive |  | wheat |  |  | minecraft:mooshroom |
| Moth | Passive |  |  |  | Like butterfly; also flies toward light sources; catchable with Catching Net; cannot breed; no loot | longwings:moth |
| Mule | Passive | by riding | — |  | Bred from horse + donkey | minecraft:mule |
| Mushroom Fields Enderman | Neutral |  |  |  |  | endermanoverhaul:mushroom_fields_enderman |
| Nether Wastes Enderman | Neutral |  |  |  |  | endermanoverhaul:nether_wastes_enderman |
| Obsidian Fish | Passive |  |  |  | Bucketable (lava bucket); schooling (max 6); 5 armor; clears potion effects on tick (effectively effect-immune); Nether lava fish | netherdepthsupgrade:obsidianfish |
| Ocelot | Passive |  |  |  | Can be befriended with fish | minecraft:ocelot |
| Ostrich | Passive |  | seeds / spider eye |  | Saddleable and rideable; lays ostrich eggs periodically; flees when hurt | reanimal:ostrich |
| Otter | Passive |  | fish / clam |  | Hunts schooling fish. Can break open clams (25% pearl chance). Floats on water surface. | crittersandcompanions:otter |
| Owl | Passive | raw salmon / raw cod | raw rabbit |  | Courier familiar (1/5 direct; 1/2 thrown tame chance); delivers letters/packages cross-dimensionally; emotions system; 4 variants; dyeable; 12 HP | hexerei:owl |
| Owl | Passive |  | raw chicken |  | Extends TamableAnimal but taming code absent in this alpha build — not actually tameable; no attack or target goals | roots:owl |
| Panda | Neutral |  | bamboo |  |  | minecraft:panda |
| Parrot | Passive | any seed |  |  | Tameable | minecraft:parrot |
| Penguin | Passive |  | any fish |  | Lays penguin eggs; breeding may be bugged (code references kiwi as required partner — apparent copy-paste error) | reanimal:penguin |
| Penguin | Passive |  | any fish |  | Extends Bird (→ Animal); drops feathers; custom block-based spawn requirements | twilightforest:penguin |
| Pet Enderman | Passive |  |  |  | Ancient pearl (1/3 chance). 40 HP, 7 atk. Defends owner, retaliates when hit. Not eye-contact provoked. Right-click to store in pearl. | endermanoverhaul:pet_enderman |
| Pig | Passive |  | carrot / beetroot / potato |  |  | minecraft:pig |
| Pigeon | Passive |  | any seed |  | Flying adult, ground-walking baby; lays pigeon eggs; flees from sprinting/mounted players and undead | reanimal:pigeon |
| Piglin | Neutral |  |  |  | Hostile without gold armor | minecraft:piglin |
| Pinecone Golem | Passive |  |  |  | Tree-planting golem. Right-click with sapling to give it one (right-click empty to take it back). Also picks up dropped saplings. Knocked back drops held sapling. | environmental:pinecone_golem |
| Pleco | Passive |  | fish feed (same variant) |  | Bucketable. Bottom-dweller. 5 variants: sailfin, blue-eyed panaque, blue phantom, cactus, luteus. Sucker-mouth wall-attachment: latches to walls and glass panes, strafes along surface. | fintastic:pleco |
| Polar Bear | Neutral |  |  |  | Hostile when with cub | minecraft:polar_bear |
| Pufferfish | Passive |  |  |  | Puffs up defensively | minecraft:pufferfish |
| Quest Ram | Passive |  |  |  | Quest NPC | twilightforest:quest_ram |
| Rabbit | Passive |  | dandelion / golden carrot / carrot |  |  | minecraft:rabbit |
| Rainbow Chicken | Passive |  | any seed (#minecraft:chicken_food) |  | Lays colored eggs; mixing parent color variants can produce new variant offspring | mysticsbiomes:rainbow_chicken |
| Raven | Passive |  |  |  | Cannot breed (isFood = false); tempted by any seeds (follows only); drops raven feathers; flies and perches on leaves | twilightforest:raven |
| Red Merchant | Passive |  |  |  | NPC trader | supplementaries:red_merchant |
| Red Panda | Neutral | bamboo / spring_bamboo | bamboo / spring_bamboo |  | HurtByTargetGoal + MeleeAttackGoal; "aggressive" trait (doubled damage); "mischievous" trait (steals hotbar items from nearby non-owner players) | mysticsbiomes:red_panda |
| Red Panda | Passive | bamboo | bamboo |  | Stands on hind legs and stares when untamed players approach. Sleeps, lies on beds. | crittersandcompanions:red_panda |
| Red Panda | Passive |  | bamboo / berries / spider eye |  | Rears up on hind legs to watch nearby players (purely aesthetic); no attack goals | reanimal:red_panda |
| Reindeer | Passive |  | cup lichen / carrot |  | Same trusting mechanic as Deer (1/3 chance on feeding). "Holiday" variant: 1/9 chance in December, propagates to offspring. Always has antlers. | environmental:reindeer |
| Ribbit | Passive |  |  |  | Villager-analogue; 5 professions (Fisherman, Gardener, Merchant, Nitwit, Sorcerer); trades with amethyst shards; spawns via jigsaw village structures | ribbits:ribbit |
| Roly Poly | Passive | dead bush | dead bush |  | Can carry a chest when tamed. Dances near jukebox. 7 variants. | crittersandcompanions:roly_poly |
| Salmon | Passive |  |  |  | Buckatable | minecraft:salmon |
| Savanna Enderman | Neutral |  |  |  |  | endermanoverhaul:savanna_enderman |
| Sea Bunny | Passive |  | sponge / wet sponge |  | Bucketable. Wall-climbs. Right-click with glass bottle → slime bottle (5 min cooldown). 3 variants. | crittersandcompanions:sea_bunny |
| Sea Otter | Passive |  |  |  | No BreedGoal registered; fish is only used by TemptGoal (not breeding); no attack goals | mysticsbiomes:sea_otter |
| Sea Urchin | Passive |  | kelp / seagrass |  | Contact damage (5 + Cramps) to LivingEntities in bounding box each tick; bare-hand retaliation (3 dmg + Cramps); no active targeting; adults only | reanimal:sea_urchin |
| Seal | Passive |  | any fish |  | Actively hunts and attacks fish entities (not players); flees polar bears; lies down on land periodically | reanimal:seal |
| Searing Cod | Passive |  |  |  | Bucketable (lava bucket); schooling; emits smoke particles when out of lava; Nether lava fish | netherdepthsupgrade:searing_cod |
| Sentry Watcher | Neutral |  |  |  |  | the_bumblezone:sentry_watcher |
| Sheep | Passive |  | wheat |  |  | minecraft:sheep |
| Shiba | Passive | bone | any meat |  | Fetches owner's arrows; locates dark spots when owner holds a light item; accepts wolf armor; collar dyeable | quark:shiba |
| Shima Enaga | Passive | seeds | seeds |  | Flying bird. Tamed babies inherit owner. Follows nearby mobs. | crittersandcompanions:shima_enaga |
| Shroomer | Neutral |  |  |  |  | creeperoverhaul:mushroom_creeper |
| Silk Moth | Passive |  | blossom berry |  | Leashable. Returns to nest/hive block. Drops silk fiber. | betterend:silk_moth |
| Silk Moth | Passive |  | Fragrant Nectar |  | 3 color variants; FleeSunGoal (avoids daylight); lifecycle: egg → Silkworm → Cocoon → Silk Fiber via nesting; capturable in Rustic Bottle; 2 HP | hexalia:silk_moth |
| Skeleton Horse | Passive |  |  |  | Mountable after killing undead jockey | minecraft:skeleton_horse |
| Slabfish | Passive | tropical fish | any fish (not tropical) |  | Bucketable. Tamed: wear sweater, add wooden chest → backpack inventory, right-click opens GUI. Give creeper music disc → drops music_disc_slabrave. Dances near jukebox. Data-driven variant system (biome, name, weather, lightning, etc.). | environmental:slabfish |
| Small Catfish | Passive |  | fish feed (same variant) |  | Bucketable. Bottom-dwelling schooler. 37 variants across 4 model groups: banjo, corydoras, thorny/raphael, tiny cory. Corydoras and tiny cory variants school by species. Laser corydoras (blue/green/gold) cross-breed; albino/pygmy corydoras cross-mate. | fintastic:small_catfish |
| Small Ghost | Passive |  |  |  | Picks up and replants saplings; PLANT variant buries at night; fire immune; extends TamableAnimal but no taming code implemented; 10 HP | ghosts:small_ghost |
| Snail | Passive |  | mushroom stew / suspicious stew |  | Also accepts "snacks": gives Glowing/Speed buff, leaves goo blocks | autumnity:snail |
| Snail | Passive | carrot | carrot |  | Wall-climbs. Glass bottle → snail slime bottle. Sitting grants +10 armor & knockback resist. Dances near jukebox. Name "Gary" for easter egg. 3 variants. | crittersandcompanions:snail |
| Sniffer | Passive |  | torchflower seeds / pitcher pod |  |  | minecraft:sniffer |
| Sniffle | Passive |  | torchflower seeds / pitcher pod |  | Digs up structure chest loot (biome-dependent: Ancient City, Bastion, Desert Pyramid, etc.); dyeable with dye items; breeding produces Sniffle Eggs | trailsandtalesplus:sniffle |
| Snow Golem | Passive |  |  |  | Throws snowballs at hostile mobs | minecraft:snow_golem |
| Snowy Creeper | Neutral |  |  |  |  | creeperoverhaul:snowy_creeper |
| Snowy Enderman | Neutral |  |  |  |  | endermanoverhaul:snowy_enderman |
| Snuffle | Passive |  | potato / baked_potato |  | Shearable (drops snuffle_fluff); immune to freeze damage; walks on powder snow | snuffles:snuffle |
| Soulsand Valley Enderman | Neutral |  |  |  |  | endermanoverhaul:soulsand_valley_enderman |
| Soulsucker | Passive |  |  |  | Bucketable (lava bucket); seeks soul sand submerged in lava (5-block radius) and converts it to soul soil after 100 ticks; Nether lava fish | netherdepthsupgrade:soulsucker |
| Spectral Wolf | Passive |  |  |  | Summoned ally from Spectral Conjurer enchantment; lasts 10 min; HurtByTargetGoal excludes Player class; targets hostile mobs only; no drops, no breed | tombstone:spectral_wolf |
| Sporeling | Neutral | bone meal |  |  | Overworld variants friendly/tameable; warped = neutral; nether = hostile. Tamed sporeling can ride on player's back with Sporeling Backpack. | cnb:sporeling |
| Squid | Passive |  |  | ✓ | Drops ink sacs | minecraft:squid |
| Squirrel | Passive |  |  | ✓ | Empty loot table; seeds lure briefly but accomplish nothing; flees players/wolves/cats/foxes; cannot breed | twilightforest:squirrel |
| Stacker | Neutral |  |  |  |  | creeperoverhaul:savannah_creeper |
| Stag Beetle | Passive | berries | berries |  | Defends owner when tamed (no unprovoked aggression). Immune to projectiles. Dances near jukebox. 6 variants. | crittersandcompanions:stag_beetle |
| Starcatcher Fish | Passive |  |  |  | Bucketable (starcaught_bucket); only exists when fished alive via Almighty Worm modifier; not a world-spawning mob; despawns if no valid fish found | starcatcher:fish |
| Starfish | Passive |  | kelp / seagrass |  | Same contact damage mechanics as Sea Urchin; 5 color variants; shares sea_urchin_food breeding tag | reanimal:starfish |
| Stick Bug | Passive | any leaf block | any leaf block |  | Dances near jukebox. Babies move faster. 3 variants. | crittersandcompanions:stick_bug |
| Stoneling | Passive |  |  |  | Flees players (RunAndPoofGoal); taming config-gated (disabled by default); MONSTER spawn category but no aggression; drops Diamond Heart | quark:stoneling |
| Strawberry Cow | Passive |  | wheat, strawberry / sweet_strawberry |  | Milkable (strawberry_milk_bucket) | mysticsbiomes:strawberry_cow |
| Strider | Passive |  | warped fungus |  | Rideable in the Nether | minecraft:strider |
| Swamp Enderman | Neutral |  |  |  |  | endermanoverhaul:swamp_enderman |
| Tadpole | Passive |  |  |  | Buckatable | minecraft:tadpole |
| Tapir | Passive |  | plant blocks (flora tag) |  | Give it a plant block → sniffs out and hunts/eats that block to trigger breeding. Avoids untamed wolves. Babies have spotted pattern. `canFallInLove()` false; breeding via flora-hunt mechanic. | environmental:tapir |
| Tiny Bird | Passive |  |  |  | Cannot breed; drops feathers; 4 biome-based color variants; shy mechanic: flees players holding seeds at close range (seeds tempt from a distance only) | twilightforest:tiny_bird |
| Toretoise | Passive | Glow Berries (1st feeding) |  |  | First Glow Berry tames; subsequent feedings regrow ore deposit (mine with pickaxe); AoE stomp on hurt (not goal-based); getBreedOffspring kills baby | quark:toretoise |
| Trader Llama | Neutral |  |  |  | Guards wandering trader; spits when provoked | minecraft:trader_llama |
| Tropical Fish | Passive |  |  |  | Buckatable | minecraft:tropical_fish |
| Turkey | Neutral |  | foul berries |  | Attacks when provoked. Lays eggs on a timer. | autumnity:turkey |
| Turtle | Passive |  | seagrass |  |  | minecraft:turtle |
| Vanilla Cow | Passive |  | wheat, vanilla_beans |  | Milkable (vanilla_milk_bucket) | mysticsbiomes:vanilla_cow |
| Variant Bee | Neutral |  | any flower |  | Extends vanilla Bee; full vanilla Bee AI (BeeAttackGoal + NearestAttackableTargetGoal + HurtByTargetGoal); cosmetic variants; capturable in Buzzing Briefcase | the_bumblezone:variant_bee |
| Vein Goblin Trader | Passive |  |  |  | NPC trader | goblintraders:vein_goblin_trader |
| Villager | Passive |  |  |  | NPC | minecraft:villager |
| Vulture | Neutral |  | rotten flesh |  | Attacks injured mobs below 50% HP; retaliates vs players who strike it; lays vulture eggs; eats dropped rotten flesh from ground | reanimal:vulture |
| Wandering Trader | Passive |  |  |  | NPC | minecraft:wandering_trader |
| Warped Forest Enderman | Neutral |  |  |  |  | endermanoverhaul:warped_forest_enderman |
| Water Buffalo | Passive |  | wheat |  | Extends Cow; milkable with wooden buffalo milk bucket; NOTE: Obsidian note labels this "hostile" — code is unambiguously passive (no attack goals) | meadow:water_buffalo |
| Weevil | Passive | acorn | acorn |  | When tamed: gains mud ball ranged attack, defends owner, retaliates when hit. Dances near jukebox. | crittersandcompanions:weevil |
| Windswept Hills Enderman | Neutral |  |  |  |  | endermanoverhaul:windswept_hills_enderman |
| Wither Bonefish | Passive |  |  |  | Bucketable (lava bucket); schooling (max 6); clears all potion effects on tick; wither skeleton sounds; Nether lava fish | netherdepthsupgrade:wither_bonefish |
| Wolf | Neutral | bone | any meat |  |  | minecraft:wolf |
| Wooly Cow | Passive |  | wheat |  | Shearable (variant wool); milkable (wooden milk bucket); in-game display name "Highland Cattle" | meadow:wooly_cow |
| Wraith | Neutral |  |  |  |  | quark:wraith |
| Yak | Neutral |  | wheat |  | Retaliates when hit or sheared without Yak Pants. Shear → 4–16 yak hair. Milk with bucket → milk bucket. Adults alert nearby yaks. Brain-based AI. | environmental:yak |
| Yeti | Neutral |  |  |  |  | cnb:yeti |
| Zebra | Neutral | riding | golden carrot / apple (tamed only) |  | Tame via riding (right-clicking with any held item while untamed triggers anger). Cross-breeds: + Horse = Zorse, + Donkey = Zonkey. Fleeing alerts nearby zebras. | environmental:zebra |
| Zombie Horse | Passive |  |  |  |  | minecraft:zombie_horse |
| Zombified Piglin | Neutral |  |  |  | Hostile when provoked | minecraft:zombified_piglin |
| Zonkey | Neutral | riding | golden carrot / apple (tamed only) |  | Zebra × Donkey hybrid. Has chest slot. NeutralMob — retaliates and targets player when angry. Tame via riding. | environmental:zonkey |
| Zorse | Neutral | riding | golden carrot / apple (tamed only) |  | Zebra × Horse hybrid. Horse coat/markings variants with zebra stripe overlay. NeutralMob — retaliates and targets player when angry. Tame via riding. | environmental:zorse |


# Hostile Mobs

| Name | Status | Tameable | Breedable | Notes | Entity ID |
| ------- | ------- | -------- | ------- | ------- | ------- |
| Adherent | Hostile |  |  |  | twilightforest:adherent |
| Alpha Yeti | Hostile |  |  |  | twilightforest:alpha_yeti |
| Armored Giant | Hostile |  |  |  | twilightforest:armored_giant |
| Ashen | Hostile |  |  |  | regions_unexplored:ashen |
| Badlands Creeper | Hostile |  |  |  | creeperoverhaul:badlands_creeper |
| Beach Creeper | Hostile |  |  |  | creeperoverhaul:beach_creeper |
| Birch Creeper | Hostile |  |  |  | creeperoverhaul:birch_creeper |
| Blaze | Hostile |  |  |  | minecraft:blaze |
| Blockchain Goblin | Hostile |  |  |  | twilightforest:blockchain_goblin |
| Bluff | Hostile |  |  |  | mowziesmobs:bluff |
| Bobling | Hostile |  |  | cured by Vivicus Antidote | moresnifferflowers:bobling |
| Bogged | Hostile |  |  |  | minecraft:bogged |
| Breeze | Hostile |  |  |  | minecraft:breeze |
| Cannon | Hostile |  |  | Siege weapon mob | hollowmarch:cannon |
| Carminite Broodling | Hostile |  |  |  | twilightforest:carminite_broodling |
| Carminite Ghast Guard | Hostile |  |  |  | twilightforest:carminite_ghastguard |
| Carminite Ghastling | Hostile |  |  |  | twilightforest:carminite_ghastling |
| Carminite Golem | Hostile |  |  |  | twilightforest:carminite_golem |
| Castle Keeper | Hostile |  |  |  | twilight_forest_final_boss:castle_keeper |
| Cave Creeper | Hostile |  |  |  | creeperoverhaul:cave_creeper |
| Cave Spider | Hostile |  |  |  | minecraft:cave_spider |
| Corsair | Hostile |  |  |  | hollowmarch:corsair |
| Creaking | Hostile |  |  | attacks when unobserved | minecraft:creaking |
| Creeper | Hostile |  |  |  | minecraft:creeper |
| Dark Oak Creeper | Hostile |  |  |  | creeperoverhaul:dark_oak_creeper |
| Death Tome | Hostile |  |  |  | twilightforest:death_tome |
| Desert Creeper | Hostile |  |  |  | creeperoverhaul:desert_creeper |
| Dripstone Creeper | Hostile |  |  |  | creeperoverhaul:dripstone_creeper |
| Drowned | Hostile |  |  |  | minecraft:drowned |
| Elder Guardian | Hostile |  |  |  | minecraft:elder_guardian |
| Elokosa Follower Howler | Hostile |  |  |  | mowziesmobs:elokosa_follower_howler |
| Elokosa Howler | Hostile |  |  |  | mowziesmobs:elokosa_howler |
| End Slime | Hostile |  |  |  | betterend:end_slime |
| Ender Dragon | Hostile |  |  |  | minecraft:ender_dragon |
| Endermite | Hostile |  |  |  | minecraft:endermite |
| Evoker | Hostile |  |  |  | minecraft:evoker |
| Ferrous Wroughtnaut | Hostile |  |  |  | mowziesmobs:ferrous_wroughtnaut |
| Filth | Hostile |  |  |  | wetland_whimsy:filth |
| Fire Beetle | Hostile |  |  |  | twilightforest:fire_beetle |
| Foliaath | Hostile |  |  |  | mowziesmobs:foliaath |
| Forgotten | Hostile |  |  |  | quark:forgotten |
| Fortress Grouper | Hostile |  |  | Bucketable (lava bucket) | netherdepthsupgrade:fortressgrouper |
| Frostmaw | Hostile |  |  |  | mowziesmobs:frostmaw |
| Frozen Zombie | Hostile |  |  |  | hollowmarch:frozen_zombie |
| Gearsmith | Hostile |  |  |  | hollowmarch:gearsmith |
| Ghast | Hostile |  |  |  | minecraft:ghast |
| Giant Miner | Hostile |  |  |  | twilightforest:giant_miner |
| Guardian | Hostile |  |  |  | minecraft:guardian |
| Harbinger Cube | Hostile |  |  |  | twilightforest:harbinger_cube |
| Hedge Spider | Hostile |  |  |  | twilightforest:hedge_spider |
| Helmet Crab | Hostile |  |  |  | twilightforest:helmet_crab |
| Hermit | Hostile |  |  |  | hollowmarch:hermit |
| Hoglin | Hostile |  |  |  | minecraft:hoglin |
| Honey Slime | Hostile |  |  |  | the_bumblezone:honey_slime |
| Hostile Wolf | Hostile |  |  |  | twilightforest:hostile_wolf |
| Husk | Hostile |  |  |  | minecraft:husk |
| Hydra | Hostile |  |  |  | twilightforest:hydra |
| Illusioner | Hostile |  |  |  | minecraft:illusioner |
| Infected Spider | Hostile |  |  |  | wetland_whimsy:infected_spider |
| Jungle Creeper | Hostile |  |  |  | creeperoverhaul:jungle_creeper |
| Jungle Skeleton | Hostile |  |  |  | betternether:jungle_skeleton |
| King Spider | Hostile |  |  |  | twilightforest:king_spider |
| Knight Phantom | Hostile |  |  |  | twilightforest:knight_phantom |
| Kobold | Hostile |  |  |  | twilightforest:kobold |
| Lich | Hostile |  |  |  | twilightforest:lich |
| Lich Minion | Hostile |  |  |  | twilightforest:lich_minion |
| Lower Goblin Knight | Hostile |  |  |  | twilightforest:lower_goblin_knight |
| Loyal Zombie | Hostile |  |  |  | twilightforest:loyal_zombie |
| Magma Cube | Hostile |  |  |  | minecraft:magma_cube |
| Mandrake | Hostile |  |  |  | enchanted:mandrake |
| Maze Slime | Hostile |  |  |  | twilightforest:maze_slime |
| Mimic | Hostile |  |  | Disguises as a chest | artifacts:mimic |
| Minoshroom | Hostile |  |  |  | twilightforest:minoshroom |
| Minotaur | Hostile |  |  |  | twilightforest:minotaur |
| Mist Wolf | Hostile |  |  |  | twilightforest:mist_wolf |
| Mosquito Swarm | Hostile |  |  |  | twilightforest:mosquito_swarm |
| Naga | Hostile |  |  |  | betternether:naga |
| Naga | Hostile |  |  |  | mowziesmobs:naga |
| Naga | Hostile |  |  |  | twilightforest:naga |
| Ocean Creeper | Hostile |  |  |  | creeperoverhaul:ocean_creeper |
| Phantom | Hostile |  |  |  | minecraft:phantom |
| Piglin Brute | Hostile |  |  | Never pacified by gold | minecraft:piglin_brute |
| Pinch Beetle | Hostile |  |  |  | twilightforest:pinch_beetle |
| Plateau Boss | Hostile |  |  |  | twilightforest:plateau_boss |
| Plunderer | Hostile |  |  | Steals from players/containers | supplementaries:plunderer |
| Ravager | Hostile |  |  |  | minecraft:ravager |
| Reaver | Hostile |  |  |  | hollowmarch:reaver |
| Redcap | Hostile |  |  |  | twilightforest:redcap |
| Redcap Sapper | Hostile |  |  |  | twilightforest:redcap_sapper |
| Rising Zombie | Hostile |  |  |  | twilightforest:rising_zombie |
| Rootmin | Hostile |  |  |  | the_bumblezone:rootmin |
| Roving Cube | Hostile |  |  |  | twilightforest:roving_cube |
| Scarab | Hostile |  |  |  | endermanoverhaul:scarab |
| Sculptor | Hostile |  |  |  | mowziesmobs:sculptor |
| Shadow Walker | Hostile |  |  |  | betterend:shadow_walker |
| Shulker | Hostile |  |  |  | minecraft:shulker |
| Silverfish | Hostile |  |  |  | minecraft:silverfish |
| Skeleton | Hostile |  |  |  | minecraft:skeleton |
| Skeleton Druid | Hostile |  |  |  | twilightforest:skeleton_druid |
| Slider | Hostile |  |  |  | twilightforest:slider |
| Slime | Hostile |  |  |  | minecraft:slime |
| Slime Beetle | Hostile |  |  |  | twilightforest:slime_beetle |
| Snow Guardian | Hostile |  |  |  | twilightforest:snow_guardian |
| Snow Queen | Hostile |  |  |  | twilightforest:snow_queen |
| Souker | Hostile |  |  |  | hollowmarch:souker |
| Spider | Hostile |  |  | Passive in daylight, hostile at night | minecraft:spider |
| Spirit | Hostile |  |  |  | endermanoverhaul:spirit |
| Spruce Creeper | Hostile |  |  |  | creeperoverhaul:spruce_creeper |
| Stray | Hostile |  |  |  | minecraft:stray |
| Sulfur Cube | Hostile |  |  |  | minecraft:sulfur_cube |
| Swamp Creeper | Hostile |  |  |  | creeperoverhaul:swamp_creeper |
| Swarm Spider | Hostile |  |  |  | twilightforest:swarm_spider |
| Sylvan Spider | Hostile |  |  |  | roots:sylvan_spider |
| Towerwood Borer | Hostile |  |  |  | twilightforest:towerwood_borer |
| Troll | Hostile |  |  |  | twilightforest:troll |
| Umvuthana | Hostile |  |  | Hostile unless you wear one of their masks | mowziesmobs:umvuthana |
| Umvuthana Crane | Hostile |  |  |  | mowziesmobs:umvuthana_crane |
| Umvuthana Raptor | Hostile |  |  |  | mowziesmobs:umvuthana_raptor |
| Umvuthi | Hostile |  |  | Boss, but also you can trade with him | mowziesmobs:umvuthi |
| Ur-Ghast | Hostile |  |  |  | twilightforest:ur_ghast |
| Vex | Hostile |  |  |  | minecraft:vex |
| Vindicator | Hostile |  |  |  | minecraft:vindicator |
| Warden | Hostile |  |  |  | minecraft:warden |
| Wildfire | Hostile |  |  |  | roots:wildfire |
| Winter Wolf | Hostile |  |  |  | twilightforest:winter_wolf |
| Witch | Hostile |  |  |  | minecraft:witch |
| Wither | Hostile |  |  |  | minecraft:wither |
| Wither Skeleton | Hostile |  |  |  | minecraft:wither_skeleton |
| Wraith | Hostile |  |  |  | twilightforest:wraith |
| Yeti | Hostile |  |  |  | twilightforest:yeti |
| Zoglin | Hostile |  |  |  | minecraft:zoglin |
| Zombie | Hostile |  |  |  | minecraft:zombie |
| Zombie Villager | Hostile |  |  |  | minecraft:zombie_villager |