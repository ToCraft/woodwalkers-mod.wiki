Now, you can register skills per entity type yourself via datapacks!

`data\<your_namespace>\walkers\skills`

In this folder, you can create a JSON-file. I recommend naming it like `minecraft_wolf.json` if you're registering a Skill for the `minecraft:wolf` or `flying.json` if you're registering e.g. the [FlyingSkill](https://github.com/ToCraft/woodwalkers-mod/wiki/Skills#FlyingSkill) for multiple mobs.
Now, sadly you can't create a new ability just yet, but you can register an existing one for other entities, here's an example:

```JSON
{
  "entity_types": [
    "minecraft:wolf"
  ],
  "skills": [
    {
      "type": "walkers:prey"
    }
  ]
}
```

- `entity_types`: a list of entity types, the specified skills should apply to. <strong>This doesn't override alreaqdy registered skills for the specified entity types.</strong>
- `skils`: The skills that should be applied to the entity types. The `type` specifies the exact skill. you might require additional parameters. Take a look at the [Skills](https://github.com/ToCraft/woodwalkers-mod/wiki/Skills) for more details.