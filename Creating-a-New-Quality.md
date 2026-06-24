Let's go over how to add a new Quality. This is done entirely through datapacks. There are two things which need to be registered:

- The Quality itself
- The [Flag](https://github.com/petrolpark/Create-Library/wiki/Flags) corresponding to the Quality

Once these are registered, you will also need to add the following:

- Icon texture for the Quality
- Language entries for the Contaminant

There are then some optional things we can add too:

- Global loot modifier to add the Quality to all drops

Let's go through these step by step with the example of adding two new Qualities, `examplemod:emerald` and `examplemod:iron`. Obviously you will need to substitute `examplemod` for your own mod or datapack namespace.

# Registration

## Registering the Quality

The first thing we shall add is the Quality itself. The Flag controls how the Quality is passed between Items but the Quality object itself controls the behaviour - how much it multiplies stats by.

Qualities are registered in a Datapack Registry (the same sort of Registry used by Biomes). You will need to add a `.json` file for each new Quality in the directory `data/examplemod/pqualtity/quality` (The only thing you should change about that path is `examplemod` to the namespace of your mod. If you change the path in any other way, your Qualities will not be found). Quality `.json` files have this format (using `emerald.json` as the example):

```json
{
    "multiplier": 1.5,
    "big_multiplier": 3.0,
    "reducer": 0.75,
    "contaminant": "examplemod:emerald_quality"
}
```

All fields are required. `multiplier`, `big_multiplier` and `reducer` are used in-game to affect stats, and can be any positive number. `flag` *must* point to a valid Flag, which we will now register. **Note that the Quality and Flag do not need to have the same ID. Make sure you know which you are referring to at all times.**

## Registering the Flag

If you're unsure of what a Flag is, read about them [here](https://github.com/petrolpark/Create-Library/wiki/Flag). **pquality** is built almost entirely on top of the Flag system of my library. Flags are also registered to Datapack Registries, and specifically go in `data/examplemod/petrolpark/flag`. Their format is this, for the example file `emerald_quality.json`:

```json
{
    "preservation_roportion": 0.7,
    "color": 8761498,
    "absent_color": 8761498,
    "children": [
        "examplemod:iron_quality"
    ]
}
```

Again, all fields are mandatory.

### Preservation Proportion

The `preservation_proportion` determines the proportion of Items with the Flag are needed for the product of those Items to also have that Flag. If this is `0.5`, for example, then an Item crafted from six other Items will need three of those Items to be Emerald Quality for it to be Emerald Quality. The `preservation_proportion` is also used for other ways flaggable objects can be combined, such as mixing flagged Fluids.

### Colors

`color` is the color of the text used if the Flag is shown in the tooltip. By default, Flags are listed in the tooltip of an Item. Likewise, `absent_color` is the color of the text used if the Item does *not* have that Flag (as some Items can have certain Flags by default, this is sometimes useful information to have - just not with Qualities). You do not need to worry too much about this but you may still like to choose colors that match the Icon you will be using anyway, in case other mods do hook into the Flag system and show the colored name.

Colors are given as hexadecimal numbers but in denary (JSON does not support hex). Once you have picked a color, you can convert the hex code to denary with a simple Google search, e.g. "convert hex to dec 85B09A". The resultant number is what goes in the `color` and `absent_color`.

### Children

`children` is a list of other Flags. You can read more about them [here](https://github.com/petrolpark/Create-Library/wiki/Child-Flags), but the TL:DR is that you should put the Flags corresponding to all "lower-tier" Qualities in here. That way, this Quality can still function as if it were a lower-tier one for purposes of Crafting. **If this Quality has no children, you must still include an empty array." For example, for `iron_quality.json`:

```json
{
    "preservation_proportion": 0.6,
    "color": 15263976,
    "absent_color": 15263976,
    "children": []
}
```

# Assets

## Icon

Textures for Quality icons are 16x16 `.png` files, like most Items. They should go in `assets/examplemod/textures/quality`.

## Flag Language Entries

Every Flag requires two entries in the language file, and Quality Flags are no different. The lang file should have something like this:

```json
"values": {
    "flag.examplemod.emerald_quality": "Emerald Quality",
    "flag.examplemod.emerald_quality.absent": "Not Emerald Quality",
    "flag.examplemod.iron_quality": "Iron Quality",
    "flag.examplemod.iron_quality.absent": "Not Iron Quality"
}
```

Note that the entry uses the ID of the Flag, not the ID of the corresponding Quality.

# Optional Bits

You now have everything you need for the new Quality to be functional, but there are a few more things you may wish to add to bring your new Quality in line with the default ones added by **pquality**.

## Global Loot Modifiers

NeoForge provides a system of [Global Loot Modifiers](https://docs.neoforged.net/docs/resources/server/loottables/glm/), which **pquality** uses to apply Qualities to all drops. Follow that guide for adding Global Loot Modifiers, but know that the Petrolpark library provides the Global Loot Modifier Type `petrolpark:flag`, which takes this format:

```json
{
    "type": "petrolpark:contaminate",
    "conditions": [],
    "flag": "examplemod:emerald_quality",
    "chance": {
        "type": "minecraft:constant",
        "value": 0.5
    }
}
```

`flag` must take a FLagID. `chance` is the chance *per Item Stack* that the Contaminant will be applied, and can take any [Number Provider](https://minecraft.wiki/w/Loot_table#Number_provider). The Petrolpark library provides [a few new Number Providers](https://github.com/petrolpark/Create-Library/wiki/Number-Providers), of which **pquality** makes use.

# Resources Structure

Here's how the resources folder might look with everything important added:
```
├── assets
|   └── examplemod
|       └── textures
|           └── quality
|               ├── emerald.png
|               └── iron.png
└── data
    ├── examplemod
    |   ├── petrolpark
    |   |   └── flag
    |   |       ├── emerald_quality.json
    |   |       └── iron_quality.json
    |   ├── loot_modifiers
    |   |   ├── emerald_quality_block_drops.json
    |   |   ├── emerald_quality_mob_drops.json
    |   |   ├── iron_quality_block_drops.json
    |   |   └── iron_quality_mob_drops.json
    |   └── pquality
    |       └── quality
    |           ├── emerald.json
    |           └── iron.json
    ├── neoforge
        └── loot_modifiers
            └── global_loot_modifiers.json
```
