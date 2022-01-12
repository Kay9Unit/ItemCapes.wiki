# Cape Designs and the Texture Directory

Adding Cape designs is as simple as dragging and dropping files into a folder. Provided your actually sentient and know how filesystems work, you can most certainly do this without trouble.

## The texture folder
Once the mod is installed, it generates a folder in the root of your game instance. `.minecraft/capes` (If you haven't launched the game yet you will not see this folder, you can create one now if you wish.) This is where your cape textures will be stored. Simply just drag and drop all your `.png` textures of your cape designs and your done. The mod will register them on launch.
> Note that currently, reloading the game resources will not refresh this registry. I know, it's inconvenient. I'm looking into it. If you made changes to this folder, you will need to restart the game for changes to be applied.

Be sure to take note of the file names of your textures! You will be needing them later!

### Elytras
Elytras work a bit differently and have their own separate folder found within the capes folder. `.minecraft/capes/elytras` You MUST place matching elytra textures with the SAME file name or issues will arise. For example, if you have a "blue" cape design, you will have `blue.png` in `.minecraft/capes` and a matching elytra texture named `blue.png` in `.minecraft/capes/elytras`. If you do not wish to use elytra textures, you can disable them in the mod client config.

---

That's it. your done. you just added your cape designs.