# Advance3D-for-Cardputer-Zero
A lightweight 3D model viewer and editor built with C++ and Raylib for Cardputer Zero. Supports glTF, GLB, FBX, DAE and OBJ models.<br>
<img src="pic/1.png?raw=true">
<br><br>
3 model combined to 1 model!<br>
<img src="pic/4.png?raw=true"><br>
I Give Charizard the material of the house<br>
<img src="pic/7.png?raw=true"><br>
Mesh Editor<br>
<img width="316" height="165" alt="Mesh editing" src="https://github.com/user-attachments/assets/cffea42f-05c5-4533-a5f4-40aa883ebbc3" /><br>
New Renderer (v1.4) (with shadows and reflections)<br>
<img width="317" height="171" alt="NewRenderer" src="https://github.com/user-attachments/assets/dea0c695-1eae-44b2-aaa8-a76b1b6980f4" />

Full feature list:

## Viewer

- Opens glTF, GLB, FBX, DAE and OBJ models with textures
- Plays skeletal animations and switches between them
- Four render modes: material, clay, cel shading with outlines, and wireframe
- Adjustable directional light and ambient level
- Auto-orbit or manual camera, zoom, and background presets

### Viewer shortcuts

On the Cardputer Zero the arrow keys are the physical keys **Z X C F**.

| Key | Action |
|---|---|
| Arrows | Move / orbit the camera |
| `Shift` + Up / Down | Camera height |
| `0` / `9` | Zoom in / out |
| `V` | Frame the scene |
| `J` / `L` / `I` / `K` | Rotate the light |
| `U` / `O` | Ambient light down / up |
| `N` / `M` | Previous / next animation |
| `B` | Render menu |
| `ESC` | Settings menu |

## Scene editor

- Start from an empty scene or an existing file
- Import 3D models from a huge catalog
- Combine multiple models in one scene
- Blender-style move, rotate and scale, with view, world and local axes
- Colored guide line that shows the locked axis
- Duplicate, delete, split, join, rename, change textures or colors, frame and select models from a list

### Scene editor shortcuts

| Key | Action |
|---|---|
| `Q` / `E` | Previous / next model |
| `G` / `R` / `S` | Move / rotate / scale |
| `TAB` | Transform values panel |
| `A` | Uniform scale on / off |
| `BACKSPACE` | Reset rotation and scale |
| `V` | Frame the selected model |
| `H` | Show / hide the model list |
| `P` | Materials of the selected model |
| `T` | Split mesh |
| `D` | Join mesh |
| `W` | Rename model |
| `Y` | Mesh editor |
| `B` | Render menu |
| `0` / `9` | Zoom in / out |
| `ESC` | Editor menu |

The material list, textures, append, save, duplicate and delete are in the editor menu (`ESC`).

#### Move / Rotate / Scale (modal)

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

#### Transform values panel (`TAB`)

| Key | Action |
|---|---|
| Up / Down | Select a value |
| Left / Right | Change it (hold to repeat) |
| `BACKSPACE` | Reset the value |
| `A` | Uniform scale on / off |
| `TAB` / `ESC` | Back to the scene |

#### Split and join

| Key | Action |
|---|---|
| `Shift` / `SPACE` | (Split) mark several meshes |
| `ENTER` | Split to a new model / join |
| `ESC` | Back |

## Mesh editor

A Blender-style editor for the geometry itself (vertices, edges and faces), fully keyboard-controlled.

- **Three selection modes:** vertex, edge and face
- **Cursor picking** with a crosshair moved by the keyboard, with hover highlight
- **Single select, add to selection (Shift) and loop select (Alt)**
- **Solid and wire (X-ray) view.** In solid mode you cannot pick what is hidden behind the mesh
- **Both sides of faces are visible** while editing (no backface culling)
- **Transform tools:** move, rotate and scale, with view or world axes and axis lock (world / local)
- **Proportional editing** with smooth falloff and an adjustable radius
- **Modeling tools:** extrude, inset, bevel, loop cut, knife, dissolve / delete, collapse
- **Assign materials** to selected faces
- **Subdivision surface** (Catmull-Clark), levels 1 to 3
- **Live preview** for bevel, inset, loop cut and subsurf: change the values, then apply or cancel
- **Undo / redo** (12 steps), including topology changes
- **Done / Discard:** keep the changes or restore the original model
- **Right-hand menu** with the tools and settings, for when you forget a shortcut
- Triangles are merged into quads for editing, and vertices with the same position (UV seams, hard edges) are welded, so moving a vertex never tears the mesh
- UVs and vertex colors are kept. Normals are recalculated while you edit (smooth under 60 degrees, hard edges stay hard)
- Limit: 40,000 triangles per model (memory limit of the Cardputer)

### Mesh editor shortcuts

The arrow keys (**Z X C F** on the Cardputer Zero) move the camera, and `0` / `9` zoom.

#### Normal mode

| Key | Action |
|---|---|
| `J` / `L` / `I` / `K` | Move the cursor left / right / up / down (holding accelerates) |
| `ENTER` / `SPACE` | Select the element under the cursor, and deselect everything else |
| `Shift` + `ENTER` | Add to / remove from the selection |
| `Alt` + `ENTER` | Select the **loop** under the cursor (edge loop in edge mode, face ring in face mode) |
| `Alt` + `Shift` + `ENTER` | Add a loop to the selection (again on a selected loop removes it) |
| `1` / `2` / `3` | Vertex / edge / face mode |
| `A` | Select all / select none |
| `W` | Wire only (X-ray) / solid |
| `G` | Move |
| `R` | Rotate |
| `S` | Scale |
| `V` | Extrude (edge or face mode), then move |
| `4` | Inset (face mode) |
| `B` | Bevel |
| `U` | Loop cut (edge mode) |
| `T` | Knife |
| `H` | Collapse (merge) |
| `O` | Assign a material to the selected faces (face mode) |
| `BACKSPACE` | Delete faces / dissolve edges and vertices |
| `P` | Proportional editing on / off |
| `N` / `M` | Proportional radius smaller / bigger (hold) |
| `CTRL` + `Z` | Undo |
| `Y` | Redo |
| `D` | Done (keep changes) |
| `Q` | Discard (restore the original model) |
| `ESC` | Open the right-hand menu |

Notes:

- Loop select stops at triangles. An edge loop also stops at a vertex that does not have exactly 4 edges (for example a cube corner). Add a loop cut (`U`) or subsurf first to test it.
- `BACKSPACE` on faces **deletes** them, on edges or vertices it **dissolves** them (merges the faces around them).
- Collapse: edge mode merges both ends of every selected edge, vertex mode merges all selected vertices into one, face mode turns each selected face into a point.
- A material with a texture needs a mesh with UVs.

#### Move / Rotate / Scale (modal)

Used after `G`, `R`, `S`, and after `V` (extrude).

| Key | Action |
|---|---|
| `J` / `L` | X axis |
| `I` / `K` | Y axis |
| `U` / `O` | Z axis |
| `1` / `2` / `3` | Lock to X / Y / Z. Press again for the object's local axis, again to turn the lock off |
| `TAB` | View axes / world axes |
| `A` | (Scale) uniform / per axis |
| `P`, `N`, `M` | Proportional editing on / off, radius smaller / bigger |
| `ENTER` | Apply |
| `ESC` | First press drops the axis lock, second press cancels |

Movement speed depends on the zoom: the closer the camera, the finer the movement.

#### Knife (`T`)

| Key | Action |
|---|---|
| `J` / `L` / `I` / `K` | Move the knife cursor (snaps to vertices and edges) |
| `Shift` | Snap to the middle of an edge |
| `SPACE` | Add a point |
| `BACKSPACE` | Remove the last point |
| `ENTER` | Cut |
| `ESC` | Cancel |

The camera is locked once the first point is placed. A face is cut only when the line crosses it from side to side. UVs are not interpolated at new points, so textures may stretch near the cut.

#### Bevel (`B`)

| Key | Action |
|---|---|
| `J` / `L` | Width (hold) |
| `I` / `K` | Segments (1 to 8) |
| `ENTER` / `ESC` | Apply / cancel |

Bevels the selected edges, or the border of the selected faces. The width is limited to 45% of the shortest edge.

#### Inset (`4`, face mode)

| Key | Action |
|---|---|
| `J` / `L` | Thickness (hold) |
| `I` / `K` | Depth (hold) |
| `TAB` | Region (one inset around the whole selection) / individual (each face separately) |
| `ENTER` / `ESC` | Apply / cancel |

The new inner faces stay selected, so you can extrude or move them right after.

#### Loop cut (`U`, edge mode)

| Key | Action |
|---|---|
| `I` / `L` | More cuts |
| `K` / `J` | Fewer cuts (1 to 8) |
| `ENTER` / `ESC` | Apply / cancel |

Select an edge first. The cut goes around the ring of quads that the edge belongs to.

#### Subsurf (menu only)

| Key | Action |
|---|---|
| `I` / `L` | Higher level |
| `K` / `J` | Lower level (1 to 3) |
| `ENTER` / `ESC` | Apply / cancel |

#### Right-hand menu (`ESC`)

| Key | Action |
|---|---|
| arrows or `I` / `K` | Up / down |
| arrows or `J` / `L` | Change the value of the row |
| `ENTER` | Run the row |
| `TAB` / `ESC` | Back to the model |

Menu rows:

- **Basic:** mode, move, rotate, scale, view (wire / solid), proportional on/off, proportional size, select all / none, undo, redo
- **Tools:** bevel width, bevel segments, inset, bevel, knife, loop cut count, loop cut, collapse, extrude, assign material, dissolve / delete
- **Modifiers:** subsurf level, subsurf (apply)
- **Operations:** done, discard


## Rigging and animation editor

Pose the skeleton of a rigged model and create or edit its animations, directly on the Cardputer. Select a model in the scene editor and press `F`. The model must have a skeleton.

- **Bone picking** with a keyboard-controlled cursor
- **Move, rotate and scale** bones, with camera, world and local axes
- **Per-bone keyframes** with a two-row timeline: all bones (top) and the selected bone (bottom)
- **Move keys** of a bone backward or forward in time
- **Animation management:** create, rename, duplicate and delete
- **Non-destructive length change:** keys past the end are hidden, and come back when the animation gets longer
- **Undo** (100 steps)
- **Save & exit / Discard:** keep the changes or restore the original animations
- **Command menu** with every editing command and its shortcut

### How to use
(only work on rigged model)
1. Press `F` on a rigged model. or choose rig in the menu in 3d edit
2. Open the menu (`ESC`), go to `animations >` and choose an animation, or create one with `+ new anim`.
3. Move the cursor to a joint and press `ENTER` to select the bone.
4. Go to a frame with `Q` / `E`.
5. Press `G`, `R` or `S`, adjust the bone and press `ENTER`. A key is set for that bone.
6. Repeat on other frames, then press `SPACE` to play.
7. Choose `save & exit` in the menu, and save the scene to keep the changes in a file.

The `pose` entry is a single-frame general pose without a timeline. It cannot be renamed or deleted.

### Rigging shortcuts

The arrow keys (**Z X C F** on the Cardputer Zero) move the camera, `0` / `9` zoom and `F` focuses on the model.

| Key | Action |
|---|---|
| `J` / `L` / `I` / `K` | Move the cursor (`Shift` = faster) |
| `ENTER` | Select the bone under the cursor |
| `G` / `R` / `S` | Move / rotate / scale the bone |
| `Q` / `E` | Previous / next frame (`Shift` = 10, hold to repeat) |
| `V` / `B` | Previous / next key |
| `T` / `Shift` + `T` | Insert key: selected bone / all bones |
| `Y` / `Shift` + `Y` | Delete key: selected bone / all bones in this frame |
| `A` / `D` | Move the bone key back / forward (`Shift` = 10) |
| `7` / `8` | Shorter / longer animation (`Shift` = 30) |
| `SPACE` | Play / stop |
| `N` / `M` | Previous / next animation |
| `BACKSPACE` | Reset the bone to the bind pose |
| `U` | Undo |
| `H` | Show / hide help |
| `ESC` | Open / close the menu |

#### Move / Rotate / Scale (modal)

| Key | Action |
|---|---|
| `J` / `L` / `I` / `K` / `U` / `O` | Change the value |
| `1` / `2` / `3` | Lock to X / Y / Z. Press again for local, a third time to unlock |
| `A` | (Scale) uniform / per axis |
| `ENTER` / `ESC` | Apply / cancel |

#### Menu

| Key | Action |
|---|---|
| Up / Down or `I` / `K` | Select a row |
| `ENTER` | Run the row |
| `ESC` | Back / close |

Frame and key navigation, length, play, help, undo and key moving keep the menu open.

In the `animations >` sub menu: `N` renames, `D` duplicates and `BACKSPACE` deletes the selected animation.

Note: saved files contain baked frames, so after reopening, the keys are rebuilt approximately.


## Materials

- Material library that collects every material in the scene
- Create custom materials with an RGB color editor and quick presets
- Assign any material to any model or to selected faces, and edit or delete custom materials
- A model's original materials are kept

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
`0` / `9` to zoom, `J` / `L` / `I` / `K` to rotate the light and `6` to save.

## Saving

- Saves scenes as standard GLB files with embedded textures
- Models stay separate when you reopen a saved scene
- Name your files, with overwrite confirmation

Built for the Cardputer Zero
