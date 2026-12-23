[简体中文](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91) · **English** · [Русский](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%D0%A0%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%BE%D0%B2) · [Project overview](https://github.com/Und77c/GoldSrc_AI_Map_Studio/blob/main/README.en.md) · [Manual contents](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/User-guide)

# Editing objects and inspecting a map

<details>
<summary>Jump to a section</summary>

- [Check spawns and teleport destinations](#check-spawns-and-teleport-destinations)
- [Measure distance](#measure-distance)
- [Choose a skybox](#choose-a-skybox)
- [Choose a sound in Object Properties](#choose-a-sound-in-object-properties)
- [Select, move and copy](#select-move-and-copy)
- [Draw a freehand brush](#draw-a-freehand-brush)
- [Edit entity properties](#edit-entity-properties)
- [Create geometry and entities](#create-geometry-and-entities)
- [Inspect a map](#inspect-a-map)
- [Save and reuse shapes](#save-and-reuse-shapes)
- [Visibility groups, paths and reference images](#visibility-groups-paths-and-reference-images)
- [Join two groups of brushes](#join-two-groups-of-brushes)
- [Copy or save linked MAP entities](#copy-or-save-linked-map-entities)
- [Check definitions and copy from a BSP](#check-definitions-and-copy-from-a-bsp)
- [Timers and sound](#timers-and-sound)
- [Move a group or extend a stroke](#move-a-group-or-extend-a-stroke)
- [Shape terrain in the object library](#shape-terrain-in-the-object-library)

</details>

## Check spawns and teleport destinations

Open **Map → Spawn and teleport checks** to inspect the current draft. Select **Issues only** and double-click a row to locate the entity, or choose **Go to blocking brush**. Check the trigger’s `target` against the destination’s `targetname` if the link is missing or ambiguous. F9 also warns about overlaps. The check uses a standing 32 × 32 × 72 player against static geometry. Relative teleports, moving doors, other players and plugins need in-game verification.

## Measure distance

Choose Map → Measure distance (Ctrl+Shift+D). Click corners or edges to pin both ends of the cyan line, even on one brush. Click inside two objects or Ctrl-select both before measuring to find the shortest gap. Touching or overlapping objects give 0. Click a corner and then inside another object for the shortest distance from that corner. The axis offsets use the same endpoints. Dashed boxes in 2D show point entity bounds based on FGD size, model bounds or the 10-unit marker. Click empty space to clear. Esc exits.

## Choose a skybox

The middle row runs L, B, R, F with U above R and D below it. Hover over a face to see its filename. Reset clears the filter and restores the selection you saw when you opened the browser.

In Map Properties, click **Browse skyboxes…** beside `skyname`. Search by name and check the six previews. Fix missing or unreadable files in one `gfx/env` directory and refresh the list. When all six faces are usable, click **Use skybox** and confirm Map Properties. Only the base name is stored.

## Choose a sound in Object Properties

Open the properties of `ambient_generic`. Under **Class info**, choose **Sound Browser**. For other entities, select a field of type `sound` first. Click a WAV and press **Play**. For a loop, choose **Loop from start** and **Save looped copy…**. The new copy becomes the selection.

Click **Use this sound**. For `sound/ambience/wind.wav`, the field receives `ambience/wind.wav`. **OK** applies the change. Canceling leaves any saved copy on disk. Selecting a file leaves the flags unchanged. For loops, check flag 32 in [Textures and assets](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Textures-and-assets).

## Select, move and copy

Click a map view and press Shift+S for the selection tool. Click an object to select it. Ctrl-click to select several solids. Drag inside the selection to move it. In a 2D view, drag a white edge handle to resize along one axis or a corner handle to resize along two. Alt+Enter opens Object Properties. Ctrl+Q clears the selection.

| Task | How |
| --- | --- |
| Copy or cut and place | Press Ctrl+C or Ctrl+X, then Ctrl+V. Move the preview to the target grid position and click. Esc cancels placement. |
| Make several copies | Ctrl+D duplicates one grid step to the right. Ctrl+Shift+V previews each copy. Offset and rotation use one decimal place. The offset arrows change the value by 1 regardless of grid size. Dashed blue lines show the original and yellow lines show the copies. Drag the 3D preview or choose XY, XZ or YZ. Click Paste to apply. Ctrl+Z undoes the batch. |
| Transform | In 2D, click a selected solid again and drag a corner dot to rotate in 1° steps. Dimensions and coordinates display rounded values. Ctrl+M opens numeric movement, rotation and scaling. Ctrl+R rotates counterclockwise by 90°. Ctrl+Shift+R rotates clockwise. |
| Group | Select several solids and press Ctrl+G. Selecting one now selects the group. Ctrl+U ungroups it. |
| Hollow or carve | Select the outside shape and press Ctrl+H to specify wall thickness. To cut an opening, overlap the wall with a cutter, select only the cutter and press Ctrl+Shift+C. |
| Delete and undo | Del removes selected objects. Ctrl+Z undoes the last change. Redo reapplies it. |

### Rotate in 3D and aim a spotlight

Select a brush or a point entity with an orientation and press **R**. Click a ring to select a world axis, drag to preview and release to apply. For an exact angle, press **R**, then **Z**, type `-22.5` and press **Enter**. Brushes rotate about the selection center. Each point entity rotates about its own origin. Esc cancels and Ctrl+Z undoes the rotation. Rounding the dimensions on screen leaves the stored coordinates intact.

Select a `light_spot` and press **R**, then **T**. Click the wall or floor where you want the beam to land. If the light already has a `target`, move that entity to redirect the beam.

## Draw a freehand brush

Choose the block tool, then **Primitives → Object → Freehand**. Hold the left mouse button and draw in a 2D view. The cyan stroke traces the path and a yellow outline shows its width and thickness. An open stroke makes a wall. Bring the pointer within 10 screen pixels of the start to close the outline. Choose the fill mode for a solid footprint or the wall mode for an open center. Adjust thickness and line width before pressing Enter. Esc discards the preview and Ctrl+Z undoes the whole stroke.

## Edit entity properties

Select an entity, press **Alt+Enter** and open **Flags**. The first 24 flags run down three columns of eight. Hover over a box to see its numeric value. Higher flags defined by the game or set in the map appear below. In smart mode, select an option for Render FX or Render Mode directly in its row. Turn smart mode off to edit the raw value. OK applies the changes and Cancel discards them.

Binding several brushes to one entity with **Ctrl+T** groups them automatically. Click any member to select the group.

### Create a point entity from a template

Open the point entity template dialog. Choose a template or class, then hover over the FGD filename below the list to see its path. A custom template uses its `classname` to find the definition. Check the fields to be written, enter the position, `targetname` and `target` as needed, then click **Create**.

To trace a field, click its name or value in Object Properties. If `game.fgd` includes `lights.fgd` and the latter declares `light`, the editor shows `lights.fgd`. Inherited properties can come from another file. A missing definition for a custom field such as `_tb_type` is possible.

## Create geometry and entities

Press Shift+B and choose a solid shape in New Object. Drag the outline in a 2D view. After releasing, set the thickness or drag the handles, then press Enter to create it or Esc to discard it. For a sloping cut, select a solid, press Shift+X, drag the cut line, choose a side and press Enter.

Press Shift+E, choose a point entity class and click the grid to place a light or another point entity. To turn a solid into a door or wall entity, choose a brush entity class and press Ctrl+T. Ctrl+W returns its geometry to the world. To link a button to a door, select the trigger first, add the target to the selection and press Ctrl+K.

## Inspect a map

Map → Entity Report filters by property and value. Select a result and use Go To or Properties. Model Rendering Load estimates the work needed to draw models. Measure frame rate separately. Map Properties opens the map-wide `worldspawn` fields, including the sky name. For one door or light, select it and open Object Properties.

Double-click a build error in Messages, or paste a log line or XYZ coordinates into a map view with Ctrl+V. Ctrl+Shift+G also accepts entity and solid numbers, both starting at zero. For coordinates alone, use the red cross in the four views and choose a candidate solid. If an older log refers to different geometry, open that build’s MAP snapshot.

After isolating a solid, edit it with the selection tool or press Delete. Ctrl+Z undoes the change. Restore the previous view to leave isolation. For invalid geometry that cannot be drawn, list the undrawable solids to see their MAP line numbers and source text.

## Save and reuse shapes

Select brushes and open **Object library → Save current selection…**. Give the shape a name and category. To reuse it, select it in the library, choose **Place shape** and click a 2D grid. Esc cancels placement and Ctrl+Z undoes the whole shape. **New variation** changes the top heights of supported terrain while preserving its footprint. Personal shapes are stored locally in `shape-library`. The destination map needs the WADs for their textures.

## Visibility groups, paths and reference images

- Drag a box in a 2D view and press **Ctrl+Shift+1** to add brushes and point entities to Group 1. Press **Ctrl+1** to select and show only that group, then **Ctrl+0** to restore the previous view. Slots 2–4 work the same way.
- Under **Edit → Custom visibility groups**, open **Manage groups and selection…** to assign one object to several groups. Hiding any one of them hides the object, including for builds limited to visible objects.
- Select a `path_corner` and choose **Edit → Whole path** to duplicate, reverse, split or join paths. Split breaks the link after the selected node. Join connects the end to the start of another open path.
- In **Edit → 2D reference images**, load a PNG or BMP, place its upper left corner and set the map units per pixel. At 2 units per pixel, a 500-pixel image spans 1000 units. Saving a MAP copy preserves the image and group memberships.

Choose Top (XY), Side (XZ) or Front (YZ) for each image. The saved copy includes the image, so you can reopen the map without the original PNG or BMP. Ctrl+Z undoes the change.

## Join two groups of brushes

Select the group to reshape, then Ctrl-click the group that should stay fixed. Choose **Current selection → Vertex snap**. If several edges are available, select one to preview the dashed yellow edge moving to the solid cyan edge. Click **Apply Docking**. Ctrl+Z undoes the operation. **Flip Objects** mirrors the selection along an axis. For rotation use Ctrl+R (counterclockwise) or Ctrl+Shift+R (clockwise).

## Copy or save linked MAP entities

With the Select tool, right-click an entity in a 2D or 3D MAP view. Choose **Copy entire chain**, press Ctrl+V in the destination MAP and click the grid to place the group. Copies get new names and keep their internal links. Choose **Save to entity library…** to save the selection or expand it to the entire chain. Check the preview and enter a name.

### Inspect and save a set in the entity library

1. Open **Entity library** next to the object library. If an isolated entity is missing from the overview, turn off the filter for linked entities. Click a card. Green marks the current entity, blue shows inputs, orange shows outputs and pink marks two-way links. Highlight the whole chain to see indirect links in purple. Highlighting leaves the selection unchanged.
2. Use the wheel to zoom, Shift+wheel to pan horizontally or middle-drag to pan freely. In the library copy, double-click a card to edit fields. Drag from a gold dot to a blue dot to connect entities. Check external and missing targets.
3. Drag a box from empty space to select cards. Press **Ctrl+Shift+S** in the graph. Save the selection alone, add its immediate neighbors, or include the whole chain in both directions. For a button connected to a door through a relay, the whole chain includes all three.
4. Check the list and 3D preview. Give the set a unique name. In **My sets**, choose the set and confirm placement in a 2D view. Internal names adapt to conflicts. Check external targets and supply the textures, models and sprites separately.

Save a modified library copy under a new name before closing. Closing discards unsaved edits to the copy. Deleting a saved set permanently removes it from the library. Entities already placed in a map stay there.

## Check definitions and copy from a BSP

Right-click an entity or its name in the 3D view, or a row in the report, and choose **Entity Graph…**. The entity you clicked appears in the center, with inputs on the left and outputs on the right. Other selected entities stay selected. If the entity has no links, use the toolbar to open the overview.

Right-click an entity or its name in the 3D view, or a row in the report, and choose **Entity Properties…**. The report expands and keeps the rest of your selection. Click a field to read or copy its full value below the table. Double-click a reference to inspect the linked entity. You can inspect worldspawn in the report. The BSP stays read-only.

Select classname or a property to see the FGD that declares it, including inherited fields from an @include. The first matching definition wins. Hover over its filename for the full path. A custom key can have no definition.

Open the receiving MAP, then use Ctrl+O to open a GoldSrc BSP v30 in a read-only tab. F11 switches full screen. A still view without animation can show 0 FPS. Select linked entities together and press Ctrl+C. Return to the MAP and use Ctrl+V for the original coordinates or Ctrl+Shift+V for an offset. Ctrl+Z undoes the group. Point entities need a valid origin. Recovered brushes may lose splits and textures. Check names, links and assets before saving.

Right-click an entity in the BSP viewport or entity report and choose **Copy entire chain to MAP**. This includes upstream and downstream entities, even when filtered out of the report. Ctrl+click to select multiple chains, then right-click a selected entity. Shared entities are copied once. Switch to the MAP and press Ctrl+V to paste at the original coordinates. Ctrl+C still copies only the selection.

In the BSP view or entity report, right-click an entity and choose **Save to entity library…**. Right-click a member of a multi-selection to keep the group. You can save the whole chain without opening the graph. Right-drag to turn. Set **Display options → Flight speed** for WASD and Q/E. The range is 16 to 4096 map units per second, with a default of 320. Hold Shift for 3.75 times the selected speed.

To save a reusable set directly from the BSP graph, select one or more cards and press Ctrl+Shift+S. Choose **All connected entities** to include the entire chain in both directions. Check the list and preview, enter a name and save. Open **My sets** in the MAP entity library to place it. Saving leaves the BSP and clipboard unchanged.

Select an entity to see its direct links through walls. Blue arrows come from upstream entities, gold arrows lead downstream, and green arrows go both ways. Click a name or center square to follow a link. Open the entity graph on the BSP toolbar. Ctrl+click cards and press Ctrl+C to copy the selection, or copy the entire chain to include indirect links. If any entity cannot be recovered safely, the clipboard stays unchanged.

### Find an entity or a missing texture in a BSP

- In the entity report, filter by class or by a key and value on the same property. To find senders targeting `lamp`, enter `target` and `lamp` with partial matching off. Double-click a row, entity or label to move the camera there. Double-click `worldspawn` in the report for the full map. An estimated trigger outline is only a location hint.
- In Display options, the default label distance is 512 map units. Set 0 for unlimited distance. Ordinary labels disappear behind walls. Linked entities can still be followed by their center squares. In the graph, search by name, class or number, press Enter and double-click the card to locate the entity in 3D.
- Open the texture browser to check each texture's dimensions and source. Use **Load WAD…** to select one or more WAD3 files. Both the name and dimensions must match. The preview can replace an external texture for this session. Embedded textures stay intact. Reopen the BSP after changing game resource paths.

### When copying fails

A BSP stores compiled geometry. GAMS can recover some doors and triggers, using `NULL` or `AAATRIGGER` for faces without material data. World geometry, map settings, brushes requiring pivot reconstruction and unverified shapes cannot be copied. Remove the reported entity and retry. A failed copy leaves the **previous** clipboard contents in place.

BSP copies retain original names and references. External files and unselected targets stay behind. After pasting, check for name collisions and missing links, then save a MAP copy before compiling.

## Timers and sound

The full KZ timer uses 245 entities. Export the default assets and load gams_kz.wad for the buttons. SPR mode also needs sprites/gams/0.spr through 9.spr. Keep the same prefix for separate parts. The default inputs are kz_start, kz_stop and kz_reset. For env_sound, the circle and sphere show the effect range. Check that radius is positive.

Choose texture or SPR digits, then export the defaults to a `GAMS-KZ` folder. For custom digits, use a single `#` in `NUM_#` or `sprites/clock/n#.spr` for 0 through 9. Click the 2D grid to place the set. Keep the control points behind the display inside the room. The buttons run from start to stop to reset. You can move the red stop button to the finish. Check the actual prefix if GAMS adds a number to avoid a name conflict.

For a healing pad, put the trigger on the floor and leave space above the invisible door. A positive healing amount becomes a negative `dmg`. Supply `AAATRIGGER` and check the effect with the intended game and server settings.

For `ambient_generic`, zoom out to see the green circle in 2D or inspect the sphere in 3D. At full volume the small, medium and large radii are approximately 800, 1,250 and 2,000 map units. The default preview uses medium. A sound set to play everywhere has no distance boundary. These ranges estimate reach only. See [Textures and assets](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Textures-and-assets) for looping.

## Move a group or extend a stroke

Select only the moving objects. In vertex alignment, pick the blue source circle, preview the green target square and check the X, Y and Z displacement before clicking. Esc cancels. To extend brushes from one entity, draw an open stroke outward from a vertical end face in the top view. Double-click the dashed line to insert points. Enter confirms after validation. Moving a point cancels a pending confirmation. Long strokes split at 2,048 brushes per section. Ctrl+Z undoes the entire stroke.

If the dashed stroke turns red, move the first point onto the end face, pull the second outside the selection or widen a tight bend. Delete removes the active point if at least two remain. While previewing, Ctrl+Z and Ctrl+Y undo and redo point edits. Esc discards the preview. If any section fails validation, the draft stays unchanged.

## Shape terrain in the object library

Select the brushes of one continuous section and save the selection. The category determines where to find it. The terrain type determines which controls appear. Check automatic detection before saving. Choosing a tunnel type preserves the original brush structure, so start with an open passage. Tick a library entry to add it to the object menu. Clearing the tick keeps the saved shape.

Choose the X or Y axis along the route. Scale length, width and height from 25% to 400%. For a right-hand ramp, try a 90° turn, radius 256, width 128 and slope 12°. A negative slope descends. Turns range from 15° to 180° and slopes from −35° to 35°. Keep the width within the radius.

### Try an S bend

Start with a road 512 units long and 128 wide, split into 12 sections. Choose the S preset. Select points 2 and 4 in turn. The five controls leave the ends fixed.

| Shape | Point 2 | Point 4 | Limits |
| --- | --- | --- | --- |
| Road | Offset −64, width 125%, height +48 | +64, 75%, −36 | Offset and height ±128, width 50–150% |
| Riverbed | Offset −96, width 125%, depth 150% | +96, 75%, 50% | Offset ±256, width 50–150%, depth 25–200% |
| Tunnel or cave | Offset −32, width 125%, floor +12 | +24, 75%, −8 | Offset ±48, width 75/100/125/150%, floor ±16 |

Increasing depth lowers the riverbed while the banks stay put. At the default height of 96, depths of 100%, 150% and 50% give 72, 108 and 36 units. Add water separately. If a road bend is too tight, reduce the offset or width.

### Join sections and refine the surface

For unscaled presets in the original orientation, measure center to center in the top view. Repeat an arched tunnel every 320 units along Y, a cave every 384 along Y, a curved riverbed every 768 along X or a straight riverbed every 256 along X. To join a straight riverbed to the right of a curved one, move its center 512 units right at the same Y. Check the openings and replace the GRID placeholder textures.

Adjust the white points last. Changing dimensions, axis or route controls rebuilds the shape and clears local edits. On flat-bottom terrain with triangular tops, click a white point and raise or lower it. The step defaults to 8 and ranges from 1 to 64. Leave the end points alone to keep adjoining sections aligned. Place the result on a 2D grid and save the placed copy under a new name to reuse it.

---

← [Projects, settings and tools](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Projects-and-tools) · [Manual contents](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/User-guide) · [Views, walking and window layouts](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Views-and-windows) →
