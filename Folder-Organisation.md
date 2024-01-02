This part will inform you about **how the folder is being organised** in this engine so you would not need to spend a lot of time looking for a certain function or cause difficulties for others to have issues finding a custom function that you pushed
***
# Major Folders
There are 10 major folders, most of them are very self-explanatory so I wouldn't go into details about them.
* Addons - The folder for additional codes from other coders for better performance, usually libraries such as [Scribble](https://github.com/JujuAdams/scribble)
* Notes - Contains some notes on using certain functions or the engine itself
***
# Folder Contents
There are a **lot** of sub-folders in the engine, so you might get lost trying to look for a certain asset, but don't worry, the folder name usually indicates where your target asset is.
## Addons
As mentioned earlier, there are quite an amount of addons in this engine to ensure it's performance, and some for just fancy effects, here is a list of the functions in alphabetical order.
* [Bloom](https://marketplace.gamemaker.io/assets/4729/simple-bloom-shader) - Using a shader to create a bloom effect (Note that it does not work well with colored sprites from `draw_sprite_ext()` and etc.
* [Canvas](https://github.com/tabularelf/Canvas) - Non-volatile surfaces for GameMaker 2023+, good for saving surfaces for further use.
* [Clean Shapes](https://github.com/JujuAdams/Clean-Shapes) - Antialiased primitives library for GameMaker Studio 2023.1, good for drawing precise shapes
* [DoLater](https://github.com/JujuAdams/DoLater) - Better call_later() code execution for GameMaker 2022 LTS ~(using this for no particular reason)~
* [Input](https://github.com/offalynne/Input) - Comprehensive cross-platform input for GameMaker 2022 LTS, main source of input checking in this engine
* [Lexicon](https://github.com/tabularelf/lexicon/) - Language localisation system
* Line System - A WIP effect system using lines to generate effects ~(idea was widely stolen for clickteam games smhsmh)~
* [Outline Shader](https://krug-dev.itch.io/outline-system) - Outline shader for text, sprites and surfaces, not recommended for drawing outlined texts as Scribble's font baking already covered that, but the other uses of this shader is useful for certain scenarios.
* [Point Distance Nearest](https://marketplace.gamemaker.io/assets/7731/nearest-collision-point) - Finds the nearest distance to an object (not very useful for now, you may remove it if you don't want extra assets)
* [Rainbow Futrure](https://marketplace.gamemaker.io/assets/674/rainbow-future) - Just an early shader asset used for fancy menu screen, you may remove it
* [TurboGML](https://github.com/FoxyOfJungle/TurboGML) - Collection of useful GML functions that you may use in your game, kind of reliant in the engine
* [TweenGMX](https://marketplace.gamemaker.io/assets/10871/tweengmx) - Main method on Tweening (Value easing, which means changing a value from a to b in methods other than linear)