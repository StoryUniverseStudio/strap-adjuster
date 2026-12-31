# Strap adjuster

An adjustable plastic slide buckle for webbing straps, for Blender.

![Three plastic slide buckles of different sizes](images/preview.jpg)

- **The usual ladder shape,** with two slots, a rounded frame and grip ridges
- **Fits any webbing:** set the width of the strap
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Strap adjuster.blend`, or append the **Strap adjuster** object to your scene. Select it and change the settings in its **Strap adjuster** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder material: **Plastic** goes with [Plastic](https://github.com/StoryUniverseStudio/plastic).

It lies flat, with its origin in the middle and the strap running along X. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Strap width | The webbing it takes |
| Length | Along the strap |
| Thickness | Of the frame |
| Bar | The width of each crossbar |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed places, for materials that show wear |
| Plastic | The material |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "strap-adjuster-25:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Strap adjuster 25 | 31 × 34 × 6 mm | For 25 mm webbing |
| Strap adjuster 38 | 38 × 47 × 6 mm | For 38 mm webbing |

## Where the design comes from

All the sizes are estimates, from general knowledge of school bags.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** at Background, flat faces now look flat, instead of catching the light as if they were curved. Hero and Standard are the same as before
- **1.0.0:** first version
