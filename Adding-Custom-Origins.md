For modders who want to add their own origins to the mod, New Beginnings supports Mod.Calls in order to construct and add a custom origin. 
Custom origins are automatically saved, loaded, added and sorted. The definition is all you need to worry about.

If you have questions or requests, let me (GabeHasWon) know on the [Spirit discord server.](discord.gg/uBNnznSfur) I'd be happy to listen!

# Basics

Minimum requirements for an origin are as follows:

```cs
bool Call(string type ["AddOrigin"], Asset<Texture2D> texture, string texName, string name, string flavour, string description, (int, int)[] inventory)
```

For example:

```cs
Call("AddOrigin", ModContent.Request<Texture2D>("Verdant/Systems/ModCompat/Textures/Botanist"), //Asset<Texture2D> texture
    "Botanist", //string texName
    "Botanist", //string name
    "Understands what makes life life, what grows and dies, and most importantly, what fungi is the tastiest.", //string flavour
    "Starts with 500 lush shivs, 10 wisplants, 10 pink puff, and an expert guide to plant fiber cordage", //string description
    new (int, int)[] { (ModContent.ItemType<LushDagger>(), 500), (ModContent.ItemType<WisplantItem>(), 10), (ModContent.ItemType<PuffMaterial>(), 10) }); //(int type, int stack)[] inventory
```

texName and name are different in order to share icons if needed; all names must be unique, you shouldn't have two Builder classes for example.
The above makes a basic origin that starts with a couple additional items and nothing else.
The call returns true if the origin was successfully created and added. It throws an error if any parameters are incorrect or misaligned.

## Additional Overloads 

There's additional overloads for the basic AddOrigin, shown here:

```cs
bool Call(string type, Asset<Texture2D> texture, string texName, string name, string flavour, string description, (int, int)[] inventory, int head, int body, int legs)
```
Adds armor to the player.

Set any of these to ItemID.None to have no armor at the given part.

```cs
bool Call(string type, Asset<Texture2D> texture, string texName, string name, string flavour, string description, (int, int)[] inventory, int head, int body, int legs, int[] accessories)
```
Adds accessories to the player.

`accessories` should be smaller than 7 values large or you will crash the game.

```cs
bool Call(string type, Asset<Texture2D> texture, string texName, string name, string flavour, string description, (int, int)[] inventory, int head, int body, int legs, int[] accessories, int life, int mana = 20, int npcType = -1, int swordReplace = -1, int pickReplace = -1, int axeReplace = -1, int sortPriority = 10, int stars = 3)
```
`life` replaces starting life.

`mana` replaces starting mana.

`npcType` replaces the Guide in new worlds with the NPC of your choosing.

`swordReplace` replaces the Copper Shortsword with an item of your choosing. 

`pickReplace` replaces the Copper Pickaxe with an item of your choosing. 

`axeReplace` replaces the Copper Axe with an item of your choosing.

`sortPriority` forces the origin to be higher in the origin selection screen. 11 is above most origins, 9 is below most others.

`stars` is how many stars show in the origin's description, and measure difficulty. 1 is significantly easier, 5 is incredibly difficult.

***

# Complex

New Beginnings also supports additional routes to making data. Internally EquipDatas handle armor and accessories, MiscDatas handle life, mana, and everything until stars, and DelegateData handle additional in-depth hooks and modifications not available normally.

You can create these structs with the following methods:
```cs
EquipData Call(string type ["EquipData"], int head, int body, int legs, int[] accessories = Array.Empty<int>());
```
Creates an EquipData with the specified information.

```cs
MiscData Call(string type ["MiscData"], int life, int mana = 20, int npcType = -1, int swordReplace = -1, int pickReplace = -1, int axeReplace = -1, int sortPriority = 10, int stars = 3);
```
Creates a MiscData with the specified information.

```cs
DelegateData Call(string type ["DelegateData"], Func<bool> condition, Action<List<GenPass>> modifyWorldGen = null, Func<bool> hasCustomSpawn = null, Func<Point16> actualSpawn = null, Action<Player> modifyCreation = null);
```
Creates a DelegateData with the specified information.

`condition` creates an unlock condition for the origin. For example, `() => ModLoader.HasMod("Verdant")` would show the condition only if Verdant is installed and enabled.

`modifyWorldGen` works the same as `ModSystem:ModifyWorldGen` does.

`hasCustomSpawn` tells the game if the origin has a custom spawn.

`actualSpawn` overrides the spawn if `hasCustomSpawn` returns true during world generation.

`modifyCreation` is run right before the player is saved for the first time. This is used by the Nobleman origin to force either hardcore or mediumcore difficulties.


These can all be used with the "AddShortOrigin" overload for Mod.Call. The signature is as follows:

```cs
DelegateData Call(string type ["ShortAddOrigin"], Asset<Texture2D> texture, string texName, string name, string flavour, string description, (int, int)[] inventory, EquipData equip, MiscData misc, DelegateData delegate);
```

Example:
```cs
object equip = beginnings.Call("EquipData", ModContent.ItemType<LushWoodHead>(), ModContent.ItemType<LushWoodBody>(), ModContent.ItemType<LushWoodLegs>(),
    new int[] { ModContent.ItemType<HealingFlowerItem>(), ModContent.ItemType<Lightbloom>() });
object misc = beginnings.Call("MiscData", 60, 20, -1, ModContent.ItemType<LushWoodSword>());
object result = beginnings.Call("ShortAddOrigin", ModContent.Request<Texture2D>("Verdant/Systems/ModCompat/Textures/MinorSummoner"), "MinorSummoner", "Lushman", 
    "Slightly in tune with druidic powers, but the signal's a bit weak so just a little bit.", 
    "Starts with a full Lush Wood set, a Yellow Sprout, a Lightbloom and lowered max health.", Array.Empty<(int, int)>(), equip, misc, new());
```

***

# Misc

```cs
bool Call(string type ["PlayerHasOrigin"], Player player, string bgName);
```
Checks if the given player has the given origin.

```cs
bool Call(string type ["SetOriginIcon"], Asset[Texture2D] asset, string texName);
```
Sets any given origin's icon to the given asset. Can be used to override any mod's icon. All New Beginnings icons can be [found here.](https://github.com/GabeHasWon/NewBeginnings/tree/master/Assets/Textures/BackgroundIcons)

It can also be used to add an icon without adding an origin immediately, if that's useful for some reason.