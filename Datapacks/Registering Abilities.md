<strong>Note: This will be reworked and replaced with an improved mechanic in a future update.</strong>
***

Alright, so here is your default path for the abilities:

`data\<your_namespace>\walkers\abilities`

In this folder, you can create a JSON-file. I recommend naming it like `minecraft_wolf.json` if you're registering an Ability for the `minecraft:wolf`.
Now, sadly you can't create a new ability just yet, but you can register an existing one for other entities, here's an example:

```JSON
{
  "entity_type": "minecraft:wolf",
  "required_mod": "some_modid",
  "ability_class": "CreeperAbility"
}
```

`required_mod` is optional and only required to suppress warnings, that the entity type wasn't found.

This registers the `CreeperAbility` for the `minecraft:wolf`.
Note that, if you installed an addon for Walkers which adds new Abilities, you need to specify their class path, e.g.
`tocraft.walkers.ability.impl.CreeperAbility`. By default, it automatically adds `tocraft.walkers.ability.impl.` if you didn't specify the package.

Now, to avoid this getting too complicated, you can take a look at the [Abilities Wiki-Entry](https://github.com/ToCraft/woodwalkers-mod/wiki/Abilities).

Please be aware that *Specific Abilities* already work for most mobs they can be applied to, therefore please be cautious when registering these.
Moreover, *Generic Abilities* also apply to subclasses of the specified default mobs, too.
For Example, [Enderman Overhaul](https://github.com/bonsaistudi0s/Enderman-Overhaul) mobs already have the [EndermanAbility](https://github.com/ToCraft/woodwalkers-mod/wiki/Abilities#EndermanAbility), since they're subclasses of the Enderman.

One last thing: The last applied Ability will be the one that is used, so if you're registering an Ability for a mob, that already has an Ability, the latest registered (probably yours) will apply.