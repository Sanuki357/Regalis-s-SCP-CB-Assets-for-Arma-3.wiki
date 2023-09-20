## fnc_doorOperate
> z/RegalisSCP_CB/addons/room_things/functions/fnc_doorOperate.sqf

This function allows you to open a doors such as Door, Heavy Door, Containment Door, and Elevator Door with the provided sound and speed, whether automatically detect the appropriate presets to the door or manually selected set which can be played on any door.

Useful for when you want to open a door through scripting, bypassing fnc_buttonTrigger (Which is more suitable for when it is called from a keypad.)  

`[_object, _operationType, _index] call SCP_fnc_doorOperate`

### Arguments 

* 0: __object_ - Object to be controlled. _this would work. <OBJECT>   
* 1: __operationType_ - Determines what sounds and speed coef of animation to be played. They are selected by the pre-defined set of strings.  <STRING>   
* 2: __index_ - Selects which doors to be manipulated in a object with multiple doors. (v0.5) As of now the only it should always be 0 <NUMBER>  

### Possible _operationType set
**Automatic effect selection**

'Toggle' - Toggles between open and close. Picks the right sound set automatically for the door.  
'Open' - Opens the door. Picks the right sound set automatically for the door.  
'Close' - Closes the door. Picks the right sound set automatically for the door.   

**Manual**

'Door1 Open' - Opens the door. It plays Door sound with _**regular**_ animation speed.  
'Door1 Close' - Closes the door. It plays Door sound with _**regular**_ animation speed.  

'HeavyDoor Open' - Opens the door. It plays Heavy Door sound with _**slightly slower**_ animation speed.  
'HeavyDoor Close' - Closes the door. It plays Heavy Door sound with _**slightly slower**_ animation speed.  

'ContainmentDoor Open' - Opens the door. It plays Containment Door sound with _**much slower**_ animation speed.  
'ContainmentDoor Close' - Closes the door. It plays Containment Door sound with _**much slower**_ animation speed.  

'Elevator Open' - Opens the door. It plays Elevator sound with _**regular**_ animation speed.  
'Elevator Close' - Closes the door. It plays Elevator sound with _**regular**_ animation speed.  

'Elevator Open Beep' - Opens the door. It plays Elevator sound with _**regular**_ animation speed. It also plays the sound as if the elevator has arrived.  
'Elevator Close Beep' - Closes the door. It plays Elevator sound with _**regular**_ animation speed. It also plays the sound as if the elevator has arrived.  

### Example 

`[_this, 'Toggle', 0] call SCP_fnc_doorOperate` - Toggles between open and close of __this_  
`[_this, 'Open', 0] call SCP_fnc_doorOperate` - Opens __this_  
`[myDoor, 'Close', 0] call SCP_fnc_doorOperate` - Opens _myDoor_  
`[myDoor, 'Door1 Open', 0] call SCP_fnc_doorOperate` - Opens _myDoor_ with Door sound and speed.  
`[myDoor, 'ContainmentDoor Close', 0] call SCP_fnc_doorOperate` - Opens myDoor with Containment Door sound and speed.

## fnc_buttonTrigger
> z/RegalisSCP_CB/addons/room_things/functions/fnc_buttonTrigger.sqf

This function executes the appropriate functions for each _targets defined in EGVAR(operatable,type)[] of CfgVehicle. At the moment it is only used to open a door without the hurdle of using fnc_doorOperate.

`[[_targets]] call SCP_fnc_buttonTrigger`

### Arguments 

* 0: _[\_targets]_ - Objects to be controlled. Can be multiple. <OBJECT|ARRAY>

### Example 

`[[myDoor], 'None'] call SCP_fnc_buttonTrigger`  - Open or closes myDoor.  
`[[myDoor0, myDoor1, myDoor2], 'None'] call SCP_fnc_buttonTrigger` - Open or closes myDoor0, myDoor1, and myDoor2.

## fnc_buttonTriggerDelay
> z/RegalisSCP_CB/addons/room_things/functions/fnc_buttonTriggerDelay.sqf

This function calls fnc_buttonTrigger for each _targets, but after _delayDur seconds, plays a audio, then calls fnc_buttonTrigger again. During the _delayDur after interacting with the button and _cooldownDur seconds after the second call, this will prevent player from interacting with the button to prevent a unexpected behavior.

`[[_targets], _caller, _delayType, _delayDur, _memoryPoint, _cooldownDur] call SCP_fnc_buttonTriggerDelay`

### Arguments 

* 0: _[\_targets]_ - Objects to be controlled. Can be multiple objects. <OBJECT|ARRAY>
* 1: __caller_ - Object that plays the _delayType audio. <OBJECT>
* 2: __delayType_ - Sets how the delay and audio should sound like. At the moment the only option is "Lockroom" which plays the beeping audio before calling script for the second. Default is "Lockroom". TBD a silent variation and other unique stuff. <STRING>
* 3: __delayDur_ - Determines how many seconds of wait for the second calling should be. The exact length of wait is _delayDur seconds plus 3 seconds to wait for the audio to finish playing. Default is 3 seconds" <NUMBER>
* 4: __memoryPoint_ - Determines where the audio should play from. Usually the it is "button_f". If none or a non-existing memory point is given, it will play the audio from 1 Y axis above _targets origin. <STRING>
* 5: __cooldownDur_ - Determines how many seconds of cool down there should be before players can interact with the keypad again. This gives a time for the doors to fully close so players cannot jam the door. Default is 1.2 seconds which is just enough for the regular door to close. <NUMBER>

### Example 

`[[myDoor], myButton, "Lockroom", 3, "button_f", 1.2] call SCP_fnc_buttonTriggerDelay` - Opens myDoor. Then in 3 seconds, myButton beeps, then myDoor closes. myButton becomes interactive in 1.2 seconds after myDoor closed.  
`[[myDoor, myGate], myButton, "Lockroom", 10, "button_f", 3] call SCP_fnc_buttonTriggerDelay` - Opens myDoor and myGate. Then in 10 seconds, myButton beeps, then myDoor and myGate closes. myButton becomes interactive in 3 seconds after myDoor and myGate closed (because myGate which is **Containment Gate** closes slower than myDoor, therefore needing more making the button interactive again to prevent a unexpected behavior).

## fnc_buttonTriggerNear
> z/RegalisSCP_CB/addons/room_things/functions/fnc_buttonTriggerNear.sqf

Calls fnc_buttonTrigger for every applicable objects within _radius using nearObjects. This is used as default expression when a keypad has no executable script or was placed via Zeus.

`[_caller, _radius] call SCP_fnc_buttonTriggerNear`

### Arguments 

* 0: __caller_ - Object in the centre of radius. <OBJECT>
* 0: __radius_ - The size of radius. Default is 5. <NUMBER>

### Example 

`[myButton, 5] call SCP_fnc_buttonTriggerNear` - Opens whatever door within the radius emitted from myButton.

## fnc_clearanceLevelCheck
> z/RegalisSCP_CB/addons/room_things/functions/fnc_clearanceLevelCheck.sqf

Returns true and plays a positive beep from _memoryPoint of _object if _caller has a keycard above or the same level of _requiredLvl.
Returns false and plays a negative beep from _memoryPoint of _object if _caller has a keycard below the level of _requiredLvl.

`[_object, _caller, _requiredLvl, _memoryPoint] call SCP_fnc_clearanceLevelCheck`

### Arguments 

* 0: __object_ - Object that plays the beep audio. <OBJECT>
* 1: __caller_ - Unit to check the inventory of. <OBJECT>
* 2: __requiredLvl_ - The clearance level required to call the script. <NUMBER>
* 3: __memoryPoint_ - Memory Point to play the beep audio from. Usually it is "button_f". If none or a non-existing memory point is given, it will play the audio from 1 Y axis above _targets origin. <STRING>

### Example 

`[myButton, myUnit, 2, "button_f"] call SCP_fnc_clearanceLevelCheck` - Checks the inventory of myUnit to see if it has a keycard above the level of 2.  
`[myButton, player, 4, "button_f"] call SCP_fnc_clearanceLevelCheck` - Checks the inventory of unit of the client to see if it has a keycard above the level of 4. This has to be called locally to the unit that is being checked. 

## fnc_buttonExecExpression
> z/RegalisSCP_CB/addons/room_things/functions/fnc_buttonExecExpression.sqf

Locally executes the expression stored in SCP_CB_Operetable_PressExpression in _object. If there's no code, it will call SCP_fnc_buttonTriggerNear as the default response.

`[_object] call SCP_fnc_buttonExecExpression`

### Arguments 

* 0: __object_ - Object that contains a expression. <OBJECT>

### Example 

`[myButton] call SCP_fnc_buttonExecExpression` - Checks the stored script and executes it. If there's no code, resort to the default.

## fnc_buttonSound
> z/RegalisSCP_CB/addons/room_things/functions/fnc_buttonSound.sqf

**Under construction**

## fnc_elevatorOperate
> z/RegalisSCP_CB/addons/room_things/functions/fnc_elevatorOperate.sqf

**Placeholder**