## Expression
> All keypads

This attribute can execute any script typed in here.  
Usually it is only used for selecting what doors to open via [SCP_fnc_buttonTrigger](https://github.com/Sanuki357/Regalis-s-SCP-CB-Assets-for-Arma-3/wiki/Functions-%7C-Door-and-Keypads#fnc_buttontrigger).


### Example 
`[[myDoor], 'None'] call SCP_fnc_buttonTrigger` - Opens _myDoor_ when the keypad is activated.  
`myUnit setDamage 1;` - Kills _myUnit_.

## Required Clearance Level
> Only from Card Reader

Sets the clearance level of the card reader.  
Rejects any ID card lower than the selected clearance level, otherwise it executes a code in Expression.

### Example 
Level 2 - Rejects Level 1 keycard, but accepts rest of the keycards.   
Level 5 - Only accepts Level 5 keycard.

## Initial door hinge state
> Doors

Sets whether the door beings shut or open on the beginning of mission.  
Overrides 3den Editor's door control.
TBD: Add half-open state or something.

### Example 
Close - It starts closed.  
Open - It starts opened.  