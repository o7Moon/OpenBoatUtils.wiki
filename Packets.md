Currently, all packets are sent from server to client on the `openboatutils:settings` channel.

## Reset
Resets the movement values back to vanilla.
***

Payload:
Packet ID |
-|
0 (`short`)|

## Set Step Height
Sets the player's boat step height, in blocks. The vanilla value is `0f` and the old boatutils uses a value of `1.25f`.
***
Payload:
Packet ID|Step Height|
-|-|
1 (`short`)|`float`|

## Set Default Slipperiness
Sets the slipperiness value that is used for any blocks that don't have a specified slipperiness value. The vanilla value is `0.6f`.
***
Payload:
Packet ID|Default Slipperiness|
-|-|
2 (`short`)|`float`|

## Set Block(s) Slipperiness
Sets the slipperiness value that is used the specified block(s).
***
Payload:
Packet ID|Default Slipperiness|Blocks|
-|-|-|
3 (`short`)|`float`|`String`, comma seperated list of block ID's|

## Set Boat Fall Damage
Sets if the boat takes fall damage and breaks. The vanilla value is `true`.
***
Payload:
Packet ID|Fall Damage|
-|-|
4 (`short`)|`boolean`|


## Set Boat Water Elevation
If true, the boat will move upward in water streams until it reaches the top. This is implemented in the same was as the old boatutils for parity reasons.
***
Payload:
Packet ID|Water Elevation|
-|-|
5 (`short`)|`boolean`|


## Set Boat Air Control
If true, the boat will control in the air like it does on the ground. it's slipperiness value will be taken from `minecraft:air` or the default slipperiness if no value is provided.
***
Payload:
Packet ID|Air Control|
-|-|
6 (`short`)|`boolean`|

## Set Boat Jump Force
If this is greater than `0f` (the default), the player will be able to jump while in the boat, and their y velocity will be set to this value when jumping. `0.36f` is a good value for 1 block tall jumps with a bit of leniency.
***
Payload:
Packet ID|Jump Force|
-|-|
7 (`short`)|`float`|

## Set Mode
Modes are like setting presets. upon receiving this packet the client will set it's settings to those of the mode. do note that mode settings can overlap, think of them like a group of settings you can apply all at once, with a single packet. if the player already has settings applied and you only want the settings from a mode, send a reset packet first.
There is a list of modes [here](https://github.com/o7Moon/OpenBoatUtils/wiki/Modes).
***
Payload:
Packet ID|Mode ID|
-|-|
8 (`short`)|`short`|