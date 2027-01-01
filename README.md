# Advance3D-for-Cardputer-Zero

A lightweight 3D model viewer, editor and animation tool built with C++ and Raylib for Cardputer Zero. Supports glTF, GLB, FBX, DAE and OBJ models.

<p align="center">
  <img src="pic/1.png?raw=true" width="70%" alt="Advance3D">
</p>

## Screenshots

<table>
  <tr>
    <th width="50%">Combine models (3 in 1)</th>
    <th width="50%">Swap materials (Charizard with the house material)</th>
  </tr>
  <tr>
    <td align="center"><img src="pic/4.png?raw=true" width="100%" alt="Combined models"></td>
    <td align="center"><img src="pic/7.png?raw=true" width="100%" alt="Charizard with house material"></td>
  </tr>
  <tr>
    <th>Mesh Editor</th>
    <th>New Renderer v1.4 (shadows and reflections)</th>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/cffea42f-05c5-4533-a5f4-40aa883ebbc3" width="100%" alt="Mesh editing"></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/dea0c695-1eae-44b2-aaa8-a76b1b6980f4" width="100%" alt="New renderer"></td>
  </tr>
  <tr>
    <th>Normal Renderer</th>
    <th>Pixel Art Style</th>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/f3091809-4bd3-4fa7-9ab2-d96b1efbd3c9" width="100%" alt="Normal renderer"></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/8185e252-43db-4447-8c4e-75ebb09a6345" width="100%" alt="Pixel art style"></td>
  </tr>
</table>

## Contents

- [Keys on the Cardputer Zero](#keys-on-the-cardputer-zero)
- [Main menu and settings](#main-menu-and-settings)
- [Viewer](#viewer)
- [Scene editor](#scene-editor)
- [Mesh editor](#mesh-editor)
- [Rigging and animation editor](#rigging-and-animation-editor)
- [Scene animation](#scene-animation)
- [Materials and textures](#materials-and-textures)
- [Rendering](#rendering)
- [Saving and export](#saving-and-export)

## Keys on the Cardputer Zero

- The arrow keys are the physical keys **Z X C F**.
- Numbered menu rows (`1` to `9`, `0`) can be run by pressing their number.
- If `Shift` does not respond, press `Y` in the mesh, rig or scene animation editor to lock it on. Press `Y` again to release it.

### Shared shortcuts (mesh, rig and scene animation editors)

| Key | Action |
|---|---|
| `Ctrl` + `Z` / `Ctrl` + `Y` | Undo / redo |
| `Ctrl` + `S` | Finish and keep the changes |
| `Ctrl` + `Q` | Discard the changes |
| `G` / `R` / `S` | Move / rotate / scale |
| `Y` | Shift lock on / off |
| `ESC` | Menu (sorted into categories) |

## Main menu and settings

- New scene, open example, open file, settings, exit
- **Settings** (saved to a file): back faces in the viewer, start background (random, studio grey or a sky) and default renderer (studio, pixel art or cel shader)

## Viewer

- Opens glTF, GLB, FBX, DAE and OBJ models with textures
- Plays skeletal animations and scene animations
- Nine render modes, including Studio (shadows and reflections), Pixel art, Cel shading, Material, Clay and Wireframe
- Adjustable directional light and ambient level
- Auto-orbit or manual camera, zoom, sky and color backgrounds
- Shape key sliders

### Viewer shortcuts

| Key | Action |
|---|---|
| Arrows | Move / orbit the camera |
| `Shift` + Up / Down | Camera height |
| `0` / `9` | Zoom in / out |
| `V` | Frame the scene |
| `J` / `L` / `I` / `K` | Rotate the light |
| `U` / `O` | Ambient light down / up |
| `N` / `M` | Previous / next model animation |
| `Q` / `E` | Previous / next scene animation |
| `ESC` | Viewer menu |

**Viewer menu:** light, render mode, ambient, orbit, background, edit mode, renderer, shape keys, scene animation, main menu.

### Shape keys panel

| Key | Action |
|---|---|
| Up / Down | Select a shape key |
| Left / Right | Change its weight (hold to repeat) |
| `BACKSPACE` | Set to 0 |
| `R` | Reset all to the defaults |
| `Q` / `E` | Previous / next model with shape keys |
| `Shift` + arrows | Orbit the camera |
| `ESC` | Back |

## Scene editor

- Start from an empty scene or an existing file
- Import 3D models from a huge catalog, or append a file
- Add 3D text
- Combine multiple models in one scene
- Blender-style move, rotate and scale, with view, world and local axes
- Colored guide line that shows the locked axis
- Duplicate, delete, split, join, rename, hide, export, frame and select models from a list
- Undo

### Scene editor shortcuts

| Key | Action |
|---|---|
| `Q` / `E` | Previous / next model |
| `G` / `R` / `S` | Move / rotate / scale |
| `TAB` | Transform values panel |
| `A` | Uniform scale on / off |
| `V` | Frame the selected model |
| `H` | Show / hide the model list |
| `Y` | Mesh editor |
| `BACKSPACE` | Delete the selected model |
| `0` / `9` | Zoom in / out |
| `Ctrl` + `Z` | Undo |
| `Ctrl` + `S` | Save |
| `Ctrl` + `D` | Duplicate |
| `Ctrl` + `T` | Add 3D text |
| `Ctrl` + `P` | Split mesh |
| `Ctrl` + `J` | Join mesh |
| `Ctrl` + `K` | Shape keys |
| `Ctrl` + `R` | Reset transform |
| `ESC` | Editor menu |

### Editor menu

- **Current model:** move, rotate, scale, mesh edit, rigging, materials, split, join, duplicate, delete, rename, shape keys, transform panel, reset transform, focus, visible on / off, export this model
- **Scene:** models list, materials, textures, append example, append file, add 3D text, renderer, scene animation, view mode, save, save as new, undo, main menu

### Move / Rotate / Scale (modal)

`J K L I U O` move the model only while `G`, `R` or `S` is active.

| Key | Action |
|---|---|
| `J` / `L` | X axis |
| `I` / `K` | Y axis |
| `U` / `O` | Z axis |
| `1` / `2` / `3` | Lock to X / Y / Z. Press again for local, a third time to unlock |
| `TAB` | View axes / world axes |
| `A` | (Scale) uniform / per axis |
| `ENTER` | Apply |
| `ESC` | Cancel |

### Transform values panel (`TAB`)

| Key | Action |
|---|---|
| Up / Down | Select a value |
| Left / Right | Change it (hold to repeat) |
| `BACKSPACE` | Reset the value |
| `A` | Uniform scale on / off |
| `TAB` / `ESC` | Back to the scene |

### Split and join

| Key | Action |
|---|---|
| `Shift` / `SPACE` | (Split) mark several meshes |
| `ENTER` | Split to a new model / join |
| `ESC` | Back |

## Mesh editor

A Blender-style editor for the geometry itself (vertices, edges and faces), fully keyboard-controlled.

- **Three selection modes:** vertex, edge and face
- **Cursor picking** with hover highlight, add to selection, loop select and select linked
- **Solid and wire (X-ray) view.** In solid mode you cannot pick what is hidden behind the mesh
- **Transform tools** with view or world axes and axis lock (world / local)
- **Proportional editing** with smooth falloff and an adjustable radius. With several elements selected, the falloff stays inside the selection
- **Modeling tools:** extrude, inset, bevel, loop cut, knife, dissolve / delete, collapse
- **Copy and paste**, also between models
- **Split** the selected faces into a new model, and switch models from a list
- **Assign materials** to selected faces
- **Shape keys:** create, rename, delete and edit (only move / rotate / scale while a shape key is edited)
- **Modifiers:** Subdivision surface (Catmull-Clark, levels 1 to 3), solidify, wireframe
- **Live preview** for bevel, inset, loop cut and the modifiers
- **Undo / redo** (12 steps), including topology changes
- Triangles are merged into quads, and vertices at the same position are welded, so moving a vertex never tears the mesh
- UVs and vertex colors are kept, normals are recalculated while you edit
- Limit: 40,000 faces per model

### Mesh editor shortcuts

| Key | Action |
|---|---|
| `J` / `L` / `I` / `K` | Move the cursor (holding accelerates) |
| `ENTER` / `SPACE` | Select the element under the cursor only |
| `Shift` + `ENTER` | Add to / remove from the selection |
| `Alt` + `ENTER` | Select the loop under the cursor |
| `Alt` + `Shift` + `ENTER` | Add / remove a loop |
| `Ctrl` + `L` | Select linked |
| `1` / `2` / `3` | Vertex / edge / face mode |
| `A` | Select all / none |
| `W` | Wire (X-ray) / solid |
| `G` / `R` / `S` | Move / rotate / scale |
| `V` | Extrude (edge or face mode), then move |
| `4` | Inset (face mode) |
| `B` | Bevel |
| `U` | Loop cut (edge mode) |
| `T` | Knife |
| `H` | Collapse (merge) |
| `O` | Assign a material (face mode) |
| `BACKSPACE` | Delete faces / dissolve edges and vertices |
| `P` | Proportional editing on / off |
| `N` / `M` | Proportional radius smaller / bigger (hold) |
| `Ctrl` + `C` / `Ctrl` + `V` | Copy / paste |
| `Ctrl` + `P` | Split the selection to a new model |
| `TAB` | Model list |
| `Ctrl` + `Z` / `Ctrl` + `Y` | Undo / redo |
| `Ctrl` + `S` / `Ctrl` + `Q` | Done / discard |
| `Y` | Shift lock |
| `ESC` | Menu |

Deleting every face asks you to press again, and then removes the model.

### Mesh menu

| Category | Contents |
|---|---|
| select | mode, vertex / edge / face, all / none, pick, loop, linked |
| transform | move, rotate, scale, uniform, proportional, radius |
| tools > add geometry | extrude, inset, knife, bevel (width, segments), loop cut (cuts) |
| tools > remove / merge | delete, collapse |
| tools | split, assign material |
| modifiers | subsurf (level), solidify, wireframe |
| edit | undo, redo, copy, paste |
| view | solid / wire |
| other | shape keys, models, done, discard |

In the menu: `I` / `K` select a row, `J` / `L` change its value, `ENTER` runs it, `ESC` goes one level up, `TAB` closes.

### Move / Rotate / Scale (modal)

| Key | Action |
|---|---|
| `J` / `L`, `I` / `K`, `U` / `O` | X, Y, Z |
| `1` / `2` / `3` | Lock to an axis. Again for local, again to unlock |
| `TAB` | View axes / world axes |
| `A` | (Scale) uniform / per axis |
| `P`, `N`, `M` | Proportional on / off, radius |
| `ENTER` | Apply |
| `ESC` | First drops the axis lock, then cancels |

### Knife (`T`)

| Key | Action |
|---|---|
| `J` / `L` / `I` / `K` | Move the knife cursor (snaps to vertices and edges) |
| `Shift` | Snap to the middle of an edge |
| `SPACE` | Add a point |
| `BACKSPACE` | Remove the last point |
| `ENTER` / `ESC` | Cut / cancel |

The camera is locked after the first point.

### Live tools

`ENTER` applies and `ESC` cancels.

| Tool | Keys |
|---|---|
| Bevel | `J` / `L` width, `I` / `K` segments (1 to 8) |
| Inset | `J` / `L` thickness, `I` / `K` depth, `TAB` region / individual |
| Loop cut | `I` / `L` more cuts, `K` / `J` fewer (1 to 8) |
| Subsurf | `I` / `L` higher level, `K` / `J` lower (1 to 3) |
| Solidify | `J` / `L` thickness, `TAB` flip side |
| Wireframe | `J` / `L` thickness |

## Rigging and animation editor

Build a skeleton, paint weights, pose and animate directly on the Cardputer. Open it from the editor menu: `current model >` then `rigging`. Models **with or without** a skeleton are supported.

- **Add a root bone** to a model with no rig, and **extrude** new bones from the selected one
- **Weight painting** with a blue to red heat map
- Move, rotate and scale bones with camera, world and local axes
- Per-bone keyframes with easing (linear, in, out, in-out, hold)
- Two-row timeline: all bones and the selected bone
- Create, rename, duplicate and delete animations
- Non-destructive length change
- Undo / redo (100 steps)

Each bone is a **joint** (a point). To make an arm, place a joint at the shoulder, extrude to the elbow, and paint the upper arm on the shoulder joint.

### How to use

1. Open `rigging`. If the model has no rig, press `V`, place the root and press `ENTER`.
2. Select a joint and press `V` to extrude the next bone.
3. Press `W` and paint the weights.
4. Create an animation with `+ new anim`.
5. Go to a frame, pose a bone with `G`, `R` or `S` and press `ENTER`. A key is set.
6. Repeat on other frames and press `SPACE` to play.
7. Press `Ctrl` + `S`, then save the scene.

The `pose` entry is a single-frame general pose. It cannot be renamed or deleted.

### Rigging shortcuts

| Key | Action |
|---|---|
| `J` / `L` / `I` / `K` | Move the cursor (`Shift` = faster) |
| `ENTER` | Select the bone under the cursor |
| `5` / `6` | Previous / next bone |
| `V` | Add root bone / extrude bone |
| `W` | Weight paint |
| `G` / `R` / `S` | Move / rotate / scale the bone |
| `Ctrl` + `R` | Reset the bone to the rest pose |
| `Q` / `E` | Previous / next frame (`Shift` = 10, hold to repeat) |
| `B` / `Shift` + `B` | Next / previous key |
| `T` / `Shift` + `T` | Insert key: selected bone / all bones |
| `BACKSPACE` / `Shift` + `BACKSPACE` | Delete key: selected bone / all bones in this frame |
| `A` / `D` | Move the bone key back / forward (`Shift` = 10) |
| `7` / `8` | Shorter / longer animation (`Shift` = 30) |
| `SPACE` | Play / stop |
| `N` / `M` | Previous / next animation |
| `Shift` + `N` | New animation |
| `TAB` | Key values / easing panel |
| `F` | Focus on the model |
| `H` | Help on / off |
| `ESC` | Menu |

### Weight paint

| Key | Action |
|---|---|
| `ENTER` (hold) | Paint |
| `Shift` + `ENTER` (hold) | Erase |
| `N` / `M` | Brush smaller / bigger |
| `Q` / `E` | Strength down / up |
| `G` | Pick the bone under the cursor |
| `5` / `6` | Previous / next bone |
| `P` | Proportional: painting one bone takes weight from the others |
| `B` | Front faces only / all faces |
| `O` | Falloff on / off |
| `W` | Exit |

A new rig gives all the weight to the root bone, so it shows red.

### Move / Rotate / Scale and placing a new bone

| Key | Action |
|---|---|
| `J` / `L` / `I` / `K` / `U` / `O` | Change the value |
| `1` / `2` / `3` | Lock to X / Y / Z |
| `A` | (Scale) uniform / per axis |
| `ENTER` / `ESC` | Apply / cancel |

### Rig menu

Categories: **animations**, **pose**, **keys**, **timeline**, **rig / bones**, **weight paint**, **view**, plus undo, redo, save & exit and discard.

`ENTER` or `L` opens a category, `J` or `ESC` goes back. In `animations`: `N` renames, `D` duplicates and `BACKSPACE` deletes the highlighted animation.

Note: saved files contain baked frames, so after reopening, the keys are rebuilt approximately.

## Scene animation

Animate whole scenes: models and camera on one timeline. Open it from the editor menu: `scene animation`.

- Several animations per scene (`default` is the first)
- Keys for position, rotation, scale, bone animation and shape keys of every model
- Camera position and rotation keys
- Bone animation keys: play once, loop or hold a frame, and `end-bone` to stop
- Easing between keys
- Undo / redo (50 steps)
- Saved next to the scene as `<scene>.glb.sanim` and playable in the viewer

### Scene animation shortcuts

| Key | Action |
|---|---|
| `N` / `M` | Previous / next model |
| `G` / `R` / `S` | Move / rotate / scale |
| `TAB` | Transform values panel |
| `Q` / `E` | Previous / next frame (`Shift` = 10) |
| `B` / `Shift` + `B` | Next / previous key |
| `A` / `D` | Move the key back / forward (`Shift` = 10) |
| `1` to `5` | Insert key: position, rotation, scale, bone animation, shape keys |
| `Shift` + `1` to `5` | Delete that channel |
| `T` / `Shift` + `T` | Insert all keys: model / scene |
| `BACKSPACE` | Delete menu for this frame |
| `Shift` + `BACKSPACE` | Delete all keys of the model on this frame |
| `P` / `L` / `K` | Camera key: position / rotation / both (`Shift` deletes) |
| `O` | Change easing |
| `7` / `8` | Shorter / longer animation (`Shift` = 30) |
| `SPACE` | Play / stop |
| `H` | Help |
| `ESC` | Menu |

### Scene animation menu

Categories: **animations** (new, rename, duplicate, delete), **bone anim**, **shape keys**, **camera**, **transform**, **keys** (insert, delete, move, easing), **timeline**, **view**, plus undo, redo, done and discard.

## Materials and textures

- Material library that collects every material in the scene
- Custom materials with an RGB color editor and quick presets
- Material types: normal, transparent and glow
- Assign any material to any model or to selected faces
- A model's original materials are kept
- Texture library: import, export, delete and reuse textures

### Material list shortcuts

| Key | Action |
|---|---|
| `ENTER` | Material menu |
| `N` | Rename |
| `G` | Edit color |
| `S` | Choose texture |
| `R` | Remove texture |
| `BACKSPACE` | Delete material |

### Texture list shortcuts

| Key | Action |
|---|---|
| `ENTER` | Texture menu |
| `I` | Import |
| `E` | Export |
| `BACKSPACE` | Delete |

## Rendering

Open `renderer` from the editor menu or the viewer menu.

- Live framing preview of exactly what will be in the image
- Shader (render mode)
- Background: transparent or solid color / sky
- Aspect ratios: 1:1, 4:3, 3:4, 9:16, 16:9
- Sizes: 0.5, 1.0 or 2.0 megapixels
- Tiled rendering, so the image can be larger than the screen
- **Save PNG** to `~/Pictures/3d_renders/`, without grid, selection or HUD
- **Render animation** to video

Use the arrow keys to change settings, `0` / `9` to zoom and `J` / `L` / `I` / `K` to rotate the light.

## Saving and export

- Saves scenes as standard GLB files with embedded textures
- Models stay separate when you reopen a saved scene
- Export a single model
- Name your files, with overwrite confirmation

Built for the Cardputer Zero
