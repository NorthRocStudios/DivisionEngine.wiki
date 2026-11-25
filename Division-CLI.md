The editor executable doubles as a headless tool. `--cli` must be the first argument; it attaches to the launching console, runs one command and exits without opening the editor UI.

```bash
DivisionEngine.Editor.exe --cli <command> [options]
DivisionEngine.Editor.exe --cli help
```

## Commands

| Command | What it does |
| --- | --- |
| `help` | Print the command list and options |
| `info` | Print runtime, OS and project-loaded state |
| `shot` | Render one frame to a PNG |
| `bench` | Render offscreen and report frame times |
| `compare` | Compare two PNGs per channel against a tolerance |
| `selftest` | Serialization, snapshots, undo, matrix and terrain-noise checks |
| `nodetest` | Node-graph registry, typing, evaluation, cycles and serialization checks |
| `windowtest` | Dock layout, splits, floating groups, drop geometry and persistence checks |
| `shadowtest` | Render shadow scenes and verify them numerically |
| `arealighttest` | Area-light correctness against Monte Carlo and CPU references |
| `ctsstest` | Compare no-AA, CTSS and a 4× SSAA reference |
| `denoisetest` | Denoiser quality, temporal stability and NaN regressions |
| `voxeltest` | Voxel clipmap stability and streaming regression |
| `terrain` | Terrain image, preview, unit, GPU-bake, bench and capture subcommands |
| `compute` | DivisionCompute info, list, compile, selftest and HLSL dumps |
| `skyprobe` | Print the default world's sun and atmosphere values |

Test commands exit non-zero when a gate fails, which makes them usable directly in CI.

## shot

| Option | Default | Meaning |
| --- | --- | --- |
| `--out <file>` | `shot.png` | Output path |
| `--width` / `--height` | 1280 / 720 | Resolution |
| `--sky` | `gradient` | `solid`, `gradient`, `hdri` or `procedural` |
| `--pos x,y,z` / `--look x,y,z` | default camera | Place and aim the first camera |
| `--fixed-frame N` | off | Deterministic capture of exactly N frames at 1/60 s |
| `--seed N` | 12345 | Random seed for deterministic capture |
| `--debug-mode N` | 0 | Shading debug view |
| `--voxel` / `--no-voxel` | setting | Force the voxel clipmap on or off |
| `--voxel-resolution N` | setting | Override clipmap resolution (32–128) |
| `--ctss` / `--no-ctss` / `--ctss-coverage F` / `--ctss-debug N` | camera | Force CTSS or adjust it |
| `--sample-center` | off | Pixel-centre primary rays for comparisons |
| `--no-checkerboard` | off | Disable half-resolution checkerboard rendering |
| `--no-post` | off | Disable the whole post chain, including FXAA and denoise |
| `--no-denoise` / `--no-fxaa` / `--no-temporal` | off | Isolate individual stages |
| `--spp N` | camera | Primary samples per pixel |
| `--denoise-channel N` | 0 | 1 = reflection, 2 = refraction, 3 = base |
| `--no-terrain` | off | Remove terrain from the default world |
| `--reload-shaders` | off | Drop and rebuild shaders halfway through a fixed-frame capture |

A deterministic shot also prints scene statistics: luminance range, non-black pixels, NaN count, frame count and hashes of the uploaded world and object data. Two runs with the same seed and options should produce identical pixels and hashes.

## bench and compare

```bash
# Frame times, optionally with camera motion
DivisionEngine.Editor.exe --cli bench --width 1280 --height 720 --frames 120 --warmup 10
DivisionEngine.Editor.exe --cli bench --move 0.4 --frames 60 --voxel

# Golden-image gate: exit 1 when any pixel differs by more than 2 LSBs
DivisionEngine.Editor.exe --cli compare --a golden.png --b shot.png --tolerance 2
DivisionEngine.Editor.exe --cli compare --a golden.png --b shot.png --diff diff.png
```

`bench` prints one JSON line with average, median, p95 and FPS. `compare` prints a JSON summary (`maxDiff`, `badPixels`, `over8`, `over32`, `meanDiff`) and exits 1 on failure.

## Test suites

| Command | Checks |
| --- | --- |
| `selftest` | Locale-independent serialization, world snapshots, undo, matrix accessors, terrain noise |
| `nodetest` | Node registry, typed ports, evaluation, cycle rejection, graph serialization |
| `windowtest` | 23 dock-layout checks: edge splits, tab moves, empty-group collapse, floating groups, JSON round-trips, legacy layout conversion, drop geometry |
| `shadowtest --scene soft\|colored\|point [--caustics]` | Soft, colored-glass and point-light shadow correctness |
| `arealighttest [--scene sphere\|rect\|mix\|demo]` | Sphere/rectangle lights vs analytic and Monte Carlo references |
| `ctsstest` | Edge coverage and error reduction against 4× SSAA |
| `denoisetest` | RMSE, frost, temporal stability, NaN and black-hole regressions |
| `voxeltest` | Static/sub-cell stability, cell-boundary streaming, edits, teleport recovery |
| `terrain unit` / `terrain gputest` / `terrain bench` | Height bounds, Hermite continuity, seams, quadtree slots, GPU/CPU bake agreement |

Quality commands write PNGs to `--out` (a directory for suites). Use `--no-gates` on `denoisetest` to capture images without failing the run.

## Terrain and compute subcommands

```bash
DivisionEngine.Editor.exe --cli terrain image --out terrain-images
DivisionEngine.Editor.exe --cli terrain preview --out terrain.png --grid 1024
DivisionEngine.Editor.exe --cli terrain unit
DivisionEngine.Editor.exe --cli terrain gputest --chunk 64
DivisionEngine.Editor.exe --cli terrain bench --chunk 96
DivisionEngine.Editor.exe --cli terrain shot --fixed-frame 3 --out terrain-fixed.png
DivisionEngine.Editor.exe --cli terrain shot --infinite --fixed-frame 3 --out terrain-infinite.png

DivisionEngine.Editor.exe --cli compute selftest
DivisionEngine.Editor.exe --cli compute list
DivisionEngine.Editor.exe --cli compute compile --filter SDF --print-hlsl
```

`compute` options include `--filter`, `--hlsl`, `--print-hlsl`, `--verbose`, `--translate-only`, `--skip-opt`, `--opt1/2/3`, `--iterations` and `--out`.

## Debug modes

`--debug-mode` accepts 0–13:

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
| 9 | Mip levels |
| 11 | Per-pixel roughness |
| 12 | Material flags |
| 13 | Reflection cutoff mask |

Value 10 is listed in the CLI help as terrain LOD levels, but the current SDF shader has no branch for it.

## Shader cache and environment

The first run compiles the SDF shader, which can take minutes. Compiled bytecode is cached in `%LocalAppData%\DivisionEngine\ShaderCache`.

| Variable | Effect |
| --- | --- |
| `DIVISION_DISABLE_SHADER_CACHE=1` | Recompile every shader |
| `DIVISION_SDF_SHADER_OD=1` | Skip the background optimized SDF compile |
| `DIVISION_LOG_PRESENT=1` | Log what the OpenGL surface actually contains |

A cold cache prints a warning before rendering so a headless run does not look hung.

## CI pattern

```bash
DivisionEngine.Editor.exe --cli selftest
DivisionEngine.Editor.exe --cli nodetest
DivisionEngine.Editor.exe --cli windowtest
DivisionEngine.Editor.exe --cli shot --fixed-frame 8 --out artifacts/golden.png
DivisionEngine.Editor.exe --cli compare --a artifacts/golden.png --b artifacts/candidate.png --tolerance 2
```

Keep the golden PNGs with the test assets and compare in 8-bit LSBs; the deterministic capture path removes checkerboard and RNG variation so the diff reflects renderer changes rather than frame timing.
