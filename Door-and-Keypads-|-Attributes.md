## Expression
> All keypads

![ExpressionKeypad](https://user-images.githubusercontent.com/58515178/187033293-fcf60947-deae-4cc1-9515-b0a3dc082ffd.png)

This attribute can execute any script typed in here.  
Usually it is only used for selecting what doors to open via [SCP_fnc_buttonTrigger](https://github.com/Sanuki357/Regalis-s-SCP-CB-Assets-for-Arma-3/wiki/Functions-%7C-Door-and-Keypads#fnc_buttontrigger).

### Example 
`[[myDoor], 'None'] call SCP_fnc_buttonTrigger` - Opens _myDoor_ when the keypad is activated.  

`myUnit setDamage 1;` - Kills _myUnit_.

## Required Clearance Level
> Only from Card Reader

![RequiredClearanceLevel](https://user-images.githubusercontent.com/58515178/187033315-525fdf35-c70e-47a1-9318-594c641bf97d.png)

Sets the clearance level of the card reader.  
Rejects any ID card lower than the selected clearance level, otherwise it executes a code in Expression.



### Example 
Level 2 - Rejects Level 1 keycard, but accepts rest of the keycards.   
Level 5 - Only accepts Level 5 keycard.

## Initial door hinge state
> Doors

![InitialDoorHingeState](https://user-images.githubusercontent.com/58515178/187033353-953e8dfb-9073-4c1d-b12a-27938c67ad43.png)

Sets whether the door beings shut or open on the beginning of mission.  
Overrides 3den Editor's door control.
TBD: Add half-open state or something.

### Example 
Close - It starts closed.  
Open - It starts opened.  