[简体中文](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E7%A8%8B%E4%B8%8E%E5%B7%A5%E5%85%B7) · **English** · [Русский](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-%D0%B8-%D0%B8%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B) · [Project overview](https://github.com/Und77c/GoldSrc_AI_Map_Studio/blob/main/README.en.md) · [Manual contents](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/User-guide)

# Projects, settings and tools

| Starting point | Command | What opens |
| --- | --- | --- |
| Map source | File → Open Map (Ctrl+O) | The four map views. RMF, JMF and VMF can be imported and saved as a GoldSrc MAP copy. |
| GAMS project | File → Open Project | Choose `project.gams` to load the recorded map and resource paths. Check them in Tools → Project Explorer. |
| Blank map | File → New Map (Ctrl+N) | An untitled map. Use New Project to associate an existing MAP with project files and assets. |

**Save a copy.** File → Save Map As (Ctrl+S) lets you choose a destination. Press F4 to export a numbered copy in the last export directory. On first use you will be asked for a location.

**Compile a map.** Run Map opens the same F9 dialog from File or Build. See the [Compiler guide](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Compiler-guide) for stage and input options.

## Tools

- On the map page, press F2 for Configure GAMS. Change grid, 3D view or game settings. Apply saves the settings and keeps the dialog open. OK saves and closes the dialog.
- Compiler Detection lists the tools found for the selected family and directory. Run the detection after changing a program path.
- Project Explorer shows files. Entity Studio shows map entities and their properties.
- Under Build and Inspection, choose Build Workbench to select inputs, Build Log to watch output, Build History for previous runs, BSP Inspector to read a compiled map, or QA Report to inspect diagnostics.
- Under Assets and Preview, choose Asset Manager or a dedicated model, WAD, sprite or sound browser. See [Textures and assets](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/Textures-and-assets).

Tools open in separate windows alongside the map. Choose the same tool to bring it forward, or press F2 in its window to close it and return to the map.

In Entity Studio, open **Review Changes**. Added, Modified and Deleted describe differences between the draft and the original file. **Field of a new entity** identifies a field on a newly created entity. Closing the table leaves the draft unchanged.

## Extensions and help

Extensions → MCP server lets you start the local service or copy the stdio configuration.

Help → GAMS Reference Manual (F1) reopens the last chapter you read during this session. Operation Statistics lists successful local operations such as creating paths, placing decals and exporting MAP copies.

Choose The303 or TWHL from Help to open the site in your default browser.
