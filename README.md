![GitHub last commit](https://img.shields.io/badge/version-0.8.6-blue)

# Nodra

**Procedural 2D/3D generation app with a visual node editor.**

Nodra is a standalone desktop app for creating procedural models, terrains, materials, textures and texture flipbooks in one node-based workspace. Connect generators, modifiers and texture nodes, tune their parameters, keyframe graph fields on the Timeline, and inspect the result in a live preview. Export your work for a game engine, renderer, or 3D printing workflow.

[Official website](https://nodra3d.com) | [Documentation](https://nodra3d.com/docs) | [Download](https://github.com/OlegDzhuraev/Nodra.Releases/releases) | [Unity plugin](https://github.com/OlegDzhuraev/Nodra.Unity)

![Nodra's visual graph editor with connected branch and tube generators and a live 3D tree preview](docs/images/graph-editor.png)

*Procedural vegetation graph with a live 3D preview.*

## What you can create

- **Procedural models:** start with primitives and curves, then shape them with mesh modifiers, subdivision, boolean operations, decimation and instancing.
- **Terrains:** build heightfields from noise and landform shapes, apply thermal or hydraulic erosion, and generate height, slope, curvature, flow and occlusion masks for tiled export.
- **Vegetation and scattered geometry:** grow branches and leaves, distribute points along curves or across surfaces, and place instances with controlled rotation and scale.
- **Procedural textures:** build 2D texture graphs with seamless noise, Voronoi, gradients, Tile Sampler stamps, blur, bloom and relief nodes; bake them to 8-bit or 16-bit PNG, or 32-bit float TIFF.
- **PBR materials:** bake Base Color, Roughness, Metalness, Normal, Emission and alpha-cutout maps with Sample Material, assign them with Materialize, and preview them on any geometry.
- **Texture flipbooks:** keyframe graph fields on the Timeline and bake a texture graph across a frame range into a flipbook sprite sheet as a PNG atlas or PNG sequence with JSON metadata, or as GIF and lossless WebP.
- **Reusable graphs:** save subgraphs and custom functions, publish Graph Parameters, and vary results with a Global Seed.

## Example previews

Screenshots of Nodra's Preview window. Click a preview to view the full-size image.

| Procedural geometry (`demo.ndr`) | Tree preview (`tree_branches.ndr`) | Terrain erosion (`terrain_erosion.ndr`) |
| --- | --- | --- |
| [<img src="docs/images/demo.png" width="240" alt="Nodra's Preview window showing a curved tube, distributed instances, and a textured rounded box from demo.ndr">](docs/images/demo.png) | [<img src="docs/images/tree-branches.png" width="240" alt="Nodra's Preview window showing a procedural tree with branches and leaves from tree_branches.ndr">](docs/images/tree-branches.png) | [<img src="docs/images/terrain-erosion.png" width="240" alt="Nodra's Preview window showing eroded mountain terrain with a height-based color gradient from terrain_erosion.ndr">](docs/images/terrain-erosion.png) |

### Heightfield terrain

Generate a heightfield from procedural noise, shape it with thermal and hydraulic erosion, and convert it to a mesh. A height-based vertex color gradient highlights lowlands, slopes, and mountain peaks in the live preview.

![Nodra heightfield workflow connecting noise, thermal and hydraulic erosion, mesh conversion, and vertex coloring, with a live terrain preview](docs/images/heightfield-terrain.png)

*Procedural terrain with thermal and hydraulic erosion and a height-based color gradient.*

## Examples

The [`Examples`](Examples) folder in this repository contains 21 ready-to-open graphs, including procedural trees, eroded terrain, LOD and decimation, instancing, tileable noise, texture relief, Tile Sampler bricks, PBR materials, mesh-to-curve and keyframed examples.

## How to use basics

Build reusable node graphs in the editor's **Mesh**, **Terrain**, **Texture** or **All** mode; the mode filters the Add Node menu, while one graph can still mix nodes from several domains.

Nodra uses its own `.ndr` format, a JSON-based graph file. Imported meshes and images are embedded when saving, so those assets travel with the graph. Saved graphs can be reused as subgraphs or custom functions.

The Preview panel follows the selected output. For a larger view, open the separate Renderer window from **File > Open Renderer** (`Shift+R`); it follows changes in the editor and supports shadows, SSAO, Bloom and PNG captures. 

**Other quick remarks:**
- **File > Bridge to Blender** opens the evaluated Geometry Output in Blender.
- **File > Export** writes meshes, terrain maps, images and flipbook sprite sheets. 
- Graph Parameters publish chosen fields for quick tweaking.
- **Window > Timeline** drives keyframes and playback.

## Import and export

| Content | Supported formats |
| --- | --- |
| Mesh import | Wavefront OBJ, binary FBX, glTF / GLB |
| Image import | PNG, JPEG, BMP, TGA, PSD, GIF, HDR (Texture node); 8/16-bit PNG or RAW16 heightmaps |
| Mesh export | glTF 2.0 (`.gltf`), OBJ, binary FBX, binary STL |
| Terrain export | 16-bit PNG or RAW heightmaps, PNG masks, normal maps, RGBA splatmaps; tiled export from the CLI |
| Texture export | 8-bit PNG, 16-bit PNG, 32-bit float TIFF |
| Flipbook export | PNG atlas or PNG sequence with JSON metadata, GIF, lossless WebP |
| Editable graphs | `.ndr` |

FBX import reads binary FBX geometry only (no ASCII, materials, textures, skinning or animation). PNG outputs clamp values to 0..1 and report clipped samples; 32-bit float TIFF preserves values outside that range.

## Command-line interface

Every desktop download bundles `nodra` in its `cli/` folder, and standalone CLI archives are attached to each release. `nodra` works with `.ndr` graphs headlessly: inspect, edit, validate and evaluate them; export meshes, terrain maps, images and flipbooks; render preview PNGs; compare results; check textures for seams; and drive a running editor. Every command supports `--json`, and the bundled `nodra-graph`, `nodra-textures`, `nodra-terrain` and `nodra-ui` skills let AI agents build graphs from the live node catalog.

```sh
nodra eval demo.ndr --out demo.obj
nodra preview demo.ndr --out demo.png --yaw 35 --pitch 25
nodra export-images tile_sampler.ndr --out-dir maps
nodra check-seamless tile_sampler.ndr --all-outputs --size 1024
nodra flipbook animation_noise.ndr --node image --out noise_sheet.png --grid 8x6 --metadata
nodra batch Examples --out-dir output --mesh gltf --render --maps
nodra editor list --json
```

See the [CLI cheatsheet](https://nodra3d.com/cheatsheet.html) for commands and options, or run `nodra --help`.

## Download and run

Download **Nodra** for your platform, or open the [release notes](https://github.com/OlegDzhuraev/Nodra.Releases/releases):

| Platform | Package |
| --- | --- |
| Windows x64 | [Nodra-Setup-0.8.6-win-x64.exe](https://github.com/OlegDzhuraev/Nodra.Releases/releases/download/v0.8.6/Nodra-Setup-0.8.6-win-x64.exe) — run the installer. Or [Nodra-Standalone-0.8.6-win-x64.zip](https://github.com/OlegDzhuraev/Nodra.Releases/releases/download/v0.8.6/Nodra-Standalone-0.8.6-win-x64.zip) — extract the entire archive and run `Nodra.Standalone.exe`. |
| macOS Apple Silicon | [Nodra-Standalone-0.8.6-osx-arm64.dmg](https://github.com/OlegDzhuraev/Nodra.Releases/releases/download/v0.8.6/Nodra-Standalone-0.8.6-osx-arm64.dmg) — open the disk image and copy `Nodra.app` to Applications. |
| Linux x64 | [Nodra-Standalone-0.8.6-linux-x64.tar.gz](https://github.com/OlegDzhuraev/Nodra.Releases/releases/download/v0.8.6/Nodra-Standalone-0.8.6-linux-x64.tar.gz) — extract the archive and run `Nodra.Standalone`. |

- The Windows installer installs Nodra per-user, adds a Start menu shortcut, registers `.ndr` graphs and can add `nodra` to `PATH`.
- Standalone archives run directly; keep the accompanying libraries and resource folders with the executable.
- Separate `Nodra-Cli-<version>-<platform>` and `Nodra-Core-<version>-<platform>` packages are attached to every release.

## About this repository

This repository distributes releases of the **Nodra standalone app**, the **Nodra CLI** and **Nodra Core**, the native library behind the Unity integration. Packages are named `Nodra-Standalone-<version>-<platform>`, `Nodra-Cli-<version>-<platform>` and `Nodra-Core-<version>-<platform>`; choose a standalone package if you want the visual editor.

Source code is not included in this repository. For the Unity plugin's source code and integration information, visit [OlegDzhuraev/Nodra.Unity](https://github.com/OlegDzhuraev/Nodra.Unity).
