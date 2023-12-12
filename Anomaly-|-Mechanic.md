## Vision check and movement mechanic for SCP-173 "The Sculpture"
> z\RegalisSCP_CB\addons\anomaly\functions\173\\...  
> z\RegalisSCP_CB\addons\anomaly\functions\misc\\...

The vision check for SCP-173 to move out of sight of units is done with a line of sight check, brightness of light shining the sculpture, and distance.

It will decide to move once the following checks are met:
1. If any victims are not within the 500m radius, SCP-173 will remain still.
2. The victim does not have the `SCP_CB_173_Ignore` variable set to true.
3. The victim is facing away. The view cone for a unit is roughly 90° horizontally and 60° vertically.  
4. No objects are obstructing the vision.  
5. The sculpture is not well-lit by sunlight or other illumination. Or is viewed by a unit with NVG.

Once these are checked, SCP-173 will move close to the closest victim using [agent](https://community.bistudio.com/wiki/createAgent) to find the path.  
It will move to anywhere a regular AI can move to. E.g. inside a building with appropriate Path LOD, which does come with the facility of this mod.

Once the sculpture is close enough to the victim, it will kill the victim with a _crunch_.

Both player-controlled unit and AI unit has the view cone.

A specified unit can be ignored by SCP-173 by setting the `SCP_CB_173_Ignore` variable to true.  
For example, this is useful when you want to protect Zeus from being killed while staying near your players.  
Or, to make a fun situation where players must find out who is not being targeted by SCP-173 and kill that player while avoiding getting killed by SCP-173.  
Example: `myUnit setVariable ["SCP_CB_173_Ignore", true];`

## Item Exchange mechanic for SCP-1162 "A Hole in the Wall"
> z\RegalisSCP_CB\addons\anomaly\functions\fnc_1162_itemExchange.sqf

This performs the risky item exchange on the player, and has be called locally to the player.

TBD: give mission creators more control over what items the hole can dispense.

When this is called for the first time for the specific player, it creates a 2 arrays of item pool, each containing around 5 to 20 items.
One of item pool is for common and items and other for the rare items.  
Common items are magazines, attachments, and miscellaneous items.  
Rare items are weapons, uniforms, vests, and backpacks.

Once the item pool has been established for the player, or the player has the item pool already, start picking the item to exchange on the both party.

If the player has nothing on them, deal a almost lethal damage (ACE3 Medical compatible) and return the function.  
If the player has something, first the function rolls 20D. If it was higher than 18, pick something from the rare item pool. If not, pick something from the common item pool.  
Pick a random item from the player's inventory, then remove that item, and add the item from the item pool.

The catch is if the player has spammed the action for the range of 5 times to 30 times, it will deal a small damage to the player and remove the item pools from the player, which allows for the player to reroll the item pools.

`[_object] call SCP_fnc_1162_itemExchange`
* 0: __object_ - Object where the function was called from and play audio from. It is NOT for the caller. <OBJECT> 

Example: `[mySCP1162] call SCP_fnc_1162_itemExchange;` - Perform the item exchange on the player that called this function locally.