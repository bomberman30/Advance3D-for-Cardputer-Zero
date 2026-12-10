# Advance3D-for-Cardputer-Zero
A lightweight 3D model viewer and editor built with C++ and Raylib for Cardputer Zero. Supports GLTF, GLB, and OBJ models, 

Full feature list:

Viewer

Opens glTF, GLB and OBJ models with textures
Plays skeletal animations and switches between them
Four render modes: material, clay, cel shading with outlines, and wireframe
Adjustable directional light and ambient level
Auto-orbit or manual camera, zoom, and  background presets

Scene editor

Start from an empty scene or an existing file
Combine multiple models in one scene
Move, rotate and scale each model, with uniform or per-axis scaling
Duplicate, delete, frame and select models from a list

Materials

Material library that collects every material in the scene
Create custom materials with an RGB color editor and quick presets
Assign any material to any model, and edit or delete custom materials
A model's original materials are always kept, so you can switch back

Saving

Saves scenes as standard GLB files with embedded textures
Models stay separate when you reopen a saved scene
Name your files, with overwrite confirmation

Built for the Cardputer Zero

Fully keyboard-controlled UI designed for a 240×135 display
Also runs on desktop, with mouse-wheel zoom
