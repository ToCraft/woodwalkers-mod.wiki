As of Woodwalkers 4, you can register skills per entity type yourself via datapacks!

`data\<your_namespace>\walkers\skills`

In this folder, you can create a JSON-file. I recommend naming it like `minecraft_wolf.json` if you're registering a Skill for the `minecraft:wolf` or `flying.json` if you're registering e.g. the [FlyingSkill](https://github.com/ToCraft/woodwalkers-mod/wiki/Skills#FlyingSkill) for multiple mobs.

```JSON
{
  "entity_types": [
    "minecraft:wolf"
  ],
  "entity_tags": [
    "namespace:tag"
  ],
  "skills": [
    {
      "type": "walkers:prey"
    }
  ]
}
```

- `entity_types`: A list of entity types, the specified skills should apply to. <strong>This doesn't override already registered skills for the specified entity types.</strong>
- `entity_tags`: A list of entity tags, where the skills should apply.
- `skils`: The skills that should be applied to the entity types. The `type` specifies the exact skill. you might require additional parameters. Take a look at the [Skills](https://github.com/ToCraft/woodwalkers-mod/wiki/Skills) for more details.

<strong>Note: You do not need to specify `entity_types` and `entity_tags`.</strong>