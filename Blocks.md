Blocks are objects that can be placed in the world.

## Extends

This description also has all of the characteristics of the description listed below:

[[World Objects]]

## Syntax

All fields are required unless noted.

```
"type": "block",
"material": String,
"sounds": String,
"mapcolor": String,
"light": int,
"resistance": float,
"hardness": float,
"slip": float,
"harvester": Harvester
```

* type: "block"
    * Type must be set to "block" for the entry to describe an block.
* material: String
    * Provides a handful of properties common to all blocks with that material.
    * Valid entries are given by the [[Block Material Registry]].
* sounds: String
    * The group of sounds played from.
    * Valid entries are given by the [[Block Sounds Registry]].
* mapcolor: String
    * The color made on maps.
    * Valid entries are given by the [[Map Color Registry]].
* light: int
    * The amount of light emitted.
    * The light from this block will reach this number of blocks away.
    * Capped between 0 and 15.
* resistance: float
    * The resistance this block has to an explosion.
    * By default, this is 0.
* hardness: float
    * How hard this block is to break, in seconds.
    * Using the proper tool reduces this time.
* slip: float
    * The percentage of momentum that this block allows to continue while an entity passes over it.
    * The maximum in vanilla is blue ice at .989
    * Capped between 0.001 and 0.999.
* harvester: [[Harvester]]
    * The tool that works on this block.

## Flags

The following flags can be added to the `flags` property added by [[Descriptions]]:

* ghost
    * Removes collision between this block and entities, similar to flowers.
* model
    * Use this if you're using a custom model that isn't a full block. It'll resolve any x-ray issues.