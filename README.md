# Advance3D-for-Cardputer-Zero
A lightweight 3D model viewer and editor built with C++ and Raylib for Cardputer Zero. Supports GLTF, GLB, and OBJ models, 
<img src="pic/1.png?raw=true">
<br><br>
Models To Combine<br>
<img src="pic/22.png?raw=true">
<img src="pic/3.png?raw=true">
<img src="pic/2.png?raw=true"><br><br><br>
The Result!<br>
<img src="pic/4.png?raw=true"><br>
You can save it as new file and edit it later!<br><br>
You Can Change Materials<br>
<img src="pic/6.png?raw=true"><br>
I Give Charizard the material of the house<br>
<img src="pic/7.png?raw=true"><br>




Full feature list:

## Viewer

Opens glTF, GLB, FBX , DAE and OBJ models with textures
Plays skeletal animations and switches between them
Four render modes: material, clay, cel shading with outlines, and wireframe
Adjustable directional light and ambient level
Auto-orbit or manual camera, zoom, and  background presets

## Scene editor

Start from an empty scene or an existing file
import 3d Model from huge 3d models catalog!
Combine multiple models in one scene
Move, rotate and scale each model, with uniform or per-axis scaling
Duplicate, delete, split , join, change textures or colors, frame and select models from a list

## Materials

Material library that collects every material in the scene
Create custom materials with an RGB color editor and quick presets
Assign any material to any model, and edit or delete custom materials
A model's original materials are always kept, so you can switch back

## Render to PNG

Export the models in your scene as a clean PNG, without grid, selection or HUD.

- **Live framing preview** of exactly what will be in the image
- **Shaders:** material, clay, cel, wireframe
- **Background:** transparent or solid color
- **Aspect ratios:** 1:1, 4:3, 3:4, 9:16, 16:9
- **Sizes:** 0.5, 1.0 or 2.0 megapixels
- **Tiled rendering**, so the image can be larger than the screen
- Images are saved to `~/Pictures/3d_renders/`

Press `B` to open the render menu. Use the arrow keys to change settings,
`+/-` to zoom and `6` to save.

## Saving

Saves scenes as standard GLB files with embedded textures
Models stay separate when you reopen a saved scene
Name your files, with overwrite confirmation

Built for the Cardputer Zero

Fully keyboard-controlled UI designed for a 240×135 display
Also runs on desktop, with mouse-wheel zoom
