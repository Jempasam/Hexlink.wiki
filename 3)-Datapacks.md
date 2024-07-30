# Datapacks / Data Format
Hexlink is completely data driven, this section of the wiki will cover its data format.

## Spirit Format : SPIRIT
A instance of spirit format.

```js
{ "type": "hexlink:item", "value": ITEM_ID } // A item spirit
// Example: { "type": "hexlink:item", "value": "minecraft:flint_and_steel" }

{"type": "hexlink:potion", "value": POTION_EFFECT_ID } // A potion effect spirit
// Example: {"type": "hexlink:potion", "value": "minecraft:blindness"}

{"type": "hexlink:special", "value": SPIRIT_ID } // A special spirit (custom data driven spirit)
// Example: {"type": "hexlink:special", "value": "hexlink:dark_element"}

{"type": "hexlink:block", "value": "minecraft:water"} // A block spirit
// Example: {"type": "hexlink:block", "value": BLOCK_ID }

{"type": "hexlink:enchantment", "value": ENCHANTMENT_ID} // An enchantment spirit
// Example: {"type": "hexlink:enchantment", "value": "minecraft:channeling"}

{"type": "hexlink:entity", "value": ENTITY_ID} // An entity spirit
// Example: {"type": "hexlink:entity", "value": "minecraft:iron_golem"}

{"type": "hexlink:color", "value": DECIMAL_COLOR_RGB_VALUE} // A color spirit
// Example: {"type": "hexlink:color", "value": 255}  A red color spirit

{
  "type": "hexlink:function",
    "value": {
      "manifestIn": MC_FUNCTION_NAME,
      "manifestInCost": INT,
      "manifestAt": MC_FUNCTION_NAME,
      "manifestAtCost": INT
    }
}
/* Example
{
  "type": "hexlink:function",
  "value": {
    "manifestIn": "hexlink:creative_switch",
    "manifestInCost": 1000,
    "manifestAt": "hexlink:bedrock",
    "manifestAtCost": 1000
  }
}
*/
```

## Vortex Recipes
Location: `data / [namespace] / vortex_recipes`

You can add your own vortex recipes with a datapack.

### Common Format
Common properties of all the spirit types.
```js
{
  "type": THE_TYPE_OF_RECIPE,
  "catalyzer": [ SPIRIT, ... ], // Additional spirits added to the necessary ingredients.
  "result": [ SPIRIT, ... ], // Additional spirits added to the result
}
```
### Simple
A simple vortex recipe with a fixed ingredient list and a fixed result list.
```js
{
  "type": "hexlink:simple",
  "input": [ SPIRIT, ... ],
  "result": [ SPIRIT, ... ]
}
/* Example
{
  "type": "hexlink:simple",
  "input": [
    {"type": "hexlink:block", "value": "minecraft:iron_block"},
    {"type": "hexlink:block", "value": "minecraft:iron_block"},
    {"type": "hexlink:block", "value": "minecraft:iron_block"},
    {"type": "hexlink:block", "value": "minecraft:iron_block"},
    {"type": "hexlink:block", "value": "minecraft:pumpkin"}
  ],
  "result": [
    {"type": "hexlink:entity", "value": "minecraft:iron_golem"}
  ]
}
*/
```

### Smelting
A vortex recipe that smelt a item or block spirit into an item or block spirit.
Work like a furnace.
```js
{
  "type": "hexlink:smelting"
}
/* Example
{
  "type": "hexlink:smelting",
  "catalyzer": [ {"type": "hexlink:block", "value": "minecraft:fire"} ]
}
*/
```

### Burning
A vortex recipe that produces spirits based on the fuel value of an item or spirit block.
```js
{
  "type": "hexlink:burning",
  "burning_result": SPIRIT // The spirit which the count depend on the carburant value.
}
/* Example
{
  "type": "hexlink:burning",
  "catalyzer": [
    {"type": "hexlink:block", "value": "minecraft:netherrack"}
  ],
  "burning_result": {"type": "hexlink:block", "value": "minecraft:fire"}
}
*/
```

### Crafting Pattern
Try crafting an item by placing the input spirits in a pattern.
```js
{
  "type": "hexlink:pattern",
  "pattern": [
    [{"input": NUMBER_OF_THE_SPIRIT_IN_INPUT, "mat": MATERIAL_ID}, ...],
    ...
  ]
}
/* Example
{
  "type": "hexlink:pattern",
  "catalyzer": [ {"type": "hexlink:item", "value": "minecraft:iron_shovel"} ],
  "pattern": [
    [{"input": 0, "mat": 0}, {"input": 1, "mat": 0}, {"input": 2, "mat": 0}],
    [{"input": 3, "mat": 0}, {"input": 4, "mat": 0}, {"input": 5, "mat": 0}],
    [{"input": 6, "mat": 0}, {"input": 7, "mat": 0}, {"input": 8, "mat": 0}]
  ]
}
{
  "type": "hexlink:pattern",
  "catalyzer": [ {"type": "hexlink:item", "value": "minecraft:iron_axe"} ],
  "pattern": [
    [{"input": 0, "mat": 0}, {"input": 1, "mat": 0}],
    [{"input": 2, "mat": 0}, {"input": 3, "mat": 0}]
  ]
}
*/
When multiple entries have the same material, they must contain the same spirit.
```

### Color spirit mixing
Mix the color of two color spirits.
```js
{
  "type": "hexlink:color"
}
/* Example
{
  "type": "hexlink:color",
  "catalyzer": [
    {"type": "hexlink:block", "value": "minecraft:fire"},
    {"type": "hexlink:block", "value": "minecraft:cauldron"}
  ],
  "result": [
    {"type": "hexlink:block", "value": "minecraft:cauldron"}
  ]
}
*/
```

### Composting
Produce spirits with the number of inputs based on the composting value of the input.
```js
{
  "type": "hexlink:composting",
  "multiplier": INTEGER, // A multiplier applied to the produced composting output.
  "composting_result": {"type": "hexlink:item", "value": "minecraft:bone_meal"} // The result of the composting
}
/* Example
{
  "type": "hexlink:composting",
  "catalyzer": [ {"type": "hexlink:block", "value": "minecraft:composter"} ],
  "result": [ {"type": "hexlink:block", "value": "minecraft:composter"} ],
  "multiplier": 10,
  "composting_result": {"type": "hexlink:item", "value": "minecraft:bone_meal"}
}
*/
```

### Removing A Recipe
You cannot remove a recipe, but you can overwrite it with an impossible recipe.
Like this:
```js
{
  "type": "hexlink:simple",
  "input": [ { "type": "hexlink:block", "value": "minecraft:barrier" } ],
  "result": [ { "type": "hexlink:block", "value": "minecraft:barrier" } ]
}
```

## Special Spirits
Location: `data / [namespace] / special_spirits`

You can create your own custom spirits.
```js
{
  "all": SPIRIT, // [OPTIONAL] The spirit manifested when this spirit is manifested
  "at": SPIRIT, // [OPTIONAL] The spirit manifested when this spirit is manifested at a position
  "in": SPIRIT, // [OPTIONAL] The spirit manifested when this spirit is manifested on an entity
  "name": TEXT_ELEMENT, // The name of the content of the spirit
  "color": DECIMAL_COLOR_RGB_VALUE // The color of the spirit
}
```
/* Examples
{
  "at": {"type": "hexlink:block", "value": "minecraft:oak_leaves"},
  "in": {"type": "hexlink:potion", "value": "minecraft:regeneration"},
  "name": {"text": "Life Element"},
  "color": 11010000
}

{
  "all": {"type": "hexlink:entity", "value": "minecraft:lightning_bolt"},
  "name": {"text": "Lightning Element"},
  "color": 16776999
}

{
  "all": {
    "type": "hexlink:function",
    "value": {
      "manifestIn": "hexlink:creative_switch",
      "manifestInCost": 1000,
      "manifestAt": "hexlink:bedrock",
      "manifestAtCost": 1000
    }
  },
  "name": {"text": "God Element"},
  "color": 16777215
}

*/