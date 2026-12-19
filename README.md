![GitHub last commit](https://img.shields.io/badge/version-0.8.6-blue)

# Nodra

**Procedural 2D/3D generation app with a visual node editor.**

Nodra is a standalone desktop app for creating procedural meshes, terrains, vegetation and textures. Connect generators and modifiers, adjust their parameters, and inspect the result in a live 3D preview. Export your geometry for use in a game engine, renderer, or 3D printing workflow.

[Official website](https://nodra3d.com) | [Documentation](https://nodra3d.com/docs) | [Download](https://github.com/OlegDzhuraev/Nodra.Releases/releases) | [Unity plugin](https://github.com/OlegDzhuraev/nodra)

![Nodra's visual graph editor with connected branch and tube generators and a live 3D tree preview](docs/images/graph-editor.png)

*Procedural vegetation graph with a live 3D preview.*

## What you can create

- **Procedural models:** start with primitives, curves; combine them mesh modifiers, subdivision and boolean operations, etc.
- **Terrains:** build heightfields with noise and landform shapes, apply thermal or hydraulic erosion, and generate height, slope, curvature, and flow masks.
- **Vegetation and scattered geometry:** grow branches and leaves, distribute points along curves or across surfaces, and place instances with controlled rotation and scale.
- **Surface detail and textures:** use procedural textures, vertex colors, UV projection and unwrapping, and per-point fields to control your geometry.

## Example previews

Screenshots of Nodra's Preview window. Click a preview to view the full-size image.

| Procedural geometry (`demo.ndr`) | Tree preview (`tree_branches.ndr`) | Terrain erosion (`terrain_erosion.ndr`) |
| --- | --- | --- |
| [<img src="docs/images/demo.png" width="240" alt="Nodra's Preview window showing a curved tube, distributed instances, and a textured rounded box from demo.ndr">](docs/images/demo.png) | [<img src="docs/images/tree-branches.png" width="240" alt="Nodra's Preview window showing a procedural tree with branches and leaves from tree_branches.ndr">](docs/images/tree-branches.png) | [<img src="docs/images/terrain-erosion.png" width="240" alt="Nodra's Preview window showing eroded mountain terrain with a height-based color gradient from terrain_erosion.ndr">](docs/images/terrain-erosion.png) |

### Heightfield terrain

Generate a heightfield from procedural noise, shape it with thermal and hydraulic erosion, and convert it to a mesh. A height-based vertex color gradient highlights lowlands, slopes, and mountain peaks in the live preview.

![Nodra heightfield workflow connecting noise, thermal and hydraulic erosion, mesh conversion, and vertex coloring, with a live terrain preview](docs/images/heightfield-terrain.png)

*Procedural terrain with thermal and hydraulic erosion and a height-based color gradient.*

## Work visually

Build reusable node graphs to generate procedural geometry, and export mesh results to popular formats (fbx, obj, glb).

Tool using its own `.ndr` format, which is based on json. Saved graphs can be reused as subgraphs. Imported meshes and textures are embedded when saving, so those assets travel with the graph.

For a larger view, open the separate Renderer window from **File > Open Renderer**. It follows changes in the editor and supports shadows, SSAO, bloom, and PNG captures.

## Import and export

| Content | Supported formats |
| --- | --- |
| Mesh import | Wavefront OBJ |
| Mesh export | glTF 2.0, OBJ, binary FBX, binary STL |
| Terrain export | 16-bit PNG or RAW heightmaps, PNG masks, normal maps, RGBA splatmaps |
| Texture export | PNG |
| Editable graphs | `.ndr` |

## Command-line interface

Nodra CLI runs `.ndr` graphs without opening the editor. Use it to evaluate and validate graphs, export meshes and terrain maps, render PNG previews, or process folders in batches. It also provides node listings and evaluation benchmarks, with JSON output available for automation.

```sh
nodra eval demo.ndr --out demo.obj
nodra batch Examples --out-dir output --mesh gltf --render --maps
```

See the [CLI cheatsheet](https://nodra3d.com/cheatsheet.html) for commands and options, or run `nodra --help`.

## Download and run

Download **Nodra** for your platform, or open the [release notes](https://github.com/OlegDzhuraev/Nodra.Releases/releases):

| Platform | Package |
| --- | --- |
| Windows x64 | [Nodra-Setup-0.8.6-win-x64.exe](https://github.com/OlegDzhuraev/Nodra.Releases/releases/download/v0.8.6/Nodra-Setup-0.8.6-win-x64.exe) — run the installer. Or [Nodra-Standalone-0.8.6-win-x64.zip](https://github.com/OlegDzhuraev/Nodra.Releases/releases/download/v0.8.6/Nodra-Standalone-0.8.6-win-x64.zip) — extract the entire archive and run `Nodra.Standalone.exe`. |
| macOS Apple Silicon | [Nodra-Standalone-0.8.6-osx-arm64.dmg](https://github.com/OlegDzhuraev/Nodra.Releases/releases/download/v0.8.6/Nodra-Standalone-0.8.6-osx-arm64.dmg) — open the disk image and copy `Nodra.app` to Applications. |
| Linux x64 | [Nodra-Standalone-0.8.6-linux-x64.tar.gz](https://github.com/OlegDzhuraev/Nodra.Releases/releases/download/v0.8.6/Nodra-Standalone-0.8.6-linux-x64.tar.gz) — extract the archive and run `Nodra.Standalone`. |

Keep the accompanying libraries and resource folders with the executable. See each release's notes for the files included in that release.

## About this repository

This repository distributes releases of the **Nodra standalone app** and **Nodra Core**, the geometry library for integration with game and rendering engines. Core packages are named `Nodra-Core-<version>-<platform>`; choose a standalone app package if you want the visual editor.

Source code is not included in this repository. For the Unity plugin's source code and integration information, visit [OlegDzhuraev/nodra](https://github.com/OlegDzhuraev/nodra).
