# Datapacks / Data Format
Hexlink is completely datadriven, this section of the wiki will cover his data format.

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
```

## Vortex Recipes
Location: `data / [namespace] / vortex_recipes`

You can add your own vortex recipes with a datapack.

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
A vortex recipe that smelt a item or block spirit into an item or block spirit, consuming a catalyzer.