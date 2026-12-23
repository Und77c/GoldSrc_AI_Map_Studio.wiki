[简体中文](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%BF%AB%E6%8D%B7%E9%94%AE) · **English** · [Русский](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%D0%A1%D0%BE%D1%87%D0%B5%D1%82%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BA%D0%BB%D0%B0%D0%B2%D0%B8%D1%88) · [Project overview](https://github.com/Und77c/GoldSrc_AI_Map_Studio/blob/main/README.en.md) · [Manual contents](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/User-guide)

# Keyboard shortcuts

Click a map view before using editing shortcuts, especially after typing in a panel. Walking keys are configurable. The table shows factory defaults.

## Files, help and builds

| Keys | Action |
| --- | --- |
| F1 | Open the GAMS Reference Manual |
| Ctrl+F | Focus search in the manual |
| F2 | Configure GAMS on the map page, or return from a tool page |
| Ctrl+N / Ctrl+O / Ctrl+S / Ctrl+Shift+S | New map / Open map / Save current map / Save as. Ctrl+S backs up a changed MAP before replacing it. |
| F4 | Repeat MAP export |
| F9 / Shift+F9 | Open the Run Map dialog / Save build options without compiling |
| Alt+F3 / Break / Ctrl+Shift+P | Toggle compiler messages / Cancel build / Export messages |

## Views and windows

| Keys | Action |
| --- | --- |
| Ctrl+Shift+1–4 | Add the selection to a numbered group. Existing members stay in the group. |
| Ctrl+1–4 / Ctrl+0 | Select and show only that group / restore the previous view. In a map viewport, groups 3 and 4 take priority over the view commands below once assigned. The menu commands remain available. |
| Ctrl+E / Ctrl+3 | Center selection in 2D / 3D |
| Shift+Z / Ctrl+4 / F11 | Maximize or restore view / Equalize four views / Toggle full screen |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous view window. Ctrl+F6 and Ctrl+Shift+F6 also work. |
| Tab / Shift+Tab | Cycle view types forward / backward |
| F6 / F7 / F8 | Toggle objects / textures / display filters |
| [ / ] | Decrease / increase grid step |
| Shift+R / P | Toggle 2D grid lines / world grid on 3D surfaces |
| H / Ctrl+Shift+H / U | Hide selection / Isolate selection / Restore temporarily hidden objects |
| F5 | Walk through the draft. Move with WASD, jump with Space, crouch with Ctrl, use a button with E and return with Esc. |
| During F5 | Tab pauses and opens controls. V toggles flight. R returns to spawn. 1–5 select a slot. K overwrites it and L loads it. |

## Tools

| Keys | Tool |
| --- | --- |
| Shift+S / Shift+G / Shift+C | Select and move / Zoom / Camera |
| Shift+B / Shift+E / Shift+P | Block / Point entity / Path |
| Shift+X / Shift+V | Clip / Vertex edit |
| Shift+A / Shift+T / Shift+D | Face texture / Texture browser / Decal |
| Shift+L / Ctrl+Shift+L / Ctrl+Alt+L | Toggle texture lock for movement and rotation / scaling / vertex movement |

## Selection and objects

| Keys | Action |
| --- | --- |
| Ctrl+Q or Shift+Q / Alt+Enter | Clear selection / Object properties |
| Ctrl+C / Ctrl+X / Ctrl+V | Copy / Cut / Paste to grid. Paste XYZ coordinates or a build error to jump to the corresponding location on the map. |
| Ctrl+D / Ctrl+Shift+V | Duplicate one grid step right / Paste Special |
| Del / Ctrl+Z / Ctrl+Y | Delete / Undo / Redo |
| Ctrl+G / Ctrl+U | Group / Ungroup |
| Ctrl+M / Ctrl+R / Ctrl+Shift+R | Numeric transform / Rotate 90° counterclockwise / Rotate 90° clockwise |
| Ctrl+L / Ctrl+I | Flip horizontally / vertically |
| Ctrl+H / Ctrl+Shift+C | Hollow Room / Carve with selected solids |
| Ctrl+T / Ctrl+W / Ctrl+K | Bind to entity class / Detach to world / Link entities |
| Ctrl+Shift+D | Measure between two points or find the shortest gap between objects. Esc exits. |
| Ctrl+Shift+G | Locate a solid by entity and solid numbers, XYZ coordinates or a build error |
| Enter / Esc | Confirm / discard a block, path or cut |

## Shortcuts that depend on the active view

| Focus | Keys | Action |
| --- | --- | --- |
| MAP in 3D | R, then X, Y or Z | Rotate a selection. Type an angle and press Enter, or press Esc to cancel. |
| Selected spotlight | R, then T | Click the surface to aim at. Move the target entity for a targeted light. |
| BSP in 3D | WASD / E / Q / Shift / Esc | Fly through walls / rise / descend / accelerate / return to orbit |
| Entity graph | Ctrl+click / Ctrl+C / Ctrl+Shift+S | Select several cards / copy the selection / save a set to the entity library |
| MAP after copying from BSP | Ctrl+V / Ctrl+Shift+V | Paste at the original coordinates / preview an offset or rotation |
| Stroke preview | Double-click / Delete / Ctrl+Z / Ctrl+Y | Insert a point on the dashed line / remove a point / undo / redo an adjustment |

See [Editing objects](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Editing-objects) for the difference between copying the selection and copying an entire chain.

---

← [Compiler guide](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Compiler-guide) · [Manual contents](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/User-guide)
