# Spiral notebook: notes for AI agents

One adjustable wire-bound notebook for Blender, with card covers. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Spiral notebook.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Spiral notebook.blend", link=False) as (src, dst):
    dst.objects = ["Spiral notebook"]
notebook = dst.objects[0]
bpy.context.scene.collection.objects.link(notebook)

modifier = notebook.modifiers["Spiral notebook"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Thickness"]).value = 0.02
notebook.update_tag()
```

## What to rely on

- **Origin:** underneath, in the middle. The wire is towards -X.
- **Material slots:** `Cover`, `Pages`, `Wire`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **It doesn't open,** and the holes aren't cut through the pages.

## Change it

The script is `spiral-notebook/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render the wire close up, at all three detail levels.
