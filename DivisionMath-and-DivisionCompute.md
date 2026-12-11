Two packages sit underneath the engine's rendering and math:

- **DivisionMath** (`NorthRoc.DivisionMath`) - HLSL-shaped vector, matrix and `math` types that work on both CPU and GPU.
- **DivisionCompute** (`NorthRoc.DivisionCompute`) - translates C# `[Shader]` structs to HLSL, compiles them with D3DCompiler and dispatches them through Direct3D 11.

Both are separate open-source projects and are also consumed by the engine itself; the engine project files reference `NorthRoc.DivisionMath` 0.3.1 and `NorthRoc.DivisionCompute` 0.5.1. When a sibling `DivisionTranslate/DivisionCompute` checkout exists next to the engine repository, the engine references it instead of the NuGet package, so compiler changes can be tested without publishing.

## DivisionMath

DivisionMath lives in the `DivisionEngine.MathLib` namespace and mirrors HLSL:

| Area | Types |
| --- | --- |
| Vectors | `float2/3/4`, `int2/3/4`, `uint2/3/4`, `bool2/3/4` |
| Matrices | `float2x2`, `float2x3`, … `float4x4` |
| Intrinsics | static `math` class: `clamp`, `saturate`, `lerp`, `length`, `normalize`, `dot`, `cross`, `reflect`, `rcp`, `rsqrt`, `mad`, `fma`, `step`, `smoothstep`, `modf`, `abs`, `sign`, trig, exponential and packing helpers |
| Constants | `math.PI`, `math.Tau`, `math.E`, `math.Deg2Rad`, `math.Rad2Deg` |

Vectors support HLSL-style swizzles (`.xyz`, `.rgb`, `.xz`, …), component assignment and the usual arithmetic operators. Matrices support indexing and multiplication. The same expressions compile in CPU code and in a `[Shader]` struct, which is why shader code can be written as ordinary C#.

The engine's core project globally aliases the HLSL names (`float3`, `float4x4`, …) so engine source can omit `using DivisionEngine.MathLib`. **Project scripts do not inherit those aliases**: add `using DivisionEngine.MathLib;` and write `float3` normally.

Engine-side helpers that are not part of DivisionMath live in `DivisionEngine.MathUtilities`:

- `Quaternion` (`Identity`, `CreateFromAxisAngle`, `CreateFromYawPitchRoll`, `Multiply`, rotation helpers, `ToEulerAngles`).
- `Math` extras (`Deg2Rad`, `Rad2Deg`, rounding, interpolation).
- `Curve` keyed animation curves (see [Animation Curves](Animation-Curves)).
- `ColorPalette` named colors (`White`, `Silver`, `Cyan`, `Gold`, …).
- `Random` with `Seed`, `NextFloat`, `NextInt`.
- Vector/color extension methods (`Add`, `Subtract`, `Multiply`, `Divide`, `RotateVector`, `Length`).

```csharp
using DivisionEngine.MathLib;
using DivisionEngine.MathUtilities;

float3 direction = transform.Forward;
float3 color = math.lerp(ColorPalette.Black, ColorPalette.Orange, math.saturate(t));
float4 yaw = Quaternion.CreateFromAxisAngle(new float3(0, 1, 0), math.Deg2Rad * 45f);
float4 rotation = Quaternion.Multiply(yaw, transform.rotation).Normalize();
```

DivisionMath is a value-type library; vectors and matrices are structs and are passed by value. Avoid allocating arrays per frame in hot paths; keep values in fields and components.

## DivisionCompute

DivisionCompute compiles a struct to a compute shader:

```csharp
using DivisionEngine;
using DivisionEngine.Graphics;

[Shader]
public struct FillShader
{
    [ShaderResource] public RWBuffer<float> Output;
    public float Scale; // uniform in the DivisionParams constant buffer

    [Kernel(8, 8, 1)]
    public void Execute(uint3 id)
    {
        Output[id.x] = id.x * Scale;
    }
}
```

| Attribute | Applies to | Meaning |
| --- | --- | --- |
| `[Shader]` | struct | Marks the struct as a shader; captures the source file path for translation |
| `[Shader("path")]` | struct | Explicit source path when the file moves |
| `[Shader(GenerateDescriptor = false)]` | struct | Always translate at runtime; skip the build-time source generator |
| `[Kernel(x, y, z)]` | method | Dispatch entry point, emitted as `[numthreads(x,y,z)]`; method returns `void` and takes `uint3 id` |
| `[ShaderResource]` | field | GPU resource (UAV/SRV) in declaration order (UAVs from `u0`, SRVs from `t0`) |

Plain fields become uniforms in `cbuffer DivisionParams : register(b0)`; `[ShaderResource]` fields become GPU resources. Resource slots follow declaration order, so the C# struct and the dispatched shader stay in sync without manual register annotations.

### Build-time generation

Referencing `NorthRoc.DivisionCompute` also brings a small Roslyn source generator. For every `[Shader]` struct it runs the same translator during `dotnet build` and bakes a descriptor into the assembly: the generated HLSL, kernel names, resource layout, packed uniform layout, source file path and a normalized SHA-256 of the source. At startup the descriptor is used directly, so ordinary startup does no Roslyn parsing or field reflection.

The generator is an optimization, never a requirement. Runtime translation still handles:

| Situation | Behavior |
| --- | --- |
| No descriptor for the type | Roslyn translation |
| Source file changed since the build | Roslyn translation (the stale descriptor is detected by source hash) |
| `DIVISION_FORCE_RUNTIME_TRANSLATION=1` or `DivisionShaderCompiler.PreferGeneratedDescriptors = false` | Roslyn translation for every shader |
| `[Shader(GenerateDescriptor = false)]` | That shader is always translated at runtime |
| `DIVISION_DISABLE_SOURCE_CHANGE_DETECTION=1` | Trust the descriptor even after the source changed |

Because the descriptor records a source hash computed with normalized line endings and no BOM, editing a shader file makes hot reload translate the edited source, and a deployed build with no source file trusts the descriptor. Translation errors become build errors: `DIVSGEN001` reports a shader the translator rejects and `DIVSGEN002` reports a `[Shader]` struct with no `[Kernel]` method.

### Resource types

`DivisionEngine.Graphics` provides the HLSL-shaped resources, and the same objects are used in shader fields and on the CPU for allocation and readback:

- `StructuredBuffer<T>`, `RWStructuredBuffer<T>`
- `Buffer<T>`, `RWBuffer<T>`
- `Texture2D<T>`, `RWTexture2D<T>`
- `Texture3D<T>`, `RWTexture3D<T>`

Create them from a `DivisionComputeContext`:

```csharp
DivisionComputeContext context = RenderPipeline.Instance!.Context!;
using DivisionShader shader = context.CompileShader(typeof(FillShader));
using RWBuffer<float> output = context.CreateRWBuffer<float>(1024);

shader.SetFloat("Scale", 2f);
shader.SetUav("Output", output);
shader.Dispatch(shader.FindKernel("Execute"), 128, 1, 1);
```

`DivisionComputeContext` exposes `Device`, `Context`, `Compiler`, `CreateShader`, `CompileShader`, `CreateBuffer`, `CreateRWBuffer`, `CreateStructuredBuffer`, `CreateRWStructuredBuffer`, `CreateTexture2D`, `CreateRWTexture2D`, `CreateTexture3D`, `CreateRWTexture3D`, `GetResourceLayout`, `CheckDeviceLost`, `IsDeviceLost` and `DeviceLost`.

`DivisionShader` exposes `FindKernel`, `Dispatch`, `Dispatch2D`, `SetFloat`, `SetInt`, `SetUInt`, `SetBool`, `SetVector` (float/int/uint 2–4 component vectors), the typed binders (`SetStructuredBuffer`, `SetRWStructuredBuffer`, `SetTexture2D`, `SetRWTexture2D`, `SetTexture3D`, `SetRWTexture3D`, `SetBuffer`, `SetRWBuffer`), the raw binders (`SetUav`, `SetSrv`, `SetConstantBuffer`), `UniformNames`, `HasUniforms`, `EnableUniforms`, `SetResourceLayout`, `GetUniformData`, `GetThreadGroupSize` and `ResourceLayout`.

`RWStructuredBuffer<T>` and the RW texture types expose both their UAV and an SRV, so a later pass can read what an earlier dispatch wrote. `Dispatch` unbinds resources afterwards, which makes an immediate `GetData` readback safe.

### Element layout rules

Structured-buffer element types must be unmanaged sequential structs whose C# layout matches HLSL. Supported fields are `float`, `double`, `int`, `uint`, DivisionMath vectors, int/uint-backed enums and nested structs of the same fields. The translator rejects `bool` and `char` (C# and HLSL sizes differ), matrices, arrays, strings, reference types, properties and explicit/packed layouts instead of uploading a buffer with the wrong stride.

### Translation and compilation

1. The build-time generator (or the runtime translator, for changed or ungenerated shaders) reads the shader struct's C# source and emits HLSL.
2. D3DCompiler compiles the HLSL to shader model 5.0 bytecode. Each kernel of a multi-kernel struct is compiled as its own entry point, in parallel.
3. `DivisionShaderCompiler` caches bytecode on disk under `%LocalAppData%\DivisionEngine\ShaderCache`, keyed by a SHA-256 over the HLSL, entry point, profile and compiler flags, so editing a shader invalidates its entry automatically.

Shader compile errors surface in the editor Console as diagnostics; `--cli compute compile` prints HLSL and verbose output.

### Rules that matter

- A `[Kernel]` method must return `void` and take a single `uint3`.
- **Do not put `bool` in a structured-buffer DTO**; use `int`. `bool2` is rejected because C# and HLSL disagree on its size.
- Structured buffers use natural packed alignment on both sides; design DTOs with explicit int/float fields.
- `[ShaderResource]` slot order is declaration order. The translator emits explicit `register(tN/uN)` declarations, so one struct can declare several kernels with different resource sets.
- Shader source paths are captured at compile time; moving a `.cs` file can break translation until the attribute is updated or the file is rebuilt.
- A shader is not automatically added to the scene pipeline. The engine's SDF, denoise and post shaders are internal; custom shaders are dispatched by your own systems through `RenderPipeline.Context`. Project image effects should use the [Custom Post-Process Effects](Custom-Post-Process-Effects) contract, which the post chain runs for you.
- Build-host note: the generator targets `net10.0`, so a compiler host running on .NET Framework silently falls back to runtime translation. The result is correct, just slower on startup.

### Tooling

```bash
DivisionEngine.Editor.exe --cli compute list
DivisionEngine.Editor.exe --cli compute info
DivisionEngine.Editor.exe --cli compute compile --filter SDF --print-hlsl
DivisionEngine.Editor.exe --cli compute compile --hlsl dumps
DivisionEngine.Editor.exe --cli compute selftest
```

`compute compile` supports `--filter`, `--hlsl <dir>`, `--cache-dir <dir>`, `--print-hlsl`, `--verbose`, `--translate-only`, `--skip-opt`, `--opt1/2/3` and `--iterations`. `compute selftest` validates structured-buffer layouts with GPU probes. **Edit → Reload All Shaders** (or `RenderPipeline.ReloadShaders()`) drops cached shaders and rebuilds them; `DIVISION_DISABLE_SHADER_CACHE=1` disables the bytecode cache entirely.

## Limits

- DivisionCompute targets Direct3D 11 on Windows. The translator is backend-agnostic in principle, but there is no Vulkan/Metal backend and D3D11 consumes DXBC, so shader model 5.x is the ceiling.
- Compute only: no vertex/pixel shader authoring through `[Shader]`; the engine uses a fixed OpenGL presentation shader.
- No reflection-based material or post-effect registration; image effects use the custom post-process contract, and a new pipeline stage or primitive type requires engine changes.
- DivisionMath is a struct math library; it does not provide scene-graph, container or SIMD job types.

## Source and packages

- DivisionMath: `https://github.com/NorthRocStudios/DivisionMath`
- DivisionCompute: `https://github.com/NorthRocStudios/DivisionCompute`

The DivisionCompute repository's README documents the translator, the generated-descriptor rules and the `TranslatorConsole` verification harness in more detail.
