### Welcome to the INpureCore wiki!

**NEI Filter scripting guide:**

The filters are written in Javascript. There are several global objects defined by INpureCore when the scripting system initializes. You can use these objects to interact with FML, NEI, and a few specific mods. These objects only exist if the target mod is loaded.

**Key:**

domain: A string in the format of "modid:item or block name". For example: "minecraft:spawn_egg".

int[] metas: An array of meta values you want to show up on NEI. All others are culled. example: [0,1] only shows meta values 0 and 1.

**Global commands:**

These commands are available in any INpureCore script instance.

out.print. Params: String. (Prints string to the console via System.out.println.)

**NEI commands:**

NEI.override. Params: domain, int[] metas. (Force NEI to only show the meta values you specify for the target item or block.)

NEI.hide. Params: domain. (Completely hides the target)

**CreativeTabs commands:**

CreativeTabs.set_tab. Params: domain, tab. (Sets the creative tab of the target. tab parameter is a string. You can find all the tab strings in debug.log or by calling and iterating CreativeTabs.getTabList();)

CreativeTabs.remove_tab. Params: domain. (Removes the target from the creative menu entirely.)

CreativeTabs.getTabList. Params: none. (Returns a string array containing all known creative tabs.)

**FML commands:**

FML.isModLoaded. Params: modid. (Returns a boolean if the modid is loaded.)

**Java commands:**

java.random. Params: ceiling. (Returns a pseudorandom number between 0 and ceiling)

java.ReflectAllBlocks. Params: full class name as string. (Advanced command. Returns an array of all static block instances in the target class. Null fields are discarded.)

java.ReflectAllItems. Params: full class name as string. (Advanced command. Returns an array of all static item instances in the target class. Null fields are discarded.)

**ForgeMicroblock Commands:**

ForgeMicroblock.getRandomMaterial. Params: None. (Returns a string containing a valid microblock material.)

ForgeMicroblock.obliterate_microblocks. Params: int[] metas, material. (Obliterates all ForgeMicroblocks except the ones listed in the meta parameter. All shown blocks will use the selected material.)

**ExtraUtilities Commands:**

ExtraUtilities.obliterate_microblocks. Params: int[] metas, material. (Obliterates all ExtraUtilities microblocks except the ones listed in the meta parameter. All shown blocks will use the selected material.)

**BuildCraft Commands:**

BC.getFacadesSize. Params: None. (Returns an int. This int is how many facades exist.)

BC.obliterate_facades. Params: int. (All facades will be obliterated from NEI except the one at the index selected. Index must be between 0 and BC.getFacadesSize())

**AppliedEnergistics Commands:**

AE2.getSubTypes. Params: None. (Returns a Java list of ItemStacks containing all facades.)

AE2.getNumberOfTypes. Params: None. (Returns an int. Result is equivalent to AE2.getSubTypes().size())

AE2.getFacadeItem. Params: None. (Returns the itemref for AE2 Facades. Obtained through AE2's API.)