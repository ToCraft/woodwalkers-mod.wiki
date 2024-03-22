You can blacklist entities, so players can't morph into them anymore.

Create the following JSON-File:

`data\<your_namespace>\walkers\blacklist.json`
Ensure you don't use `walkers` as namespace!

In this JSON-File, place the following text:

```JSON
{
  "entity_types": [
    "modid:mob",
    "modid:other_mob"
  ]
}
```

`entity_types` is your blacklist.