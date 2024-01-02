# Shaders
There are two types of shaders in the engine, 'Engine Essensial` and `Extra Effects`. The names are pretty self-explanatory.
## Engine Essensial
> [!TIP]
> These shaders are essensial for the engine, so don't remove them.
### `shdBlackMask`
This shader will force any draw action to be black
Example:
```
shader_set(shdBlackMaask);
draw_sprite_ext(sprPixel, 0, 240, 240, 160, 180, 0, c_green, 1);
shader_reset();
```
Instead of drawing a green rectangle, it will draw a black rectangle instead.
~(Come to think of it, why not just use `c_black` instead of `c_green`? That's way more convenient!)~

### `shdClipMask` and `shdClipMaskSpr`
Using the [shader clipping method](https://yal.cc/gamemaker-draw-clip/) by [YellowAfterLife](https://yal.cc/), This is the main method on masking in the board in battle.

### `shdGaussianBlur`
Generates a blur effect using a directional blur, you may use [Kawase](https://github.com/jujuadams/kawase), which is also included in the engine, for the blurring instead.

### `shdGradient`
This shader is used to bake a gradient surface into the engine's memory so you don't have to bear with either
```
//I don't know the parameters when I change gradient directions
draw_sprite_ext(spr_gradient, 0, ...);
```
or
```
///This draws a white gradient on the bottom of the screen, rather gpu intensive
gpu_set_blendmode(bm_add);
draw_rectangle_color(0, SinY, 640, 480, c_black, c_black, c_white, c_white, false);
gpu_set_blendmode(bm_normal);
```
But of course you can use
```
gpu_set_blendmode(bm_add);
draw_rectangle_color(0, SinY, 640, 480, c_black, c_black, c_red, c_green, false);
gpu_set_blendmode(bm_normal);
```
for custom colored gradients, you may combine this with QuickGPU.

## Extra effects
> [!TIP]
> These shaders are just for special effects, you may remove them.

### `shdBlackWhite`
This shader makes the drawn contents become black and white, with [gamma correction](https://en.wikipedia.org/wiki/Gamma_correction).

### `shdBlueReduce`
This shader reduces the blueness of the screen for eye protection.
`ShaderSetUniform(AddShaderEffect(shdBlueReduce), "reduceAmount", 0.4);`
This sets the blueness of the screen to 0.6x of it's original level.

### `shdSpliceScreen`
This shader, with unknown origin, allows you to splice the screen into 2 parts and displaces them.
> [!TIP]
> You are advised to use `SpliceScreen()` to call this shader.

### `shdDust`
Credits: [https://github.com/gurpreetsinghmatharoo/gms-thanos-snap](https://github.com/gurpreetsinghmatharoo/gms-thanos-snap)

The shader was once attempted to be used as the dusting method for monster deaths but was replaced afterwards.

### `shdExBlending`
Credits: [Photoshop Blend Mode Shaders in GameMaker](https://www.youtube.com/watch?v=KqDe2JYxukA) 

This shader allows you to use blendmodes from Photoshop, best to use using `oExBlend`.

### `shdHorrifi`
Shader from: [https://gizmo199.itch.io/horri-fi](https://gizmo199.itch.io/horri-fi)
Generates various effects, some are used in [this fight](https://youtu.be/WSUoolH7mAM?t=230).

### `shdInvert`
Credits: [Xor's Shader Tutuorial](https://xorshaders.weebly.com/tutorials/color-shaders-3)
This inverts the color using the shader method instead of the `gpu_set_blendmode_ext(bm_inv_dest_color, bm_zero);` for less GPU weight.
```
shader_set(shdInvert);
draw_circle(mouse_x, mouse_y, 50, false);
shader_reset();
```
This draws a circle with colors inverted inside it.

### `shdNoise`
The shader will generate noise that looks like this

![image](https://github.com/RTFTR/Coalition-Engine/assets/83062244/0df402dd-9799-4d5c-baee-699837fed276)

Rather useful for special effects.

### `shdNoiseFade`
This shader is used for drawing a sprite that will fade in using a noise texture(which can be customised).
Not commonly used.

### `shdSepia`
Credits: [Xor's Shader Tutuorial](https://xorshaders.weebly.com/tutorials/color-shaders-3)

This shader changes the color into a yellow version of black and white.

![image](https://github.com/RTFTR/Coalition-Engine/assets/83062244/35dc58f8-17cb-494a-8ed5-b73755b69efb)

### `shdSine`
Created by Eden's Studio (high ego eden crediting)
This shader allows you to generate a sine wave effect for the screen
```
//Create event
Shader = AddShaderEffect(shdSine, true);
ShaderSetUniform(Shader, "intensity", 1);
ShaderSetUniform(Shader, "amplitude", 10);
ShaderSetUniform(Shader, "mode", 5);

//Step event
ShaderSetUniform(Shader, "time", current_time / 1000);
```