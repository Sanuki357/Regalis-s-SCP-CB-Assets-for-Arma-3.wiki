## fnc_doorOperate
> z/RegalisSCP_CB/addons/room_things/functions/fnc_doorOperate.sqf

This function allows you to open a doors such as Door, Heavy Door, Containment Door, and Elevator Door with given sound and speed, whether the automatically selected appropriate one to the door or manually selected set which can be played on any door.

Useful for when you want to open a door through scripting, bypassing fnc_buttonTrigger (Which is more suitable for when it is executed from a keypad.)  

`[_object, _operationType, _index] call SCP_fnc_doorOperate`

### Arguments 

* 0: __object_ - Object to be controlled. _this would work. <OBJECT> 
* 1: __operationType_ - Determines what sounds and speed coef of animation to be played. They are selected by the pre-defined set of strings.  <STRING>
* 2: __index_ - Selects which doors to be manipulated in a object with multiple doors. (v0.5) As of now the only it should always be 0 <NUMBER>  

### Possible _operationType set
**Automatic effect selection**
* 'Toggle' - Toggles between open and close. Picks the right sound set automatically for the door.
* 'Open' - Opens the door. Picks the right sound set automatically for the door.
* 'Close' - Closes the door. Picks the right sound set automatically for the door.  

**Manual**
* 'Door1 Open' - Opens the door. It plays Door sound with _**regular**_ animation speed.
* 'Door1 Close' - Closes the door. It plays Door sound with _**regular**_ animation speed.
* 'HeavyDoor Open' - Opens the door. It plays Heavy Door sound with _**slightly slower**_ animation speed.
* 'HeavyDoor Close' - Closes the door. It plays Heavy Door sound with _**slightly slower**_ animation speed.
* 'ContainmentDoor Open' - Opens the door. It plays Containment Door sound with _**much slower**_ animation speed.
* 'ContainmentDoor Close' - Closes the door. It plays Containment Door sound with _**much slower**_ animation speed.
* 'Elevator Open' - Opens the door. It plays Elevator sound with _**regular**_ animation speed.
* 'Elevator Close' - Closes the door. It plays Elevator sound with _**regular**_ animation speed.
* 'Elevator Open Beep' - Opens the door. It plays Elevator sound with _**regular**_ animation speed. It also plays the sound as if the elevator has arrived.
* 'Elevator Close Beep' - Closes the door. It plays Elevator sound with _**regular**_ animation speed. It also plays the sound as if the elevator has arrived.  

### Example 

`[_this, 'Toggle', 0] call SCP_fnc_doorOperate` - Toggles between open and close of __this_

`[_this, 'Open', 0] call SCP_fnc_doorOperate` - Opens __this_

`[myDoor, 'Close', 0] call SCP_fnc_doorOperate` - Opens _myDoor_

`[myDoor, 'Door1 Open', 0] call SCP_fnc_doorOperate` - Opens _myDoor_ with Door sound and speed.

`[myDoor, 'ContainmentDoor Close', 0] call SCP_fnc_doorOperate` - Opens myDoor with Containment Door sound and speed.


## fnc_buttonTrigger
> z/RegalisSCP_CB/addons/room_things/functions/fnc_buttonTrigger.sqf

This function executes the appropriate functions for each _target defined in EGVAR(operatable,type)[] of CfgVehicle.

TDB: Delay Type: Allows you to set how they delay between activation and deactivation, for example "LockRoom" will open the door, then wait for 10 seconds, play the warning beeping sound, then closes the door.

`[[_targets], _delayType] call SCP_fnc_buttonTrigger`

### Arguments 

* 0: _[\_targets]_ - Objects to be controlled. _this would work. <OBJECT|ARRAY> 
* 1: __delayType_ - Determines how delayed the activation and deactivation should be. (v0.5) As for now the only valid option is 'None' <STRING>

### Example 

`[[_this], 'None'] call SCP_fnc_buttonTrigger`

`[[myDoor], 'None'] call SCP_fnc_buttonTrigger`

`[[myDoor0, myDoor1, myDoor2], 'None'] call SCP_fnc_buttonTrigger`

## fnc_clearanceLevelCheck
> z/RegalisSCP_CB/addons/room_things/functions/fnc_clearanceLevelCheck.sqf

Under construction

## fnc_buttonSound
> z/RegalisSCP_CB/addons/room_things/functions/fnc_buttonSound.sqf

Under construction

## fnc_elevatorOperate
> z/RegalisSCP_CB/addons/room_things/functions/fnc_elevatorOperate.sqf

Under construction, unfinished feature