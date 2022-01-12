# Using newly added cape designs

Now that you've added new capes in your textures, and the game is loading them, I'm sure your wondering how to use them now. Well if you were paying attention, you would remember that when the cape item is equipped, it grabs the design from the NBT of it and renders the matching texture filename. But I doubt you did, so let's go over some options :)

## NBT
As described on the [Main Page](Home#nbt-based), the item uses the described `"CapeType"` NBT entry to render a design. There are a multitude of ways for mod pack developers to create ways to obtain specific cape designs with this alone. Putting these capes in LootTable's, through [Crafting Recipes](https://github.com/Kay9Unit/ItemCapes/wiki/_new#crafting-recipes), or just plainly falling out of the sky as an advancement reward. Any way it is possible to add NBT to the item, it can be done.

## Crafting Recipes
Crafting recipes, however, are a finnicky situation. In vanilla, it is specifically disallowed to add a data tag to the results of crafting recipes. I don't know why but it is an incredibly annoying limitation. To combat this, the mod adds two new Crafting Serializer Types. Both of which adds an entry called `"cape_type"` in the result of the crafting recipe. This entry takes a string value matching that of the filename of the capes texture. For example, if your cape texture was `red.png`, then your cape_type will be as follows: `"cape_type": "red"`. This in turn, when crafted, will result in a new cape item that includes the "CapeType" nbt of "red" (`{"CapeType":"red"}`)

### Shaped
`"type": "itemcapes:crafting_cape_shaped"`

"crafting_cape_shaped" is quite literally just a carbon copy of the shaped crafting recipe type. The only difference is again, the `"cape_type"` entry in the result.

__Example:__
```json
{
  "type": "itemcapes:crafting_cape_shaped",
  "pattern": [
    "#",
    "X",
    "#"
  ],
  "key": {
    "#": {
      "item": "minecraft:red_dye"
    },
    "X": {
      "item": "itemcapes:cape"
    }
  },
  "result": {
    "item": "itemcapes:cape",
    "count": 1,
    "cape_type": "red"
  }
}
```
---
### Shapeless
`"type": "itemcapes:crafting_cape_shapeless"`

The Shapeless crafting type is similar to shaped, in that it being a carbon copy of the shapeless crafting type. But again, the `"cape_type"` entry is in the result.

__Example:__
```json
{
  "type": "itemcapes:crafting_cape_shapeless",
  "ingredients": [
    {
      "item": "itemcapes:cape"
    },
    {
      "item": "minecraft:light_blue_dye"
    }
  ],
  "result": {
    "item": "itemcapes:cape",
    "count": 1,
    "cape_type": "blue"
  }
}
```
---
Just like normal recipes, these can be thrown in a datapack and will be recognized by the game.
> Yes, /reload will work, unlike the textures.

The mod does not include any pre-made recipes in the jar. These are examples you can utilize for your own datapack(s) for your modpack. Or of course, you can simply ignore and have other means of obtaining these capes.