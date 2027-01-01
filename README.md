# Villager Dusk

I build Minecraft Forge mods and developer tools. My main project is **[Villager Dusk Lite](https://github.com/villager-dusk/villager-dusk-lite)**, where I work on Java entity AI, combat and visual effects.

[Upstream PRs](#upstream-open-source-contributions) · [CurseForge projects](https://www.curseforge.com/members/PlayedMinecraftFor114514min/projects) · [Player guides](https://villager-dusk.github.io/) · [Development videos](https://space.bilibili.com/1015730693)

## Open-source projects

| Project | What to explore | License |
| --- | --- | --- |
| [Villager Dusk Lite](https://github.com/villager-dusk/villager-dusk-lite) | [Entity and weapon changes](https://github.com/villager-dusk/villager-dusk-lite/commit/54728f6834602592e5e329b4d8a33587efd0e2ef), bounded arrow trails and [build notes](https://github.com/villager-dusk/villager-dusk-lite/blob/main/CONTRIBUTING.md) | AGPL-3.0-only for the 1.20.1 tree |
| [Dying Light 2 Combat](https://github.com/villager-dusk/dying-light-2-combat) | How the [server tracks melee timing and stamina](https://github.com/villager-dusk/dying-light-2-combat/blob/main/src/main/java/mods/dyinglight2execution/MeleeCombat.java) and how [11 weapon types use six material tiers](https://github.com/villager-dusk/dying-light-2-combat/blob/main/src/main/java/mods/dyinglight2execution/Arsenal.java) | MIT |
| [Hitfeel](https://github.com/villager-dusk/hitfeel) | [Try the browser demo](https://villager-dusk.github.io/hitfeel/) to compare hitstop and camera motion, then export engine samplers. | MIT |
| [PromptBar](https://github.com/villager-dusk/PromptBar) | Windows draft editing, context selection and [release checks](https://github.com/villager-dusk/PromptBar/actions/workflows/windows.yml) | MIT |

## Upstream Open Source Contributions

| Pull request | Contribution |
| --- | --- |
| [libGDX #7911](https://github.com/libgdx/libgdx/pull/7911) | **[Merged into `master`](https://github.com/libgdx/libgdx/commit/57ff8e8013177e3930955761fc7622784736274a)** · Fixed isometric tile culling so visible tiles no longer disappear at the viewport edges when a layer’s tiles have an aspect ratio other than 2:1. |
| [libGDX #7918](https://github.com/libgdx/libgdx/pull/7918) | Apply letter spacing after the first glyph in Hiero’s Java and Native previews. All 60 measured gaps matched the expected spacing after the fix. |
| [JFreeChart #505](https://github.com/jfree/jfreechart/pull/505) | Interpolate horizontal splines along the domain axis so repeated values don’t break the curve. Close two-point fills at the correct baseline. |
| [PlantUML #3197](https://github.com/plantuml/plantuml/pull/3197) | Keep labels that extend beyond short Gantt bars from overlapping notes on earlier rows. Added a Vega SVG regression test. |
| [libGDX #7916](https://github.com/libgdx/libgdx/pull/7916) | Keep partial tiles from sampling neighboring sprites when a texture region is flipped. All 60 OpenGL test cases matched the expected pixels. |
| [algs4 #138](https://github.com/kevin-wayne/algs4/pull/138) | Avoid copying the remaining input after each LZW codeword. In a local 64 KiB test, median compression time fell from 221.56 ms to 34.52 ms with byte-identical output. |
| [PlantUML #3189](https://github.com/plantuml/plantuml/pull/3189) | Exclude pauses and days off when shading rounded Gantt bars. A task at 50% now appears half complete even when a pause splits the bar in two. |
| [SimpleClans #483](https://github.com/RoinujNosde/SimpleClans/pull/483) | Avoid remeasuring Minecraft chat text after each cut or added space. In a local 100-row test, median formatting time fell from 13.13 s to 42.9 ms with identical output. |
| [JCodec #524](https://github.com/jcodec/jcodec/pull/524) | Fix VP8 keyframe prediction and loop filtering. The first decoded frame matched the libvpx reference checksum for all five samples in the issue. |
| [Gaia3D #64](https://github.com/Gaia3D/mago-3d-terrainer/pull/64) | Decode each terrain index buffer once. On a synthetic mesh with 5,000 triangles and 16-bit indices, median read time fell from 74.64 ms to 0.95 ms. |
| [Courant #1490](https://github.com/Courant-Systems/Courant/pull/1490) | Use binary search to fit JavaFX labels. In a local benchmark, median time to truncate a 1,024-character label fell from 18.90 ms to 0.123 ms. |
| [libGDX #7913](https://github.com/libgdx/libgdx/pull/7913) | Generate mipmaps after all six cubemap faces are uploaded. Verified all seven levels of a 64×64 cubemap in OpenGL. |
| [libGDX #7912](https://github.com/libgdx/libgdx/pull/7912) | Hold the first pose of each 3D animation track until it starts, preventing models from shrinking to zero before the first keyframe. |
| [Iris #3587](https://github.com/IrisShaders/Iris/pull/3587) | Read glyph UVs from the vertex format’s texture offset so text tangent calculations use both texture coordinates. |
| [JSVG #198](https://github.com/weisJ/jsvg/pull/198) | Skip zero-width SVG strokes so Java2D doesn’t draw a hairline. Preserve fills and thin strokes. |
| [Iris #3586](https://github.com/IrisShaders/Iris/pull/3586) | Restore European Portuguese in the shader menu by using Minecraft’s `pt_pt` locale key and correcting four labels. |

## Rendering and compatibility

I backported Argon4W’s [Accelerated Rendering](https://github.com/villager-dusk/Unoffical-AcceleratedRendering-Backport) to Forge 1.19.2. The [client mod](https://www.curseforge.com/minecraft/mc-mods/accelerated-rendering-backport) uses GPU vertex processing and integrates with shader and rendering mods. Its project metadata declares MIT. The source tree lacks a standalone license file.

I also maintain public **All Rights Reserved** source snapshots. [Light Trail](https://github.com/villager-dusk/light-trail) spans three Forge versions. The [Bloody Sever II optimization notes](https://github.com/villager-dusk/bloody-sever-ii/blob/main/更新说明-2.3.0.md) explain how pose matrices and cut geometry are reused in Java.

## Where players find the projects

The [CurseForge catalog](https://www.curseforge.com/members/PlayedMinecraftFor114514min/projects) displayed **21 projects and 70.1K downloads** on December 23, 2026. It includes both open-source and restricted releases.

- [Villager Dusk Lite](https://www.curseforge.com/minecraft/mc-mods/villager-dusk-lite) · **7.2K** across versions, including the [separately licensed 1.19.2 line](https://www.curseforge.com/minecraft/mc-mods/villager-dusk-lite/license).
- [Lite modpack](https://www.curseforge.com/minecraft/modpacks/villager-dusk-lite-modpack) · **5.2K** for a separate bundle.
- [Bilibili](https://space.bilibili.com/1015730693) · approximately **48K followers** across the channel. Browse the [dated development timeline](https://github.com/villager-dusk/villager-dusk-lite/blob/main/docs/maintenance-history.md) for releases and demonstrations.

The two download figures are included in the catalog total. They count downloads across files and versions, without identifying unique players or installations of a particular source revision.
