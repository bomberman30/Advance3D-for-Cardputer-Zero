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

## Mesh editor

A Blender-style editor for the geometry itself (vertices, edges and faces), fully keyboard-controlled.

- **Three selection modes:** vertex, edge and face
- **Cursor picking** with a crosshair moved by the keyboard, with hover highlight
- **Single select, add to selection (Shift) and loop select (Alt)**
- **Solid and wire (X-ray) view.** In solid mode you cannot pick what is hidden behind the mesh
- **Transform tools:** move, rotate and scale, with view or world axes and axis lock (world / local)
- **Proportional editing** with smooth falloff and an adjustable radius
- **Modeling tools:** extrude, inset, bevel, loop cut, dissolve / delete, collapse
- **Subdivision surface** (Catmull-Clark), levels 1 to 3
- **Live preview** for bevel, inset, loop cut and subsurf: change the values, then apply or cancel
- **Undo / redo** (12 steps), including topology changes
- **Done / Discard:** keep the changes or restore the original model
- **Right-hand menu** with every tool and setting, for when you forget a shortcut
- Triangles are merged into quads for editing, and vertices with the same position (UV seams, hard edges) are welded, so moving a vertex never tears the mesh
- UVs and vertex colors are kept. Normals are recalculated while you edit (smooth under 60 degrees, hard edges stay hard)
- Limit: 40,000 triangles per model (memory limit of the Cardputer)

### Mesh editor shortcuts

On the Cardputer Zero the arrow keys are the physical keys **Z X C F**, so the editor does not use them for anything else.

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
| `E` | Rotate |
| `S` | Scale |
| `V` | Extrude (edge or face mode), then move |
| `4` | Inset (face mode) |
| `B` | Bevel |
| `U` | Loop cut (edge mode) |
| `H` | Collapse (merge) |
| `BACKSPACE` | Dissolve / delete |
| `P` | Proportional editing on / off |
| `N` / `M` | Proportional radius smaller / bigger (hold) |
| `CTRL + Z` | Undo |
| `Y` | Redo |
| `D` | Done (keep changes) |
| `Q` | Discard (restore the original model) |
| `ESC` | Open the right-hand menu |

Notes:

- Loop select stops at triangles. An edge loop also stops at a vertex that does not have exactly 4 edges (for example a cube corner). Add a loop cut (`U`) or subsurf first to test it.
- `O` on faces **deletes** them, on edges or vertices it **dissolves** them (merges the faces around them).
- Collapse: edge mode merges both ends of every selected edge, vertex mode merges all selected vertices into one, face mode turns each selected face into a point.

#### Move / Rotate / Scale (modal)

Used after `G`, `E`, `S`, and after `V` (extrude).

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
- **Tools:** bevel width, bevel segments, bevel, inset, loop cut count, loop cut, collapse, extrude, dissolve / delete
- **Modifiers:** subsurf level, subsurf (apply)
- **Operations:** done, discard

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
