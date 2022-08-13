## fnc_doorOperate
z/RegalisSCP_CB/addons/room_things/functions/fnc_doorOperate.sqf

This function allows you to open a doors such as Door, Heavy Door, Containment Door, and Elevator Door with given sound and speed, a appropriate one to the door or not.
Useful for when you want to open a door through scripting, bypassing fnc_buttonTrigger (Which is more suitable for when it is executed from a keypad.)

`[_object, _operationType, _index] call SCP_fnc_doorOperate`

0. _object - Object to be controlled. _this would work. <OBJECT> 
1. _operationType - Determines what sounds and speed coef of animation to be played. They are selected by the pre-defined set of strings.  <STRING>
2. _index - Selects which doors to be manipulated in a object with multiple doors. (v0.5) As of now the only it should always be 0 <NUMBER>

Possible _operationType set:
* 'Toggle' - Toggles between open and close. Picks the right sound set automatically for the door.
* 'Open' - Opens the door. Picks the right sound set automatically for the door.
* 'Close' - Closes the door. Picks the right sound set automatically for the door.

* 'Door1 Open' - Opens the door. It plays Door sound with **regular** animation speed.
* 'Door1 Close' - Closes the door. It plays Door sound with **regular** animation speed.
* 'HeavyDoor Open' - Opens the door. It plays Heavy Door sound with **slightly slower** animation speed.
* 'HeavyDoor Close' - Closes the door. It plays Heavy Door sound with **slightly slower** animation speed.
* 'ContainmentDoor Open' - Opens the door. It plays Containment Door sound with **much slower** animation speed.
* 'ContainmentDoor Close' - Closes the door. It plays Containment Door sound with **much slower** animation speed.
* 'Elevator Open' - Opens the door. It plays Elevator sound with **regular** animation speed.
* 'Elevator Close' - Closes the door. It plays Elevator sound with **regular** animation speed.
* 'Elevator Open Beep' - Opens the door. It plays Elevator sound with **regular** animation speed. It also plays the sound as if the elevator has arrived.
* 'Elevator Close Beep' - Closes the door. It plays Elevator sound with **regular** animation speed. It also plays the sound as if the elevator has arrived.

Example
`[_this, 'Open', 0] call SCP_fnc_doorOperate`
`[myDoor, 'Close', 0] call SCP_fnc_doorOperate`

`[myDoor, 'Door1 Open', 0] call SCP_fnc_doorOperate`
`[myDoor, 'ContainmentDoor Close', 0] call SCP_fnc_doorOperate`
