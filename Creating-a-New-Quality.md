Let's go over how to add a new Quality. This is done entirely through datapacks. There are two things which need to be registered:

- The Quality itself
- The [Contaminant](https://github.com/petrolpark/Create-Library/wiki/Contamination) corresponding to the Quality

Once these are registered, you will also need to add the following:

- Icon texture for the Quality
- Language entries for the Contaminants

There are then some optional things we can add too:

- Global loot modifier to add the Quality to all drops

Let's go through these step by step with the example of adding two new Qualities, `examplemod:emerald` and `examplemod:iron`. Obviously you will need to substitute `examplemod` for your own mod or datapack namespace.

### Registering the Quality

The first thing we shall add is the Quality itself. The Contaminant controls how the Quality is passed between Items but the Quality object itself controls the behaviour - how much it multiplies stats by.

Qualities are registered in a Datapack Registry (the same sort of Registry used by Biomes). You will need to add a `.json` file for each new Quality in the directory `data/examplemod/pqualtity/quality` (The only thing you should change about that path is `examplemod` to the namespace of your mod. If you change the path in any other way, your Qualities will not be found). Quality `.json` files have this format:

```json
{
    "multiplier": 1.5,
    "bigMultiplier": 3.0,
    "reducer": 0.75,
    "contaminant": "examplemod:iron_quality"
}
```

All fields are required. `multiplier`, `bigMultiplier` and `reducer` are used in-game to affect stats, and can be any number. `contaminant` *must* point to a valid Contaminant, which we will now declare.

### Registering the Contaminant

If you're unsure of what a Contaminant is, read about them [here](https://github.com/petrolpark/Create-Library/wiki/Contamination). **pquality** is built almost entirely on top of the Contamination system of my library. Contaminants are also registered to Datapack Registries, and specifically go in `data/examplemod/petrolpark/contaminant`. Their format looks like this:



