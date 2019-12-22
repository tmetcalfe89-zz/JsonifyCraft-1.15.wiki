World object is the root description for items and blocks.

## Extends

Visit this page to see additional fields this description inherits.

[[Descriptions]]

## Syntax

All fields are required unless noted.

```
"name": string,
"group": String,
"rarity": string,
"stack": int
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