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

Qualities are registered in a Datapack Registry (the same sort of Registry used by Biomes). You will need to add a `.json` file for each new Quality in the directory `data/examplemod/pqualtity/quality` (The only thing you should change about that path is `examplemod` to the namespace of your mod. If you change the path in any other way, your Qualities will not be found).

