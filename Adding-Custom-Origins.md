## This tutorial is updated for 1.4.4! Check the [1.4.3 page if you're not ported yet.](https://github.com/GabeHasWon/NewBeginnings/wiki/(1.4.3)-Adding-Custom-Origins)

For modders who want to add their own origins to the mod, New Beginnings supports Mod.Calls in order to construct and add a custom origin. 
Custom origins are automatically saved, loaded, added and sorted. The definition is all you need to worry about.

If you have questions or requests, let me (GabeHasWon) know on the [Spirit discord server.](discord.gg/uBNnznSfur) I'd be happy to listen!

# Basics

Minimum requirements for an origin are as follows:

```cs
bool Call(string type ["AddOrigin"], Asset<Texture2D> texture, string identifier, string langKey, (int, int)[] inventory)
```

For example:

```cs
beginnings.Call("AddOrigin", ModContent.Request<Texture2D>("Verdant/Systems/ModCompat/Textures/Botanist"), "Botanist", "Mods.Verdant.Origins.Botanist",
    new (int, int)[] { (ModContent.ItemType<LushDagger>(), 500), (ModContent.ItemType<WisplantItem>(), 10), (ModContent.ItemType<PuffMaterial>(), 10) },
    ItemID.ArchaeologistsHat, ItemID.None, ItemID.None, Array.Empty<int>(), 100, 80);
```

The `identifier` of an origin should always be unique. You may benefit from using the format "YourMod.Origin" if you explicitly want to avoid cross-mod issues, though the identifier is also the key to the origin's icon, so keep that in mind (i.e. the origin SomeMod.Guy should have its image titled SomeMod.Guy.png.)

The `langKey` must be a valid path to a properly formatted localization entry on the origin. The formatting is as follows:

```cs
Botanist: {
	DisplayName: Botanist
	Flavor: The druid of the science world; understands what makes life life, what grows and dies, and most importantly, what fungi is the tastiest.
	Description: Starts with 500 lush shivs, 10 wisplants, 10 pink puff, 80 max mana, and an expert guide to plant fiber cordage.
}
```

Your origin will not work properly without localization. Use it!

Furthermore, every individual parameter has a type check and relevant exception if not done well, so debugging should be very manageable. The method returns `true` when successful.

## Additional Overloads 

There's additional overloads for the basic AddOrigin, shown here:

```cs
bool Call(string type, Asset<Texture2D> texture, string identifier, string langKey, (int, int)[] inventory, int head, int body, int legs)
```
Adds armor to the player.

Set any of these to ItemID.None to have no armor at the given part.

```cs
bool Call(string type, Asset<Texture2D> texture, string identifier, string langKey, (int, int)[] inventory, int head, int body, int legs, int[] accessories)
```
Adds accessories to the player.

`accessories` should be smaller than 7 values large or you will crash the game.

```cs
bool Call(string type, Asset<Texture2D> texture, string identifier, string langKey, (int, int)[] inventory, int head, int body, int legs, int[] accessories, int life, int mana = 20, int npcType = -1, int swordReplace = -1, int pickReplace = -1, int axeReplace = -1, int sortPriority = 10, int stars = 3)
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

New Beginnings also supports additional routes to making data. Internally, `EquipData`s handle armor and accessories, `MiscData`s handle life, mana, and everything until stars, and `DelegateData`s handle additional in-depth hooks and modifications not available normally.

You can create these structs with the following methods:
```cs
EquipData Call(string type ["EquipData"], int head, int body, int legs, int[] accessories = Array.Empty<int>());
```
Creates an `EquipData` with the specified information.

```cs
MiscData Call(string type ["MiscData"], int life, int mana = 20, int npcType = -1, int swordReplace = -1, int pickReplace = -1, int axeReplace = -1, int sortPriority = 10, int stars = 3);
```
Creates a `MiscData` with the specified information.

```cs
DelegateData Call(string type ["DelegateData"], Func<bool> condition, Action<List<GenPass>> modifyWorldGen = null, Func<bool> hasCustomSpawn = null, Func<Point16> actualSpawn = null, Action<Player> modifyCreation = null);
```
Creates a `DelegateData` with the specified information.

`condition` creates an unlock condition for the origin. For example, `() => ModLoader.HasMod("Verdant")` would show the condition only if Verdant is installed and enabled.

`modifyWorldGen` works the same as `ModSystem:ModifyWorldGen` does.

`hasCustomSpawn` tells the game if the origin has a custom spawn.

`actualSpawn` overrides the spawn if `hasCustomSpawn` returns true during world generation. Note that you may still return `Point16.NegativeOne` if you want to use the 'default' spawn, for cases where you can't find a valid alternate spawn point.

`modifyCreation` is run right before the player is saved for the first time. This is used by the Nobleman origin to force either hardcore or mediumcore difficulties.


These can all be used with the "AddShortOrigin" overload for Mod.Call. The signature is as follows:

```cs
DelegateData Call(string type ["ShortAddOrigin"], Asset<Texture2D> texture, string identifier, string langKey, (int, int)[] inventory, EquipData equip, MiscData misc, DelegateData delegate);
```

Example:

```cs
            object equip = beginnings.Call("EquipData", ModContent.ItemType<LushWoodHead>(), ModContent.ItemType<LushWoodBody>(), ModContent.ItemType<LushWoodLegs>(),
                new int[] { ModContent.ItemType<HealingFlowerItem>(), ModContent.ItemType<Lightbloom>() });
            object misc = beginnings.Call("MiscData", 60, 20, -1, ModContent.ItemType<LushWoodSword>());
            object dele = beginnings.Call("DelegateData", () => true, (List<GenPass> list) => { }, () => true, () => ModContent.GetInstance<VerdantGenSystem>().apotheosisLocation.Value);
            object result = beginnings.Call("ShortAddOrigin", ModContent.Request<Texture2D>("Verdant/Systems/ModCompat/Textures/MinorSummoner"), "MinorSummoner", 
                "Mods.Verdant.Origins.MinorSummoner", Array.Empty<(int, int)>(), equip, misc, dele);
```

***

## In-Use Reference

My other mod, Verdant, implements two origins which showcase the cross mod tools shown here. If you want to see it in action, or prefer seeing fully implemented code, [refer to this file](https://github.com/GabeHasWon/VerdantMod/blob/1.4.4/Systems/ModCompat/NewBeginningsCompatibility.cs). This file will always be fully up to date with any relevant changes to New Beginnings!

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

```cs
bool Call(string type ["RemoveOrigin"], string identity, Mod mod);
```

Removes the given origin from the game. This will make characters with the removed origin simply "Name the Unloaded", which does nothing but hold the reference to the unloaded origin such that it can be reloaded in the future. 
This will also warn the user in their log that your mod has removed an origin in order to deter malicious code.

```cs
bool Call(string type ["Delay"], Action action);
```

Delays the given Action until right after all New Beginnings origins are added, and right before all crossmod origins are added. This allows you to add in origins properly even if your mod loads before New Beginnings.

```cs
bool Call(string type ["Splash"], LocalizedText text);
```

Adds the given text as an option for the splash text in the origins selection menu.