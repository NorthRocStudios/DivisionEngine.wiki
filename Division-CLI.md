The editor executable doubles as a headless tool. `--cli` must be the first argument; it attaches to the launching console, runs one command and exits without opening the editor UI.

```bash
DivisionEngine.Editor.exe --cli <command> [options]
DivisionEngine.Editor.exe --cli help
DivisionEngine.Editor.exe --cli help shot
```

`--cli help <command>` filters the list by command name, alias, summary or usage line, so a single command's options are discoverable without reading the whole list. `help`, `--help` and `-h` are accepted as the command name.

The command set, aliases and help text come from `CLI/CliCommandCatalog.cs`, which is also read by the console window's command reference. Every command exits 0 on success and 1 on failure; test commands fail their process exit code when a gate does not hold, which makes them usable directly in CI.

## Commands

| Command | Aliases | What it does |
| --- | --- | --- |
| `help` | | Print the command list, or one command's help |
| `info` | | Print runtime, OS and project-loaded state |
| `shot` | | Render one frame of the default scene to a PNG |
| `bench` | | Render frames offscreen and report frame times |
| `compare` | | Compare two PNGs per channel against a tolerance |
| `selftest` | | Serialization, snapshots, undo, matrix and terrain-noise checks |
| `nodetest` | | Node-graph registry, typing, evaluation, cycles and serialization checks |
| `windowtest` | | Dock tree, splits, floating groups, presets and layout persistence checks |
| `shadowtest` | | Render shadow scenes and verify them numerically |
| `arealighttest` | | Area-light correctness against Monte Carlo and CPU references |
| `ctsstest` | | Compare no-AA, CTSS and a supersampled reference |
| `curvetest` | | Animation curve evaluation, tangents, wrap modes and serialization |
| `posttest` | | Lens distortion, chromatic aberration and colour-curve checks |
| `custompost` | | Custom post-process effects end to end, including shader hot reload |
| `denoisetest` | | Denoiser quality, temporal stability and NaN regressions |
| `voxeltest` | | Voxel clipmap stability and streaming regression |
| `assettest` | | Asset moves and drag payloads: GUIDs, metadata, conflicts and cached paths |
| `demotest` | | Built-in DSDF Demo Library validation, graph round-trip and thumbnails |
| `enabledtest` | | `Enabled` component gating for the renderer, lights, camera, audio, terrain and editor chrome |
| `environmentdroptest` | | Environment-window texture drop: material lookup, object-ID picking and undo |
| `geometrytest` | | DSDF format, operator coverage and Geometry Editor round-trip |
| `scripttest` | | Script pipeline end to end, or compile one project's scripts |
| `terrain` | | Terrain tools and tests (see the terrain subcommands) |
| `compute` | | DivisionCompute info, list, compile and selftest |
| `recompile` | `build` | Compile a project's scripts and report diagnostics |
| `diagnostics` | `diag` | Compile a project and list its script diagnostics |
| `count` | | Compile a project and print in-memory log and diagnostic counts |
| `log` | | Open the editor log file or its directory |
| `skyprobe` | | Print the default world's sun and atmosphere values |

## shot

| Option | Default | Meaning |
| --- | --- | --- |
| `--out <file>` | `<cwd>/artifacts/shot.png` | Output path; missing directories are created |
| `--width` / `--height` | 1280 / 720 | Resolution |
| `--sky` | `gradient` | `solid`, `gradient`, `hdri` or `procedural`, parsed case-insensitively; an unknown value is ignored and leaves the scene's sky alone |
| `--pos x,y,z` | default camera | Move the first camera |
| `--look x,y,z` | default camera | Aim the first camera; the vector is normalized and converted to pitch/yaw |
| `--fixed-frame N` | off | Deterministic capture of exactly N frames at a fixed 1/60 s step; must be at least 1 |
| `--seed N` | 12345 | World RNG seed; applied only with `--fixed-frame` |
| `--debug-mode N` | 0 | Shading debug view; see the debug mode table |
| `--voxel` / `--no-voxel` | engine setting | Force the voxel clipmap on or off |
| `--voxel-resolution N` | engine setting (96) | Override clipmap resolution; the editor setting clamps 32–128, the CLI value is passed through unchecked |
| `--ctss` | camera | Force cone-traced supersampling |
| `--no-ctss` | camera | Step CTSS down to FXAA (it does not disable anti-aliasing) |
| `--ctss-coverage F` | camera | Cone radius in pixels; a positive value also forces CTSS |
| `--ctss-debug N` | camera | 1 = edge/sample map, 2 = coverage; forces CTSS |
| `--sample-center` | off | Pixel-centre primary rays for comparisons |
| `--no-checkerboard` | off | Disable half-resolution checkerboard rendering; this also turns on deterministic capture |
| `--spp N` | camera | Primary samples per pixel; 0 keeps the camera value |
| `--denoise-channel N` | 0 | 1 = filtered reflection, 2 = filtered refraction, 3 = base shading |
| `--no-post` | off | Disable the whole post chain (FXAA, denoise, depth of field, bloom and the colour effects); CTSS runs inside the SDF pass and stays on |
| `--no-denoise` / `--no-fxaa` / `--no-temporal` | off | Isolate individual stages |
| `--no-ser` | off | Disable CTSS sub-pixel edge reconstruction |
| `--no-terrain` | off | Remove terrain from the default world |
| `--grass` / `--no-grass` | material | Set `grassEnabled` on every `SDFTerrainMaterial` in the scene |
| `--grid` | off | Draw the editor gridlines over the frame |
| `--grid-plane N` | 0 | 0 = XZ, 1 = XY, 2 = YZ |
| `--reload-shaders` | off | Drop and rebuild shaders halfway through a `--fixed-frame` capture |

`--fixed-frame` sets the deterministic capture flag, seeds the world RNG and disables temporal jitter, so two runs with the same options produce identical pixels. `--no-checkerboard` turns on the same flag without fixing the frame count.

The command prints a pixel-statistics line (`minLum`, `maxLum`, `meanLum`, `nonBlack`, `nan`, `debugMode`). A deterministic run also prints the frame count, elapsed render time, prepared SDF object count and FNV-1a hashes of the uploaded world and object buffers, which is the quickest way to prove that two runs fed the GPU identical scene data.

Two renderer hooks are not listed by `--cli help`: `--effects` applies a fixed blur, vignette, chromatic-aberration, hue and saturation preset, and `--bloom` adds bloom to that preset. `bench` also accepts `--sky procedural`, which is the only value it honours.

## bench and compare

| `bench` option | Default | Meaning |
| --- | --- | --- |
| `--width` / `--height` | 1280 / 720 | Resolution |
| `--frames` | 120 | Measured frames; must be positive |
| `--warmup` | 10 | Unmeasured warmup frames |
| `--move N` | 0 | Translate the camera N units per frame |
| `--voxel` / `--no-voxel` | engine setting | Force the voxel path |
| `--voxel-resolution N` | engine setting | Override clipmap resolution |

`bench` prints one JSON line with `width`, `height`, `frames`, `move`, `avgMs`, `medianMs`, `p95Ms` and `fps`. `--sky procedural` is honoured; any other `--sky` value is ignored. It also accepts the shared test-render switches documented under `shot` (`--ctss*`, `--sample-center`, `--spp`, `--denoise-channel`, `--no-post`, `--no-denoise`, `--no-fxaa`, `--no-temporal`, `--no-ser`, `--effects`, `--bloom`).

| `compare` option | Default | Meaning |
| --- | --- | --- |
| `--a <golden.png>` | required | Reference image |
| `--b <candidate.png>` | required | Image under test |
| `--tolerance N` | 2 | Maximum allowed per-channel difference in 8-bit LSBs |
| `--diff <file>` | off | Write an amplified difference image |

`compare` prints a JSON summary (`golden`, `candidate`, `width`, `height`, `tolerance`, `maxDiff`, `badPixels`, `over8`, `over32`, `meanDiff`, `totalPixels`) and exits 1 when any pixel exceeds the tolerance. Both images must have the same size.

```bash
# Frame times, optionally with camera motion
DivisionEngine.Editor.exe --cli bench --width 1280 --height 720 --frames 120 --warmup 10
DivisionEngine.Editor.exe --cli bench --move 0.4 --frames 60 --voxel

# Golden-image gate: exit 1 when any pixel differs by more than 2 LSBs
DivisionEngine.Editor.exe --cli compare --a golden.png --b shot.png --tolerance 2
DivisionEngine.Editor.exe --cli compare --a golden.png --b shot.png --diff diff.png
```

## Test suites

| Command | Options | Checks |
| --- | --- | --- |
| `selftest` | | Locale-independent serialization, world snapshots, undo, matrix accessors, terrain noise |
| `nodetest` | | Node registry, typed ports, evaluation, cycle rejection, graph serialization |
| `windowtest` | | 42 dock-layout checks: splits, tab moves, empty-group collapse, floating groups, JSON round-trips, legacy conversion, built-in presets, custom layouts, drop geometry |
| `shadowtest` | `--scene soft\|colored\|point`, `--caustics`, `--softstyle`, `--hard`, `--no-ao`, `--no-glass`, `--noshadow`, `--debug-shadow`, `--width`, `--height`, `--out` | Soft, colored-glass and point-light shadow correctness; caustics comparison |
| `arealighttest` | `--scene all\|sphere\|rect\|mix\|demo`, `--width`, `--height`, `--out-dir`, `--samples`, `--denoise 0\|1` (demo only) | Sphere/rectangle lights against analytic and Monte Carlo references; light-rig additivity |
| `ctsstest` | `--width`, `--height`, `--fixed-frame`, `--out <dir>`, `--no-ser` | Edge coverage and error reduction against a supersampled reference; fails when CTSS changes under 0.2% of pixels, reduces changed-pixel error by under 5%, reduces whole-edge-mask error by under 1.2%, or produces a non-finite pixel |
| `curvetest` | `--ui`, `--out <file>` | Curve evaluation, tangents, wrap modes and serialization; `--ui` renders the inspector field to `artifacts/curve-field.png` |
| `posttest` | `--width`, `--height`, `--out <dir>`, `--ui` | Lens distortion, chromatic aberration and colour curves; PNGs under `artifacts/post-work` |
| `custompost` | `--width`, `--height` | Project-defined post effects end to end: registry discovery, effect order, shader hot reload, serialization and recovery from a broken shader; PNGs under `artifacts/custom-post` |
| `denoisetest` | `--width`, `--height`, `--fixed-frame`, `--spp`, `--reference-spp`, `--glass-cutoff`, `--rough-cutoff`, `--rough-sphere`, `--no-temporal`, `--motion`, `--out <dir>`, `--no-gates`, `--nan-test`, `--donut-test` | RMSE, frost, temporal stability, NaN and black-hole regressions |
| `voxeltest` | `--width`, `--height`, `--resolution` (32–128) | Static/sub-cell stability, cell-boundary streaming, edits, teleport recovery |
| `assettest` | | 24 checks: drag payload round-trip, type-filter compatibility, export staging, import naming, import settings on disk, moves that keep GUIDs and cached instances, conflict/outside-Assets rejection, rename of textures/audio/scripts and folders, metadata after a project reopen |
| `demotest` | `--out <dir>` (default `artifacts/dsdf-demo`), `--size N` (default 256) | Demo Library validation, graph round-trip and thumbnails; writes one PNG per model |
| `enabledtest` | `--ui`, `--render`, `--out <dir>` (default `artifacts/enabled`) | `Enabled` defaults/serialization/snapshot, geometry, lights, camera, scene components and terrain gating, audio stop/resume, and optionally the editor toggles (`--ui`) and a GPU draw check (`--render`) |
| `environmentdroptest` | | Texture-drop target resolution, terrain-material preference, object-ID buffer indexing, undo of the assignment |
| `geometrytest` | | DSDF format/operator coverage and Geometry Editor round-trip; writes the round-tripped frog under `artifacts/geometry-editor` |
| `scripttest` | `--out <dir>` (default `artifacts/script-pipeline`), `--project <dir>` | Script pipeline end to end (manifest, player/editor compilation, load context, reload); `--project` imports an existing project's `.cs` files instead of the generated suite |

Render-producing test commands write PNGs under the `--out` path (a directory for the suites, a single file for `curvetest`). `denoisetest --no-gates` captures images without failing the run. Every test command exits 1 when a check fails.

## Project commands

These compile a real project through the same Roslyn pipeline the editor uses, so their diagnostics match the compile status shown in the Systems window and the Console.

| Command | Options | Output |
| --- | --- | --- |
| `recompile` (`build`) | `--project <dir>` (default current directory), `--verbose` | Script/error/warning counts, each diagnostic with file, line and column, and a JSON summary; exits 1 when compilation fails |
| `diagnostics` (`diag`) | `--project <dir>`, `--verbose` | The same compile with the diagnostic list and an error/warning summary |
| `count` | `--project <dir>`, `--verbose` | `Logs: N \| Diagnostics: M` plus JSON with logs, diagnostics, errors, warnings and script count |
| `log` | `open` \| `dir` | Opens the newest `Editor_*.log` in `%LocalAppData%\DivisionEngine\Logs`, or that directory |

`--project` also accepts a path to a `.divp` file. `--verbose` includes `Info`-severity diagnostics, which are hidden by default. A directory without a `.divp` file is rejected with a message rather than an empty compile.

## Terrain and compute subcommands

```bash
DivisionEngine.Editor.exe --cli terrain image --out terrain-images
DivisionEngine.Editor.exe --cli terrain preview --out terrain.png --grid 1024
DivisionEngine.Editor.exe --cli terrain unit
DivisionEngine.Editor.exe --cli terrain gputest --chunk 64
DivisionEngine.Editor.exe --cli terrain bench --chunk 96 --iterations 10
DivisionEngine.Editor.exe --cli terrain shot --fixed-frame 3 --out terrain-fixed.png
DivisionEngine.Editor.exe --cli terrain shot --infinite --levels 4 --fixed-frame 3 --out terrain-infinite.png
DivisionEngine.Editor.exe --cli terrain textures --out terrain-textures
DivisionEngine.Editor.exe --cli terrain grass --out terrain-grass

DivisionEngine.Editor.exe --cli compute info
DivisionEngine.Editor.exe --cli compute list --filter SDF
DivisionEngine.Editor.exe --cli compute compile --filter SDF --print-hlsl
DivisionEngine.Editor.exe --cli compute selftest --iterations 20 --out compute-probes
```

| `terrain` subcommand | What it does |
| --- | --- |
| `image` | CPU height/ridge/erosion/shaded reference images |
| `bench` | Benchmark CPU chunk baking (`--chunk`, `--iterations`) |
| `unit` | Height-field, interpolation, seam and quadtree checks |
| `gputest` | Compare the GPU bake shader against the CPU bake (`--chunk`) |
| `preview` | Ray-march the CPU height field into a reference render (`--out`, `--grid`, terrain shape options) |
| `shot` | Dedicated eroded-terrain scene with material layers, glass, grass, infinite streaming and diagnostics |
| `textures` | Textured ground/cliff/snow layers, verified numerically |
| `glass` | Refractive object in front of the terrain transmits the terrain instead of rendering it black |
| `grass` | CPU grass field checks, then a ground-level render with and without blades (coverage, wind, masks, reference march) |
| `stream` | Stream an infinite terrain on the GPU and check the result |
| `project` | Render a project's own terrain (`--project <dir>` is required) to a PNG |
| `default` | Render the untouched default world |

`--cli terrain help` and `--cli compute help` print the complete option lists. `terrain shot` alone takes the terrain shape, material-layer, glass, grass, infinite-streaming and render switches; the examples above are the common subset.

`compute` subcommands are `info`, `list`, `compile` and `selftest`. `list` accepts `--filter`; `compile` accepts `--filter`, `--hlsl <dir>`, `--cache-dir <dir>`, `--print-hlsl`, `--verbose`, `--translate-only`, `--skip-opt` and `--opt1`/`--opt2`/`--opt3`; `selftest` accepts `--iterations` and `--out`. Compiled bytecode is cached under `%LocalAppData%\DivisionEngine\ShaderCache`; set `DIVISION_DISABLE_SHADER_CACHE=1` to always recompile.

## Debug modes

`--debug-mode` accepts 0–18. The value is passed to the shader as an integer, so modes past the `RenderPipeline.DebugMode` enum still work. Any non-zero mode replaces the colour target and skips the post chain.

| Value | View |
| --- | --- |
| 0 | Shaded |
| 1 | Depth |
| 2 | World normals |
| 3 | Object ID |
| 4 | Ray steps |
| 5 | Shadows |
| 6 | BRDF |
| 7 | Specular |
| 8 | Diffuse |
| 9 | Mip level estimate |
| 10 | Clipmap LOD levels; only the voxel path has a branch, the exact SDF path falls through to shaded output |
| 11 | Per-pixel roughness |
| 12 | Material flags (R = reflection, G = refraction, B = reflection traced) |
| 13 | Reflection cutoff mask (white = approximated, green = ray traced) |
| 14 | Terrain layer weights (R = ground, G = cliff, B = snow) |
| 15 | Terrain masks (R = steepness, G = altitude, B = normal.y) |
| 16 | Refraction diagnostics (R = path length, G = transmitted luminance, B = valid sample fraction) |
| 17 | Grass mask (1 = blade, 0.5 = terrain, 0 = sky) |
| 18 | Grass placement (R = density, G = blade height fraction) |

## Shader cache and environment

The first run compiles the SDF shader, which can take minutes. Compiled bytecode is cached in `%LocalAppData%\DivisionEngine\ShaderCache`.

| Variable | Effect |
| --- | --- |
| `DIVISION_DISABLE_SHADER_CACHE=1` | Recompile every shader instead of reading the cache |
| `DIVISION_SDF_SHADER_OD=1` | Keep the fast unoptimized SDF variant and skip the background optimized compile |
| `DIVISION_SDF_SHADER_OPT=1` | Build the optimized SDF variant directly instead of the fast variant plus background pass |
| `DIVISION_VOXEL_SHADER_SKIP_OPT=1` | Compile the voxel shader without optimization (much faster, not for timing) |
| `DIVISION_SHADER_HLSL_OVERRIDE=Type=path[;Type=path]` | Render with a previously dumped HLSL file; `compute compile --hlsl <dir>` writes compatible files |
| `DIVISION_LOG_PRESENT=1` | Log what the OpenGL surface actually contains |
| `DIVISION_DEMO_LIBRARY_PATH=<dir>` | Load the Demo Library from another folder (see [Projects and Assets](Projects-and-Assets)) |
| `DIVISION_EDITOR_AA=ctss\|fxaa\|none` | Force the editor camera's anti-aliasing mode at startup |

A cold cache prints a warning before rendering so a headless run does not look hung.

## Editor startup option

The editor itself accepts one option outside `--cli`:

```bash
DivisionEngine.Editor.exe --project "C:\Projects\MyGame"
```

`--project` opens that project after the main window is ready. The directory must contain a `.divp` file. The option must be last, and the remaining arguments are rejoined with spaces, so an unquoted path containing spaces still works.

## CI pattern

```bash
DivisionEngine.Editor.exe --cli selftest
DivisionEngine.Editor.exe --cli nodetest
DivisionEngine.Editor.exe --cli windowtest
DivisionEngine.Editor.exe --cli assettest
DivisionEngine.Editor.exe --cli scripttest
DivisionEngine.Editor.exe --cli shot --fixed-frame 8 --out artifacts/golden.png
DivisionEngine.Editor.exe --cli compare --a artifacts/golden.png --b artifacts/candidate.png --tolerance 2
```

Keep the golden PNGs with the test assets and compare in 8-bit LSBs; the deterministic capture path removes checkerboard and RNG variation so the diff reflects renderer changes rather than frame timing.
