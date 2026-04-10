# Abilities
1. this unordered seed list will be replaced by toc as unordered list
{:toc}

Many mobs have some cool abilities, which are usable by pressing the "R" key. Some do damage, other simply allow you to
eat grass!

To modify ability cooldowns, visit the `abilityCooldownMap` config option. Entity IDs can be mapped to integers
representing their ability cooldown in ticks.

***

## Generic Abilities

Those are Abilities, that can be [registered via Datapacks](Registering-Abilities).

### ClearEffectsAbility

**Default Cooldown:** 1s

*Clear your effects like you drank a [Milk Bucket](https://minecraft.wiki/w/Milk_Bucket#Usage)!*

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:cow"
  ],
  "ability": {
    "type": "walkers:clear_effects"
  }
}
```

</details>

***

### GetItemAbility

**Default Cooldown:** 30s

Obtain any item just using your Ability!

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:creeper"
  ],
  "ability": {
    "type": "walkers:get_item",
    "amount": 4
  }
}
```

- `item`: required, the id of the item the player obtains
- `amount`: optional, default: 1

</details>

***

### ExplosionAbility

**Default Cooldown:** 5s

*Cause an explosion like a real creeper!*

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:creeper"
  ],
  "ability": {
    "type": "walkers:explosion",
    "radius": 3.0
  }
}
```

- `radius`: optional, default: `3.0`

</details>

***

### JumpAbility

**Default Cooldown:** 2s

*Get [Jump Boost 1-3](https://minecraft.wiki/w/Jump_Boost) for half of the cooldown time.*

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:creeper"
  ],
  "ability": {
    "type": "walkers:jump"
  }
}
```

</details>

***

### RandomTeleportationAbility

**Default Cooldown:** 1s

*Like the [TeleportationAbility](#TeleportationAbility), but your teleported to a random position near you.*

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:creeper"
  ],
  "ability": {
    "type": "walkers:random_teleportation"
  }
}
```

</details>

***

### SaturateAbility

**Default Cooldown:** 15s

*Regenerate Hunger points.*

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:mooshroom"
  ],
  "ability": {
    "type": "walkers:saturate",
    "food_level": 6,
    "saturation_level": 0.1
  }
}
```

- `food_level`: optional, default: 6
- `saturation_level`: optional, default: 0.1

</details>

***

### ShootDragonFireball

**Default Cooldown:** 1s

*Fire a [Dragon Fireball](https://minecraft.wiki/w/Ender_Dragon#Dragon_Fireball), which deals AOE damage.*

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:ender_dragon"
  ],
  "ability": {
    "type": "walkers:shoot_dragon_fireball"
  }
}
```

</details>

***

### ShootFireballAbility

**Default Cooldown:** 1s

*Shoots a [Fire Charge](https://minecraft.wiki/w/Fireball) in your facing direction that goes boom on impact. Perfect
for annoying your friends running across bridges in The Nether.*

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:ghast"
  ],
  "ability": {
    "type": "walkers:shoot_fireball",
    "icon": "minecraft:fire_charge",
    "is_large": false
  }
}
```

- `icon`: optional, default: `minecraft:fire_charge`
- `is_large`: required: whether the fireball should be large ([Ghast Fireball](https://minecraft.wiki/w/Ghast_fireball)) or small ([Blaze Fireball](https://minecraft.wiki/w/Small_Fireball)).

</details>

***

### ShootSnowballAbility

**Default Cooldown:** 0.5s

*Shoot a barrage of [snowballs](https://minecraft.wiki/w/Snowball) at your enemy!*
**Note: By default, the Snow Golem can't have abilities. You can change it by removing it from the [abilityBlacklist](Configuration#abilityBlacklist).**

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:snow_golem"
  ],
  "ability": {
    "type": "walkers:shoot_snowball"
  }
}
```

</details>

***

### TeleportationAbility

**Default Cooldown:** 5s

*What did you think it would do? Click to teleport in the direction you're looking at.*

<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:enderman"
  ],
  "ability": {
    "type": "walkers:teleportation"
  }
}
```

</details>

***


### ThrowPotionsAbility

**Default Cooldown:** 10s

*Throw a harmful potion at your foe or a healing potion at your friend!*
<details><summary>Example Implementation <i>(Click to expand)</i>
</summary>

```json
{
  "entity_types": [
    "minecraft:witch"
  ],
  "ability": {
    "type": "walkers:throw_potion",
    "potions": [
      "minecraft:harming",
      "minecraft:poison",
      "minecraft:slowness",
      "minecraft:weakness"
    ]
  }
}
```

- `potions`: optional, default: [Potion of Harming](https://minecraft.wiki/w/Potion#Potion_of_Harming), [Potion of Poison](https://minecraft.wiki/w/Potion#Potion_of_Poison), [Potion of Slowness](https://minecraft.wiki/w/Potion#Potion_of_Slowness) & [Potion of Weakness](https://minecraft.wiki/w/Potion#Potion_of_Weakness).

</details>

***

## Specific Abilities

These Abilities can't be registered via Datapacks and can only be implemented by modder.

### AnimationAbility

#### Default for: Cat (sitting), Evoker (casting), Panda (sitting), Piglin (dancing), Vex (charging)

**Default Cooldown:** 0.5s

*Toggle the "special" animation for some mobs!*

***
### AngerAbility

#### Default for: Neutral Mobs (e.g. Bee, Wolf)

**Default Cooldown:** 1s

*Turn your texture to angry and back again!*

***

### ChickenAbility

#### Default for: Chicken

**Default Cooldown:** 60s

*Lay an Egg.*

***

### EvokerAbility

#### Default for: Evoker

**Default Cooldown:** 0.5s

*Summon armor-piercing fangs or up to 8 Vexes (2 per use). Toggles the casting animation.*

***

### GrassEaterAbility

#### Default for: None

**Default Cooldown:** 1s

*You can eat the grass block below you while looking at it.*

***

### LlamaAbility

#### Default for: Llama

**Default Cooldown:** 1s

*[Spit](https://minecraft.wiki/w/Llama#Llama_Spit) on your foes!*

***

### PufferfishAbility

#### Default for: Pufferfish

**Default Cooldown:** 1s

*Inflate or Deflate, what ever you like.*

***

### RabbitAbility

#### Default for: Rabbit

**Default Cooldown:** 2s

*Eat [Carrots](https://minecraft.wiki/w/Carrot) on fields like Rabbits do!*

***

### RaidAbility

#### Default for: `minecraft:raiders`

**Default Cooldown:** 120s

*Start a raid yourself!*

***

### SheepAbility

#### Default for: Sheep

**Default Cooldown:** 1s

*You can drop your wool with shears in your main hand, or use the [GrassEaterAbility](#GrassEaterAbility).*

***

### ShulkerAbility

#### Default for: Shulker

**Default Cooldown:** 4s

*Shoot an [Shulker Bullet](https://minecraft.wiki/w/Shulker#Shulker_bullet) on the nearest living entity.*

***

### SnifferAbility

#### Default for: Sniffer

**Default Cooldown:** 8min

*Sniff until you find a [torchflower seeds](https://minecraft.wiki/w/Torchflower_Seeds) or
a [pitcher pod](https://minecraft.wiki/w/Pitcher_Pod). You get a 50-50 chance for Success. Stand on
a [supported block](https://minecraft.wiki/w/Sniffer#Behavior).*

***

### TurtleAbility

#### Default for: Turtle

**Default Cooldown:** 300s

*Place [Turtle Eggs](https://minecraft.wiki/w/Turtle_Egg) on land!*
***

### WardenAbility

#### Default for: Warden

**Default Cooldown:** 10s

*Make a sonic boom!*

***

### WitherAbility

#### Default for: Wither

**Default Cooldown:** 10s

*Fire a non-destructive Wither Skull that deals massive damage to foes.*

Note: By default, it's not possible to unlock the Wither. This can be changed
at [shapeblacklist in the config-file](Configuration#shapeblacklist).

***

### BreezeAbility

#### Default for: Breeze

**Default Cooldown:** 3s

*Fire a wind charge towards your enemies or crouch to jump to the skies!*

***

### GoatAbility

#### Default for: Goat

**Default Cooldown:** 8.25s

*Do a dash like a real goat!*

***

### GuardianAbility

#### Default for: Guardian, Elder Guardian

**Default Cooldown:** 8s

*Create an underwater bubbles beam that deals 5 damage points!*
