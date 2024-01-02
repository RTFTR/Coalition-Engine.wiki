# Rooms
There are 10 rooms bundled within the engine, but **only 5 would matter most to you, as the developer**
- rDebug
- rInitalize
- rIntro
- room_battle
- room_gameover

## rDebug
Inside this room contains the debug object of this engine, you may view the list of rooms, listen to list of audio, internal or external, and view sprites autosized to fit to screen 
> [!CAUTION]
> Nine-slice sprites are not displayed correctly and the issue will be fixed in future versions.
This is the **default** room for the engine as set in `oGlobal` Game Start Event.

## rInitalize
This room is just a dummy room for the game to initalize itself and uninitalize itself(if required) to set up variables.
> [!WARNING]
> This room must not be removed and should remain as the first room
> There should be a home icon displayed on the left if the room is the first room as shown below

> ![image](https://github.com/RTFTR/Coalition-Engine/assets/83062244/bf6d06c3-7abb-4575-abbc-22bb91ac0b47)

## rIntro
Room for the normal menu sequence of Undertale. ~(Which I know almost none of you use)~

## room_battle
The room where enemy encounters take place in.

## room_gameover
The room where the gameover sequence take place.

***
Here are the list of rooms for showcase purposes.
## room_overworld
The default showcase room for the Last Corridor in Undertale, it includes a dialog when tried to exit, a save point, foreground pillars, and a cheap Sans fight intro sequence once reaching the center.

## room_Replay
The room for playing recorded plays, the purpose of this room and it's contents are not nessacary and unfinished.

## rRestart
A room for displaying restart text for entertainment purposes.

## rUTDemo
A room of most of the ruins, currently only supporting two room of it, showcasing how the overworld system works.

`room_end` is not a required room in the engine and may be removed.