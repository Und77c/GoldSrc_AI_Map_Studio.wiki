[简体中文](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Home) · **English** · [Русский](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE) · [Project overview](https://github.com/Und77c/GoldSrc_AI_Map_Studio/blob/main/README.en.md)

# Getting started with GAMS

A GoldSrc map starts as a MAP file containing geometry and entities. The compiler turns it into a BSP for the game.

**Portable edition.** Extract the release ZIP and run `gams.exe`. Choose Load Map (Ctrl+O) or New Map (Ctrl+N). You can also drop one or more MAP files onto the welcome screen, a viewport, the tab bar or the executable icon. Dropping an open map again selects its tab and keeps your edits. Press F1 for the built-in manual. The sample room below comes with the source tree and the mock compilers come with a test build.

**Recent maps** shows up to 10 maps. Click a row to open the map. Check the folder below the name to tell files apart. New maps appear after their first save. Click × to remove an entry and keep the file on disk. Closing the last map returns you to the welcome screen and refreshes the list.

Already have a compiled map? Press **Ctrl+O** to open a GoldSrc BSP v30 in a read-only 3D tab. See [Editing objects](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Editing-objects) for copying a chain of entities to a MAP and the [Compiler guide](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Compiler-guide) for BSP diagnostics.

To upgrade from Beta 21 or later to Beta 25, open Help → Check for updates. Save your maps before restarting to install the update.

## Manual contents

- [Projects, settings and tools](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Projects-and-tools)
- [Editing objects and inspecting a map](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Editing-objects)
- [Views, walking and window layouts](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Views-and-windows)
- [Textures and assets](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Textures-and-assets)
- [Toolbars](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Toolbars)
- [Compiler guide](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Compiler-guide)
- [Keyboard shortcuts](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Keyboard-shortcuts)

## Find a command

Press **F2 → General → Appearance → Language** on the map page. Choose 简体中文, English, Русский, 日本語 or 한국어. Open pages and the built-in manual switch immediately and keep the current chapter. Text wraps to the window width. Choose **Apply** or **OK** to save, or **Cancel** to return to the last saved language.

Press F1 in GAMS to open the offline manual. Use Ctrl+F to search for a menu item, tool name or shortcut. Click a result or press Enter to jump to the matching paragraph or table row. Clear the search field to hide the results.

When the chapter tabs do not fit, use the chapter list below the search box.

| Menu | Chapter | Common tasks |
| --- | --- | --- |
| File | [Projects and tools](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Projects-and-tools) | Open a map or project, save a copy, repeat an export |
| Edit | [Editing objects](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Editing-objects) | Select, copy, transform, group and undo |
| Map | [Editing objects](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Editing-objects) | Find entities, inspect model load, change map properties |
| View | [Views and windows](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Views-and-windows) · [Textures and assets](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Textures-and-assets) | Center the selection, walk through a draft, load textures and import images |
| Build | [Compiler guide](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Compiler-guide) | Compile, set options, cancel a build or export messages |
| Tools | [Projects and tools](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Projects-and-tools) · [Textures and assets](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Textures-and-assets) | Configure GAMS, inspect builds and browse assets |
| Extensions | [Projects and tools](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Projects-and-tools) | Connect an MCP client |
| Window | [Views and windows](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Views-and-windows) | Arrange views, restore panels and save layouts |
| Help | [Projects and tools](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Projects-and-tools) | Read the manual and view operation counts |

For help with an icon, see [Toolbars](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Toolbars). For keyboard commands, see [Keyboard shortcuts](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Keyboard-shortcuts).

## Try the sample room

1. Launch `Start-GAMS.cmd`. Choose File → Open Project and load [`tests/fixtures/room/project.gams`](https://github.com/Und77c/GoldSrc_AI_Map_Studio/blob/main/tests/fixtures/room/project.gams). The MAP describes the room and the WAD contains its textures.
2. On the map page, press F2. Under Game Configuration → Compilers, open the advanced toolchain settings. Select **Synthetic test compiler** and the folder containing the four mock programs, including `gams_mock_csg.exe`. Confirm the settings.
3. Press F9. In normal mode set CSG, BSP, VIS and LIGHT to Normal, clear **Compile only visible objects** and click **Start Build**. The message panel shows each stage.
4. Open Tools → Build and Inspection → Build History. Select the new entry. A successful build contains `level.bsp`. If a stage failed, open its log and look for the first error.

## Find a build or a report

Use Project Explorer to check source files and Compiler Detection to check installed tools. The Build Workbench can use a file on disk, the current draft or an archived snapshot. In Build History, Ctrl-click two entries to compare them, or double-click one to open its report. Click the map to keep editing, or press F2 in the tool window to close it.

For MCP setup, see [Projects and tools](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Projects-and-tools).
