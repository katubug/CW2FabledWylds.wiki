# Reliquary Potion System

*Custom configuration for Cottage Witch 2.*

## How It Works

**Two blocks are involved:**

1. **Apothecary Mortar** (`reliquary:apothecary_mortar`) - place 2–3 ingredients; outputs a **Potion Essence**
2. **Apothecary Cauldron** (`reliquary:apothecary_cauldron`) - fill with water, light a fire beneath, add Potion Essence + Nether Wart, use **Empty Potion Vials** to bottle the result

**The matching rule:**  
Each ingredient carries "passive effects". An effect appears on the output Potion Essence only if **two or more** of the mortar's ingredients share it. Effects present on only one ingredient are discarded.

```
mugwort_leaves  = [night_vision, slow_falling]
golden_carrot   = [night_vision, luck]
                          ↓
mortar output   = Essence of Night Vision   ← only night_vision is shared
```

This means ingredients must be chosen as **pairs or networks**, not individually.

**Cauldron modifiers (added alongside the essence + nether wart):**
- **Redstone** (up to 3): extends duration
- **Glowstone** (up to 2): increases potency (amplifier)
- Cook time: 160 ticks (~8 seconds) with fire below
- Heat source list is empty in config — default fire/lava only

**Potion forms:** Drinkable · Splash · Lingering  
Lingering variants can be used to craft **Tipped Arrows**.

---

## Ingredient Reference

Duration is in 15-second steps: 4 = 1 min · 8 = 2 min · 12 = 3 min · 20 = 5 min  
Instant effects use duration 0.

> **Key:** items in *italics* carry negative effects. Combining two ingredients that share a negative effect will produce an essence with that negative effect.

### Hexerei Ingredients

| Ingredient                | Passive Effects                                             |
| ------------------------- | ----------------------------------------------------------- |
| Belladonna Flowers        | *Poison I (1m)* · Night Vision (2m)                         |
| Belladonna Berries        | *Poison I (1m30s)* · *Blindness I (1m)* · *Nausea (30s)*    |
| Dried Belladonna Flowers  | *Poison I (30s)* · Night Vision (3m)                        |
| Mandrake Flowers          | *Nausea (30s)* · Regeneration (2m)                          |
| Dried Mandrake Flowers    | Regeneration (3m) · Hollow Silence (2m)                     |
| Mugwort Leaves            | Night Vision (2m) · Slow Falling (2m)                       |
| Mugwort Flowers           | Night Vision (2m) · Slow Falling (2m) · Speed (1m)          |
| Dried Mugwort Leaves      | Night Vision (3m) · Slow Falling (3m)                       |
| Dried Mugwort Flowers     | Night Vision (3m) · Slow Falling (3m) · Luck (1m)           |
| Sage                      | Cure · Regeneration (1m30s) · Growth (1m)                   |
| Dried Sage                | Cure · Regeneration (2m) · Growth (2m)                      |
| Yellow Dock Leaves        | Health Boost (2m) · Absorption (1m30s)                      |
| Yellow Dock Flowers       | Health Boost (2m) · Absorption (1m30s) · Cure               |
| Dried Yellow Dock Leaves  | Health Boost (3m) · Absorption (2m)                         |
| Dried Yellow Dock Flowers | Health Boost (3m) · Absorption (2m) · Cure                  |
| Moon Dust                 | Night Vision (3m) · Sunshine (1m) · Luck (1m30s)            |
| Selenite Shard            | Night Vision (2m) · Sunshine (1m) · Absorption (1m30s)      |
| Mindful Trance Blend      | Night Vision (3m) · Hollow Silence (2m) · Slow Falling (2m) |
| Bottle of Blood           | Strength (2m) · Bloodlust (2m) · Regeneration (1m)          |
| Bottle of Quicksilver     | Speed (2m30s) · Haste (2m) · *Poison (30s)*                 |
| Animal Fat                | Slow Falling (2m) · Absorption (1m)                         |

### Hexalia Ingredients

| Ingredient         | Passive Effects                                                             |
| ------------------ | --------------------------------------------------------------------------- |
| Mandrake           | *Nausea (1m)* · Strength (2m) · *Stunned (30s)*                             |
| Chillberries       | *Slowness (1m)* · Fall Resistance (2m) · Resistance (1m)                    |
| Galeberries        | Speed (2m) · Jump Boost (2m) · Slow Falling (1m)                            |
| Lotus Blossom      | Regeneration (2m) · Luck (1m30s) · Cure                                     |
| Sunfire Tomato     | Fire Resistance (3m) · Daybloom (2m) · Strength (1m)                        |
| Rabbage            | Health Boost (2m) · *Overfed (1m)* · Resistance (1m)                        |
| Siren Kelp         | Water Breathing (3m) · Drown Resistance (3m) · Luck (1m)                    |
| Siren Paste        | Water Breathing (4m) · Drown Resistance (4m) · Siphon (2m)                  |
| Dream Paste        | Night Vision (2m) · *Nausea (30s)* · Hollow Silence (1m30s)                 |
| Ghost Powder       | Invisibility (2m) · *Weakness (1m)* · Hollow Silence (1m)                   |
| Ghostveil          | Invisibility (3m) · Hollow Silence (1m30s) · Slow Falling (1m30s)           |
| Spirit Powder      | Resistance (2m) · Magic Resistance (2m) · Absorption (1m30s)                |
| Celestial Crystal  | Night Vision (4m) · Luck (3m) · Daybloom (2m)                               |
| Salt               | Cure · Resistance (1m30s) · Brambleguard (1m30s)                            |
| Saltsprout         | Cure · Brambleguard (1m) · Health Boost (1m30s)                             |
| Tree Resin         | *Slowness (1m)* · Resistance (1m30s) · Spikeskin (1m30s) · Slimewalker (1m) |
| Fragrant Nectar    | Regeneration (2m30s) · Absorption (2m) · Luck (1m)                          |
| Foul Sac           | *Poison I (1m30s)* · *Nausea (1m)* · *Bleeding (1m)*                        |
| Frost Sac          | *Slowness (1m30s)* · Fall Resistance (2m30s) · Resistance (1m)              |
| Searing Sac        | Fire Resistance (3m) · Strength (2m) · Bloodlust (1m)                       |
| Purifying Sac      | Cure · Regeneration (2m) · Brambleguard (2m)                                |
| Silk Fiber         | Arachnid Grace (2m) · Slow Falling (1m30s) · Speed (1m)                     |
| Mender's Salve     | Instant Health · Regeneration (1m30s) · Absorption (1m)                     |
| Brambleguard Salve | Brambleguard (3m) · Resistance (2m) · Health Boost (1m)                     |

### Enchanted Ingredients

| Ingredient               | Passive Effects                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------ |
| Belladonna Flower        | *Poison (1m)* · *Blindness (1m30s)* · *Nausea (30s)*                                 |
| Wolfsbane Flower         | *Poison (1m30s)* · *Weakness (1m30s)* · *Bleeding (1m)*                              |
| Mandrake Root            | *Nausea (1m)* · Strength (2m) · *Weakness (1m)*                                      |
| Rowan Berries            | Resistance (2m) · Luck (2m) · Magic Resistance (1m30s)                               |
| Garlic                   | Resistance (1m30s) · Brambleguard (1m30s) · Cure                                     |
| Water Artichoke          | Water Breathing (2m30s) · Drown Resistance (2m30s) · Slow Falling (1m)               |
| Ent Twig                 | Growth (2m) · Regeneration (2m) · Health Boost (1m30s)                               |
| Wood Ash                 | Cure · Resistance (1m) · Sunshine (1m)                                               |
| Wool of Bat              | Slow Falling (2m30s) · Night Vision (2m) · Hollow Silence (1m) · Arachnid Grace (1m) |
| Tongue of Dog            | *Nausea (1m)* · *Weakness (1m30s)* · *Hunger (1m30s)*                                |
| Condensed Fear           | *Blindness (1m30s)* · *Weakness (1m)* · *Nausea (1m)*                                |
| Demonic Blood            | Strength (3m) · Bloodlust (2m) · Fire Resistance (2m)                                |
| Infernal Animus          | Fire Resistance (4m) · Strength (2m) · *Wither (1m)*                                 |
| Diamond Vapour           | Resistance (2m30s) · Spikeskin (2m) · Magic Resistance (2m)                          |
| Ender Dew                | *Levitation (30s)* · Night Vision (1m30s) · Jump Boost (1m30s) · Siphon (2m)         |
| Ghost of the Light       | Invisibility (2m30s) · Night Vision (2m) · Hollow Silence (1m30s)                    |
| Drop of Luck             | Luck (3m) · Absorption (1m30s)                                                       |
| Reek of Misfortune       | *Unluck (1m30s)* · *Weakness (1m30s)* · *Hunger (1m)*                                |
| Foul Fume                | *Poison (1m30s)* · *Nausea (1m)* · *Weakness (30s)*                                  |
| Refined Evil             | *Wither (1m30s)* · *Weakness (2m)* · *Bleeding (1m30s)*                              |
| Hint of Rebirth          | Regeneration (2m30s) · Instant Health · Health Boost (2m)                            |
| Breath of the Goddess    | Regeneration (3m) · Resistance (2m) · Luck (1m30s)                                   |
| Exhale of the Horned One | Strength (3m) · Bloodlust (1m30s) · Growth (1m)                                      |
| Oil of Vitriol           | *Poison (2m)* · *Bleeding (1m30s)* · *Weakness (1m)*                                 |
| Mellifluous Hunger       | *Hunger (2m)* · Absorption (1m30s) · Health Boost (1m)                               |
| Odour of Purity          | Cure · Resistance (1m30s) · Luck (1m)                                                |
| Whiff of Magic           | Magic Resistance (2m) · Luck (2m) · Resistance (1m)                                  |
| Happenstance Oil         | Luck (2m30s) · Speed (1m) · Jump Boost (1m)                                          |
| Mystic Unguent           | Magic Resistance (3m) · Resistance (2m) · Absorption (1m30s)                         |
| **Flying Ointment**      | ***Flight (5m)*** · *Poison (1m30s)* · *Bleeding (1m)*                               |
| **Soul of the World**    | ***Flight (5m)*** · Regeneration (3m) · Strength (2m)                                |

### Vanilla Ingredients

| Ingredient | Passive Effects |
|---|---|
| Spider Eye | *Poison (1m)* · *Nausea (30s)* |
| Fermented Spider Eye | *Blindness (1m30s)* · *Weakness (1m30s)* · *Nausea (1m)* |
| Golden Carrot | Night Vision (4m) · Luck (1m) |
| Rabbit's Foot | Jump Boost (3m) · Speed (1m30s) · Luck (1m) |
| Pufferfish | Water Breathing (2m30s) · *Poison (1m)* · *Nausea (1m)* |
| Blaze Powder | Fire Resistance (3m) · Strength (1m30s) · Haste (1m) |
| Magma Cream | Fire Resistance (4m) · Resistance (1m30s) |
| Ghast Tear | Regeneration (3m) · Absorption (2m) |
| Glistering Melon | Instant Health · Health Boost (1m30s) |
| Phantom Membrane | Slow Falling (3m) · Resistance (1m) · Night Vision (1m) |
| Wither Rose | *Wither (2m)* · *Bleeding (1m)* |
| Ink Sac | *Blindness (2m)* · Invisibility (1m) |
| Honey Bottle | Regeneration (1m30s) · Absorption (2m) · Health Boost (1m) |
| Glow Berries | Night Vision (2m30s) · Luck (1m) |
| Sweet Berries | Health Boost (1m30s) · Instant Health |
| Brown Mushroom | *Nausea (1m)* · *Weakness (1m)* · Night Vision (1m) |
| Red Mushroom | Strength (1m30s) · *Nausea (1m)* · Bloodlust (1m) |

---

## Brewable Essences

An effect is produced only when **2+ ingredients in the mortar share it**. The combos below reflect 2-ingredient pairings unless noted as 3-ingredient.

### Movement

| Essence | Ingredient Pairs |
|---|---|
| Speed | Quicksilver + Galeberries · Quicksilver + Rabbit's Foot · Rabbit's Foot + Galeberries |
| Jump Boost + Speed | Rabbit's Foot + Galeberries · Happenstance Oil + Galeberries |
| Haste | Quicksilver + Blaze Powder |
| Slow Falling | Mugwort Leaves + Galeberries · Phantom Membrane + Galeberries · Ghostveil + Animal Fat · Phantom Membrane + Wool of Bat · Silk Fiber + Ghostveil |
| Slimewalker | Tree Resin + Ender Dew |
| Arachnid Grace + Slow Falling | Silk Fiber + Wool of Bat |
| **Flight** *(very hard)* | **Flying Ointment + Soul of the World — only path** |

### Night & Stealth

| Essence | Ingredient Pairs |
|---|---|
| Night Vision | Moon Dust + Golden Carrot · Moon Dust + Selenite Shard · Glow Berries + Golden Carrot · Mindful Trance Blend + Moon Dust · Mugwort Leaves + Golden Carrot |
| Night Vision (4 min) | Celestial Crystal + Golden Carrot *(also +Luck)* |
| Night Vision + Sunshine | Moon Dust + Selenite Shard |
| Night Vision + Slow Falling | Any two Mugwort variants · Phantom Membrane + Wool of Bat |
| Invisibility | Ink Sac + Ghost Powder · Ink Sac + Ghostveil · Ink Sac + Ghost of the Light |
| Hollow Silence | Dried Mandrake Flowers + Dream Paste · Ghost Powder + Ghostveil · Mindful Trance + Dream Paste |
| Invisibility + Hollow Silence | Ghost Powder + Ghostveil · Ghost Powder + Ghost of the Light · Ghostveil + Ghost of the Light |
| Night Vision + Hollow Silence | Wool of Bat + Mindful Trance Blend · Ghost of the Light + Wool of Bat |
| **Invisibility + Night Vision + Hollow Silence** *(3-ingredient)* | **Ghost of the Light + Ghostveil + Golden Carrot** |
| Siphon | Siren Paste + Ender Dew |

### Healing

| Essence | Ingredient Pairs |
|---|---|
| Instant Health | Glistering Melon + Sweet Berries · Mender's Salve + Sweet Berries |
| Instant Health + Health Boost | Glistering Melon + Hint of Rebirth · Sweet Berries + Hint of Rebirth |
| Regeneration | Sage + Lotus Blossom · Mandrake Flowers + Dried Mandrake Flowers · Ghast Tear + Fragrant Nectar · Purifying Sac + Sage · Ent Twig + Fragrant Nectar |
| Regeneration + Absorption | Ghast Tear + Fragrant Nectar · Ghast Tear + Honey Bottle · Fragrant Nectar + Honey Bottle · Mender's Salve + Ghast Tear |
| Regeneration + Cure | Sage + Purifying Sac · Sage + Lotus Blossom · Dried Sage + Purifying Sac |
| Health Boost | Yellow Dock Leaves + Flowers *(any pair)* · Ent Twig + Yellow Dock · Rabbage + Saltsprout · Glistering Melon + Honey Bottle |
| Health Boost + Absorption | Yellow Dock Leaves + Flowers · Dried Yellow Dock Leaves + Flowers |

### Protection

| Essence | Ingredient Pairs |
|---|---|
| Resistance | Spirit Powder + Tree Resin · Magma Cream + Spirit Powder · Salt + Garlic · Rowan Berries + Breath of the Goddess · Chillberries + Frost Sac |
| Magic Resistance | Spirit Powder + Rowan Berries · Diamond Vapour + Mystic Unguent · Whiff of Magic + Spirit Powder |
| Resistance + Magic Resistance | Spirit Powder + Mystic Unguent · Diamond Vapour + Rowan Berries · Rowan Berries + Whiff of Magic |
| Brambleguard | Salt + Garlic · Salt + Purifying Sac · Saltsprout + Garlic · Purifying Sac + Brambleguard Salve |
| **Cure + Resistance + Brambleguard** *(3 effects from 2 ingredients)* | **Salt + Garlic** *(all three effects shared)* |
| Spikeskin + Resistance | Tree Resin + Diamond Vapour |
| Fall Resistance + Slowness | Chillberries + Frost Sac *(both effects shared — protected but slow)* |
| Water Breathing + Drown Resistance | Siren Kelp + Siren Paste · Siren Kelp + Water Artichoke · Siren Paste + Water Artichoke |
| Fire Resistance | Blaze Powder + Magma Cream · Sunfire Tomato + Magma Cream |
| Fire Resistance + Strength | Sunfire Tomato + Searing Sac · Sunfire Tomato + Blaze Powder · Searing Sac + Blaze Powder · Demonic Blood + Searing Sac |
| **Fire Resistance + Strength + Bloodlust** *(3-ingredient)* | **Demonic Blood + Searing Sac + Sunfire Tomato** |

### Combat

| Essence | Ingredient Pairs |
|---|---|
| Strength | Blood Bottle + Searing Sac · Demonic Blood + Exhale of the Horned One · Red Mushroom + Searing Sac |
| Strength + Bloodlust *(Regen suppressed while active)* | Blood Bottle + Searing Sac · Blood Bottle + Demonic Blood · Searing Sac + Exhale · Red Mushroom + Demonic Blood |
| Daybloom | Sunfire Tomato + Celestial Crystal |

### Luck & Utility

| Essence | Ingredient Pairs |
|---|---|
| Luck | Moon Dust + Lotus Blossom · Glow Berries + Golden Carrot · Drop of Luck + Rowan Berries · Happenstance Oil + Moon Dust · Celestial Crystal + Fragrant Nectar |
| Luck + Magic Resistance | Whiff of Magic + Rowan Berries |
| Cure | Sage + Salt · Sage + Garlic · Purifying Sac + Odour of Purity · Wood Ash + Sage · Lotus Blossom + Garlic |
| Growth | Sage + Dried Sage · Ent Twig + Dried Sage · Ent Twig + Exhale of the Horned One |
| Sunshine + Night Vision | Moon Dust + Selenite Shard |
| Sunshine | Moon Dust + Wood Ash · Selenite Shard + Wood Ash |

### Baneful

| Essence               | Ingredient Pairs                                                                                    |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| Poison                | Spider Eye + Foul Sac · Foul Fume + Spider Eye · Wolfsbane + Spider Eye · Oil of Vitriol + Foul Sac |
| Poison + Night Vision | Belladonna Flowers + Dried Belladonna Flowers                                                       |
| Blindness             | Ink Sac + Fermented Spider Eye · Ink Sac + Condensed Fear                                           |
| Weakness              | Fermented Spider Eye + Tongue of Dog · Reek of Misfortune + Condensed Fear                          |
| Wither                | Wither Rose + Infernal Animus · Wither Rose + Refined Evil · Infernal Animus + Refined Evil         |
| Wither + Bleeding     | Wither Rose + Refined Evil                                                                          |
| Bleeding              | Wolfsbane + Oil of Vitriol                                                                          |
| Nausea + Strength     | Hexalia Mandrake + Enchanted Mandrake Root                                                          |