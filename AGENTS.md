# Strap adjuster: notes for AI agents

An adjustable plastic slide buckle for webbing straps, for Blender. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Strap adjuster.blend", link=False) as (src, dst):
    dst.objects = ["Strap adjuster"]
piece = dst.objects[0]
bpy.context.scene.collection.objects.link(piece)

modifier = piece.modifiers["Strap adjuster"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Strap width"]).value = 0.038
piece.update_tag()
```

## What to rely on

- **Origin:** the middle. The strap runs along X.
- **Material slot:** `Plastic`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- **Faces:** about 8,100 at Hero, 2,400 at Standard and 50 at Background.
- Units are metres.

## Change it

The script is `strap-adjuster/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Look at it close up, with a strap through it.
