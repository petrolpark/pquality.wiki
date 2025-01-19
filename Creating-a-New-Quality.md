Let's go over how to add a new Quality. This is done entirely through datapacks. There are two things which need to be registered:

- The Quality itself
- The [Contaminant](https://github.com/petrolpark/Create-Library/wiki/Contamination) corresponding to the Quality

Once these are registered, you will also need to add the following:

- Icon texture for the Quality
- Language entries for the Contaminant

There are then some optional things we can add too:

- Add the Contaminant to the `hidden` tag
- Global loot modifier to add the Quality to all drops

Let's go through these step by step with the example of adding two new Qualities, `examplemod:emerald` and `examplemod:iron`. Obviously you will need to substitute `examplemod` for your own mod or datapack namespace.

# Registration

## Registering the Quality

The first thing we shall add is the Quality itself. The Contaminant controls how the Quality is passed between Items but the Quality object itself controls the behaviour - how much it multiplies stats by.

Qualities are registered in a Datapack Registry (the same sort of Registry used by Biomes). You will need to add a `.json` file for each new Quality in the directory `data/examplemod/pqualtity/quality` (The only thing you should change about that path is `examplemod` to the namespace of your mod. If you change the path in any other way, your Qualities will not be found). Quality `.json` files have this format (using `emerald.json` as the example):

```json
{
    "multiplier": 1.5,
    "bigMultiplier": 3.0,
    "reducer": 0.75,
    "contaminant": "examplemod:emerald_quality"
}
```

All fields are required. `multiplier`, `bigMultiplier` and `reducer` are used in-game to affect stats, and can be any number. `contaminant` *must* point to a valid Contaminant, which we will now declare. **Note that the Quality and Contaminant do not need to have the same ID. Make sure you know which you are referring to at all times.**

## Registering the Contaminant

If you're unsure of what a Contaminant is, read about them [here](https://github.com/petrolpark/Create-Library/wiki/Contamination). **pquality** is built almost entirely on top of the Contamination system of my library. Contaminants are also registered to Datapack Registries, and specifically go in `data/examplemod/petrolpark/contaminant`. Their format is this, for the example file `emerald_quality.json`:

```json
{
    "preservationProportion": 0.7,
    "color": 8761498,
    "absentColor": 8761498,
    "children": [
        "examplemod:iron_quality"
    ]
}
```

Again, all fields are mandatory.

### Preservation Proportion

The `preservationProportion` determines the proportion of Items with the Contaminant (or the Quality Contaminant here) are needed for the product of those Items to also have that Contaminant (Quality Contaminant). If this is `0.5`, for example, then an Item crafted from six other Items will need three of those Items to be Emerald Quality for it to be Emerald Quality. The `preservationProportion` is also used for other ways contaminable objects can be combined, such as mixing contaminated Fluids.

### Colors

`color` is the color of the text used if the Contaminant is shown in the tooltip. By default, Contaminants are listed in the tooltip of an Item, but if you have only played with **pquality** you will not have seen this as the Contaminants corresponding to all Qualities have been [hidden](#adding-the-contaminants-to-the-hidden-tag). Likewise, `absentColor` is the color of the text used if the Item does *not* have that Contaminant (as some Items can have certain Contaminants by default, this is sometimes useful information to have - just not with Qualities). If you are hiding the Quality Contaminant (as recommended) you do not need to worry too much about this but you may still like to choose colors that match the Icon you will be using anyway, in case other mods do hook into the Contaminant system and show the colored name.

Colors are given as hexadecimal numbers but in denary (JSON does not support hex). Once you have picked a color, you can convert the hex code to denary with a simple Google search, e.g. "convert hex to dec 85B09A". The resultant number is what goes in the `color` and `absentColor`.

### Children

`children` is a list of other Contaminants. You can read more about them [here](https://github.com/petrolpark/Create-Library/wiki/Child-Contaminants), but the TL:DR is that you should put the Contaminants corresponding to all "lower-tier" Qualities in here. That way, this Quality can still function as if it were a lower-tier one for purposes of Crafting. **If this Quality has no children, you must still include an empty array." For example, for `iron_quality.json`:

```json
{
    "preservationProportion": 0.6,
    "color": 15263976,
    "absentColor": 15263976,
    "children": []
}
```

# Assets

## Icon

The reason Quality Contaminants are not listed in the Item tooltip is because their icon is usually shown instead, and nobody likes reading. Textures for Quality icons are 16x16 `.png` files, like most Items. They should go in `assets/examplemod/textures/quality`.

## Contaminant Language Entries

Every Contaminant requires two entries in the language file, and Quality Contaminants are no different, even if these names are not seen with base **pquality**. The lang file should have something like this:

```json
"values": {
    "contaminant.examplemod.emerald_quality": "Emerald Quality",
    "contaminant.examplemod.emerald_quality.absent": "Not Emerald Quality",
    "contaminant.examplemod.iron_quality": "Iron Quality",
    "contaminant.examplemod.iron_quality.absent": "Not Iron Quality"
}
```

Note that the entry uses the ID of the Contaminant, not the ID of the corresponding Quality.

# Optional Bits

You now have everything you need for the new Quality to be functional, but there are a few more things you may wish to add to bring your new Quality in line with the default ones added by **pquality**.

## Adding the Contaminants to the `hidden` Tag

Contaminants can have tags in the same way as any registered object in Minecraft. The `petrolpark:hidden` Contaminant tag will mean the Contaminant is not shown in the tooltips of Items. **pquality** adds all the Contaminants corresponding to its default Qualities to this tag because the Quality of an Item is shown by the icon, not a tooltip line. Remember that the path of the Contaminant registry is `petrolpark/contaminant` not just `contaminant`, so Contaminant tags go in `data/namespace/tags/petrolpark/contaminant`.

## Global Loot Modifiers

Forge provides a system of [Global Loot Modifiers](https://docs.minecraftforge.net/en/latest/resources/server/glm/), which **pquality** uses to apply Qualities to all drops. Follow that guide for adding Global Loot Modifiers, but know that the Petrolpark library provides the Global Loot Modifier Type `petrolpark:contaminate`, which takes this format:

```json
{
    "type": "petrolpark:contaminate",
    "conditions": [],
    "contaminant": "examplemod:emerald_quality",
    "chance": {
        "type": "minecraft:constant",
        "value": 0.5
    }
}
```

`contaminant` must take a Contaminant ID. `chance` is the chance *per Item Stack* that the Contaminant will be applied, and can take any [Number Provider](https://minecraft.wiki/w/Loot_table#Number_provider). The Petrolpark library provides [a few new Number Providers](https://github.com/petrolpark/Create-Library/wiki/Number-Providers), of which **pquality** makes use.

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
    |   |   └── contaminant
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
    ├── forge
    |   └── loot_modifiers
    |       └── global_loot_modifiers.json
    └── petrolpark
        └── tags
            └── petrolpark
                └── contaminant
                    └── hidden.json
```
