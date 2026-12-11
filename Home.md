<div align="left">

<img width="128" height="128" alt="DivisionEngineLogoR" src="https://github.com/user-attachments/assets/4495b5e3-012d-42e4-8e04-1eecbf22ee1d" />

# Division Engine

</div>

Division Engine is an SDF-based game engine written in C#. Worlds are signed distance
fields instead of triangle meshes, shaders are C# structs translated to HLSL at runtime,
and the whole runtime is a data-oriented ECS. This wiki documents the editor, the
rendering and world-building systems, and the extension APIs.

## Start here

- [Editor Overview](Editor-Overview) - windows, menus, play mode, camera, gizmos and shortcuts.
- [Projects and Assets](Projects-and-Assets) - project layout, asset types, importing and the asset pipeline.
- [ECS and Components](ECS-and-Components) - how scenes are built and how systems run.
- [Division CLI](Division-CLI) - headless renders, benchmarks and regression suites.

## Editor

- [Geometry Editor](Geometry-Editor) - the geometry-nodes workspace for building SDF shapes and `.dsdf` models.
- [Node Editor](Node-Editor) - the shared node-graph window and its example graph.
- [Dockable Editor Windows](Dockable-Editor-Windows) - tabs, splits, floating windows and layout persistence.
- [Editor Layouts](Editor-Layouts) - built-in presets, custom layouts and locked Properties windows.
- [Editor Styles](Editor-Styles) - the Avalonia style sheets and design tokens used by the editor UI.

## Engine

- [Engine Architecture](Engine-Architecture) - assemblies, the editor/player loops and frame data flow.
- [DivisionMath and DivisionCompute](DivisionMath-and-DivisionCompute) - the shared math library and the C#-to-HLSL compute runtime.
- [Scripting](Scripting) - runtime Roslyn compilation, components, systems and hot reload.
- [Input and Player](Input-and-Player) - the input API, editor camera and the standalone player.
- [Audio](Audio) - OpenAL playback, 3D audio and spectrum analysis.

## Scene

- [SDF Modeling](SDF-Modeling) - primitives, fractals, transforms and how objects combine.
- [Materials and Textures](Materials-and-Textures) - `SDFMaterial`, texture maps and the texture pipeline.
- [Animation Curves](Animation-Curves) - the `Curve` type, the curve inspector and colour-correction curves.
- [Lighting and Environment](Lighting-and-Environment) - lights, shadows, sky, fog settings and the `Environment` component.
- [Cameras and Post Processing](Cameras-and-Post-Processing) - camera settings, anti-aliasing, denoising and the post chain.
- [Custom Post-Process Effects](Custom-Post-Process-Effects) - project-supplied post effects as shader + component pairs.
- [Area Lights](Area-Lights) - spherical and rectangular emitters and their soft shadows.
- [Terrain System](Terrain-System) - height-field terrain, erosion, quadtree streaming, layered material and grass.

## Rendering

- [Rendering Pipeline](Rendering-Pipeline) - the compute passes, targets and frame flow.
- [Reflection and Refraction Denoising](Reflection-and-Refraction-Denoising) - the unified denoiser and temporal accumulation.
- [Cone-Traced Supersampling](Cone-Traced-Supersampling) - the SDF-specific anti-aliasing path.
- [Voxel SDF Rendering](Voxel-SDF-Rendering) - the world-stable voxel clipmap preview path.
- [Realtime Cached Reflections](Realtime-Cached-Reflections) - a design note for cached rough reflections (not implemented).

## API

- [API Overview](API-Overview) - assemblies, namespaces and conventions.
- [ECS API](ECS-API) - `World`, entities, components, queries, systems and play mode.
- [Components API](Components-API) - `IComponent`, field attributes, asset references and custom components.
- [Rendering API](Rendering-API) - `RenderPipeline`, SDF data transfer objects, textures and custom compute shaders.
- [Node Graph API](Node-Graph-API) - nodes, ports, graphs, registry and editor view models.
- [Projects and Scripting API](Projects-and-Scripting-API) - projects, assets, Roslyn compilation and hot reload.
- [Runtime Services API](Runtime-Services-API) - input, audio, settings, time and logging.

## Project

- [Main README](https://github.com/NorthRocStudios/DivisionEngine) - overview, screenshots and build instructions.
- [License](License) - MIT terms, the MPL-2.0 terrain exception and third-party notices.
- [Source repository](https://github.com/NorthRocStudios/DivisionEngine)
