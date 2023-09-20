## fnc_1162_itemExchange - Item Exchange for SCP-1162 "A Hole in the Wall"
> z\RegalisSCP_CB\addons\anomaly\functions\fnc_1162_itemExchange.sqf

This performs the risky item exchange on the player, and has be called locally to the player.

TBD: give mission creators more control over what items the hole can dispense.

When this is called for the first time for the specific _object, it creates a 2 arrays of item pool, each containing around 5 to 20 items.
One of item pool is for common and items and other for the rare items.  
Common items are magazines, attachments, and miscellaneous items.  
Rare items are weapons, uniforms, vests, and backpacks.

Once the item pool has been established for the player, or the player has the item pool already, start picking the item to exchange on the both party.

If the player has nothing on them, deal a almost lethal damage (ACE3 Medical compatible) and return the function.  
If the player has something, first the function rolls 20D. If it was higher than 18, pick something from the rare item pool. If not, pick something from the common item pool.  
Pick a random item from the player's inventory, then remove that item, and add the item from the item pool.

The catch is if the player has spammed the action for the range of 5 times to 30 times, it will deal a small damage to the player and remove the item pools from the player, which allows for the player to reroll the item pools.

`[_object] call SCP_fnc_1162_itemExchange`

### Arguments 

* 0: __object_ - Object where the function was called from and play audio from. It is NOT for the caller. <OBJECT> 

### Example 
`[mySCP1162] call SCP_fnc_1162_itemExchange` - Perform the item exchange on the player that called this function locally.