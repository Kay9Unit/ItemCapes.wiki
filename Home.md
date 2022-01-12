# Welcome to the ItemCapes wiki!

This wiki is relatively straight forward. There's nothing too complex about the mods inner workings, but just in case, this is here.

> Before we get started, it is strongly recommended that you have some sort of basic knowledge on JSON's, mod pack development, and Minecraft's data-pack systems. These all vary depending on the use case, but the features in this mod use all three principles.

## How do ItemCapes work?
### Curios

The mod is purely for cosmetic purposes, so using [Curios](https://github.com/TheIllusiveC4/Curios) for the backbone of the mod is a perfect way to equip the item we introduce. When the game launches, ItemCapes lets Curios know about a new slot type, specifically the "Cape" slot type. This slot was made for the cape item the mod adds, that way it does not impede on any other slots that may actually be tactically useful. (Again, capes are purely cosmetic.)

### NBT Based
The cape design that is rendered on the player is based on the specific item's NBT, making it very flexible for mod pack developers to obtain specific design capes. The mod looks at the `"CapeType"` entry in the item. The value this represents should match that of the file name of the texture. For example, `{"CapeType":"blue"}` will use `blue.png` that is found in the texture directory. If this entry is empty or doesn't exist, it just defaults to a simple red texture the mod jar contains. This default can be changed like any other texture, with a ResourcePack, *if you really wanted to.*

---
That's it. As far as the main feature of this mod goes, that's how it works. Other pages of this wiki cover [how to add cape designs to the texture directory](https://github.com/Kay9Unit/ItemCapes/wiki/Adding-cape-designs), and [how to use the couple of crafting types](https://github.com/Kay9Unit/ItemCapes/wiki/Using-Custom-Cape-Designs#crafting-recipes) the mod introduces.