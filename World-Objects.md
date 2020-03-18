World object is the root description for items and blocks.

## Extends

This description also has all of the characteristics of the description listed below:

[[Descriptions]]

## Syntax

All fields are required unless noted.

```
"name": string,
"group": String,
"rarity": string,
"stack": int
--Inherited from Descriptions--
"type": String,
"flags": String[]
```

* name: String
    * The unique registry name.
* group: String
    * The item group this belongs to.
    * Valid entries are given by the [[Item Group Registry]].
* rarity: String
    * The rarity; changes the name text's color.
    * Valid entries are given by the [[Item Rarity Registry]].
* stack: int
    * The maximum number of items in a stack.
    * Capped between 1 and 64.

--Inherited from [[Descriptions]]--
* type: String
    * The main description will tell you what you need to set this to.
* flags: String[]
    * A list of flags specified by the main description.