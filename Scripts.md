The following are the global scripts that you can search them in the asset browser.
> [!IMPORTANT]
> Do not confuse script names with function names, the script names are names you can see on the right side of your dock, which the function name is 
> 
> `function foo() {}`
> In this case, 'foo'.
## Misc
### `Initalize()`
Initalizes the game.

Returns: `N/A`

No arguments.
### `Enums_And_Macros`
Sets the global enumerators and macros, advised to read through them first.
### `Scribble_Events`
A list of functions used for `scribble_typist_add_event()`.
### `Texts`
Functions related to a custom text writer for users to use.
#### `CreateTextWriter()`
Creates a text writer on the given position.

Returns: `Array<Any>` ([0] -> typist, [1] -> scribble)
| Argument Name | Type | Usage |
| --- | --- | --- |
| `x` | `real` | `The x position of the typer` |
| `y` | `real` | `The y position of the typer` |
| `text` | `string` | `The text string` |
| `skip_enabled` | `bool` | `To enable text skipping by pressing the cancel button` |
| `event` | `array` | `Events you want to add, [0] - string, [1] - function, take it as scribble_typists_add_event()` |

Example:
```
var t = CreateTextWriter(20, 20, "[c_white][fnt_dt_sans][scale,1][spr_sans_head,0][scale,1]blabla[snd_item_heal]\nlba");
t[0].in(0.5, 0)
t[0].sound_per_char(snd_txtTyper, 1, 1, " ^!.?,:/\\|*")
```
## Datas
### `Languages`
This script stores functions related to localisation.
#### `SetLanguage()`
Set the language of the game, you must first set the texts on the external .json file first

Returns: `N/A`

| Argument Name | Type | Usage |
| --- | --- | --- |
| `ID` | `real` | `The id of the language (i.e. LANGUAGE.ENGLISH)` |

Example: `SetLanguage(LANGUAGE.ENGLISH);`
### `Overworld Rooms`
This script contains functions for overworld room control.
#### `LoadCameraLockPositions()`
Loads all the positions for the camera to lock for the sub rooms in overworld.

This is the function where you define **all** room camera lock positions, with examples provided
`ds_list_add(CameraLockPositions, [1200, 802, 1520, 1041]);`
In the array, the elements are left bound, top bound, right bound and bottom bound respectively.

Returns: `N/A`

No arguments.
#### `SetRoomNames()`
Sets all the names of the rooms(including subrooms) in the game.

```
case rUTDemo:
	ds_list_add(RoomNames, "Ruins Entrance");
	ds_list_add(RoomNames, "Ruins some other place");
break
```
In this case, if the current room is `rUTDemo`, then the first sub-room will be named `"Ruins Entrance", the second sub-room will be named `"Ruins some other place"`.

Returns: `N/A`

No arguments.
### `__Player`
This script contains functions for data related to the player in general.
#### `ConvertItemNameToStat()`
Converts the Item name into stats of the Item.

Returns: `N/A`

No Arguments.
#### `__Player()`
This constructor function is for user access to player variables, access them using `Player.`.
##### `.GetBaseStats()`
Gets the base ATK and DEF of the player and then automatically sets it.

Returns: `N/A`

No Arguments.
##### `.GetLvBaseExp()`
Gets the exp needed for the current lv.

Returns: `N/A`

No Arguments.
##### `.GetExpNext()`
Gets the exp needed for the lext lv.

Returns: `N/A`

No Arguments.
##### `.Name()`
Sets/Gets the name of the player.

Returns: `string`

| Argument Name | Type | Usage |
| --- | --- | --- |
| `Name` | `string` | `The name to set (If needed)` |

Example:
To get the name of the player, use `Player.Name()`, if you want to set the name of the player, use `Player.Name("Your name here")`.
## Battle
- `__Battle`
- `__Board`
- `__Enemy`
- `__Soul`
### Bullet
- `Blaster_Scripts`
- `Blaster_Scripts_Unused`
- `Bone_Scripts`
- `Bullet_Functions`
- `Green_Soul_Related_Functions`
- `Make_Platform`
## Overworld
- `Box`
- `Cell`
- `Culling`
- `Overworld`
## Global
- `__Audio`
- `__Camera`
- `Borders`
- `Debug`
## Special Scripts
- `__Duster_Data_Aquiring`
- `Calculation`
- `Drawing`
- `Drawing3D`
- `Effects`
- `QuickGPU`
- `Shaders`
- `Special_Functions`
- `Strings`
- `Surfaces`