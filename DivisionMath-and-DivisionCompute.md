Two packages sit underneath the engine's rendering and math:

- **DivisionMath** (`NorthRoc.DivisionMath`) - HLSL-shaped vector, matrix and `math` types that work on both CPU and GPU.
- **DivisionCompute** (`NorthRoc.DivisionCompute`) - translates C# `[Shader]` structs to HLSL, compiles them with D3DCompile and dispatches them through Direct3D 11.

Both are separate open-source projects and are also consumed by the engine itself.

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

- `Quaternion` (`Identity`, `CreateFromAxisAngle`, `CreateFromYawPitchRoll`, `Multiply`, rotation helpers).
- `Math` extras (`Deg2Rad`, `Rad2Deg`, rounding, interpolation).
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
    public float Scale; // uniform in the constant buffer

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
| `[Kernel(x, y, z)]` | method | Dispatch entry point, emitted as `[numthreads(x,y,z)]`; method returns `void` and takes `uint3 id` |
| `[ShaderResource]` | field | GPU resource (UAV/SRV) in declaration order |

Plain fields become uniforms in a constant buffer; `[ShaderResource]` fields become GPU resources. Resource slots follow declaration order, so the C# struct and the dispatched shader stay in sync without manual register annotations.

### Resource types

`DivisionEngine.Graphics` provides the HLSL-shaped resources:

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

`DivisionComputeContext` exposes `Device`, `Context`, `Compiler`, `CreateShader`, `CompileShader`, `CreateBuffer`, `CreateRWBuffer`, `CreateStructuredBuffer`, `CreateRWStructuredBuffer`, `CreateTexture2D`, `CreateRWTexture2D`, `CreateTexture3D`, `CreateRWTexture3D`, `GetResourceLayout`, `CheckDeviceLost` and `DeviceLost`.

`DivisionShader` exposes `FindKernel`, `Dispatch`, `Dispatch2D`, `SetFloat`, `SetInt`, `SetUInt`, `SetBool`, the vector setters, `SetUav`, `SetSrv`, `SetConstantBuffer`, `EnableUniforms`, `SetResourceLayout` and `GetUniformData`.

### Translation and compilation

1. DivisionCompute reads the shader struct's C# source (tracked by `[Shader]`).
2. It translates the kernel body to HLSL, renaming C# members to HLSL types, uniforms and resources.
3. D3DCompile compiles the HLSL to shader model 5.0 bytecode.
4. The engine's `DivisionShaderCompiler` caches bytecode on disk under `%LocalAppData%\DivisionEngine\ShaderCache`, keyed by assembly version, shader name, kernel and flags.

Shader compile errors surface in the editor Console as diagnostics; `--cli compute compile` prints HLSL and verbose output.

### Rules that matter

- A `[Kernel]` method must return `void` and take a single `uint3`.
- **Do not put `bool` in a structured-buffer DTO**; use `int`. `bool2` is rejected because C# and HLSL disagree on its size.
- Structured buffers use natural packed alignment on both sides; design DTOs with explicit int/float fields.
- `[ShaderResource]` slot order is declaration order; do not reorder fields without updating dispatch code.
- Shader source paths are captured at compile time; moving a `.cs` file can break translation until the attribute is updated or the file is rebuilt.
- A shader is not automatically added to the scene pipeline. The engine's SDF, denoise and post shaders are internal; custom shaders are dispatched by your own systems through `RenderPipeline.Context`.

### Tooling

```bash
DivisionEngine.Editor.exe --cli compute list
DivisionEngine.Editor.exe --cli compute info
DivisionEngine.Editor.exe --cli compute compile --filter SDF --print-hlsl
DivisionEngine.Editor.exe --cli compute selftest
```

`compute compile` supports `--filter`, `--hlsl`, `--print-hlsl`, `--verbose`, `--translate-only`, `--skip-opt`, `--opt1/2/3`, `--iterations` and `--out`. `compute selftest` validates structured-buffer layouts with GPU probes. **Edit → Reload All Shaders** (or `RenderPipeline.ReloadShaders()`) drops cached shaders and rebuilds them.

## Limits

- DivisionCompute targets Direct3D 11 on Windows. There is no Vulkan/Metal backend.
- Compute only: no vertex/pixel shader authoring through `[Shader]`; the engine uses a fixed OpenGL presentation shader.
- No reflection-based material or post-effect registration; extending the scene pipeline requires engine changes.
- Shader model 5.0 capabilities only.
- DivisionMath is a struct math library; it does not provide scene-graph, container or SIMD job types.

## Source and packages

- DivisionMath: `https://github.com/NorthRocStudios/DivisionMath`
- DivisionCompute: `https://github.com/NorthRocStudios/DivisionCompute`

The engine prefers a sibling `DivisionTranslate/DivisionCompute` checkout when present and falls back to the NuGet packages, so shader compiler changes can be tested without publishing.
