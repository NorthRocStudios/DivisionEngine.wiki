These are the ambient services a game or tool uses without owning: input, audio, settings, time and logging. Each is static or a singleton system, so it is available from any system or component.

## Input

`DivisionEngine.Input.InputSystem` is a static polling surface filled by the host. The full key/mouse list and host details are on [Input and Player](Input-and-Player).

```csharp
if (InputSystem.IsPressed(KeyCode.Space)) Jump();
float2 look = InputSystem.ConsumeMouseUVDelta();
float wheel = InputSystem.ScrollDelta.y;
```

Statics: `IsPressed(KeyCode)`, `IsMousePressed(MouseCode)`, `IsCtrlPressed()`, `IsAltPressed()`, `IsShiftPressed()`, `MousePosition`, `MouseUV`, `MouseDelta`, `MouseUVDelta`, `ConsumeMouseUVDelta()`, `ScrollDelta` and `WorldViewportFocused`. `InputSystem.Instance` exposes the injection methods used by hosts (`SetKeyDown`/`SetKeyUp`, `SetMouseKeyDown`/`SetMouseKeyUp`, `SetMousePosition`, `SetRelativeMousePosition`, `SetMouseWheel`, `InvokeInputUpdate`, `AccumulateMouseUVDelta`). `WorldViewportFocused` gates gameplay/camera keyboard and mouse-look input; the editor sets it from the 3D viewport's focus state, while the player leaves it true.

## Audio

`DivisionEngine.Audio.AudioEngine` is the low-level playback service; `DivisionEngine.Systems.AudioSystem` is the ECS system that turns `AudioSource`/`AudioListener` components into voices.

```csharp
AudioVoice voice = AudioEngine.Play(clip, volume: 0.8f, loop: true);
AudioVoice spatial = AudioEngine.PlayAt(clip, new float3(3, 1, 0),
    volume: 1f, minDistance: 1f, maxDistance: 40f, rolloff: AudioRolloff.Inverse);

AudioSystem audio = W.GetSystem<AudioSystem>()!;
audio.Play(entityId);
AudioSpectrum? spectrum = audio.GetSpectrum(entityId, fftSize: 2048, bands: 32);
```

| Type | Key members |
| --- | --- |
| `AudioEngine` | `Initialize(bool useNullBackend = false)`, `Shutdown`, `Update`, `CreateVoice`, `Play`, `PlayAt`, `PlayGenerator`, `PlayGeneratorAt`, `StopAll`, `SetListener`, `MasterVolume`, `IsInitialized`, `IsAvailable`, `BackendName`, `ActiveVoiceCount` |
| `AudioVoice` | `Volume`, `Pitch`, `Loop`, `Spatial`, `Position`, `Velocity`, `MinDistance`, `MaxDistance`, `Rolloff`, `Time`, `IsPlaying`, `IsFinished`, `Provider`, `SampleRate`, `Channels`, `Play`, `Stop`, `Pause`, `Update`, `GetSpectrum`, `Finished` |
| `AudioSystem` | `Play(uint)`, `Stop(uint)`, `IsPlaying(uint)`, `GetVoice(uint)`, `GetSpectrum(uint, fftSize, bands)`, `Instance` |
| `AudioSpectrum` | `BandCount`, `Bands`, `Magnitudes`, `FftSize`, `SampleRate`, `Rms`, `Peak`, `LoudnessDb`, `DominantFrequency`, `Bass`, `Mid`, `Treble`, `GetRange`, indexer |
| `IAudioGenerator` | `SampleRate`, `Channels`, `Generate(Span<float>, int frameCount)`, `Reset()` |

`AudioEngine` falls back to a silent backend when OpenAL is unavailable, so calls remain safe on machines without audio devices; `IsAvailable` stays false and voices still advance so `Finished` fires. `AudioSystem` runs at priority 100, keeps one voice per `AudioSource` entity, and treats disabled entities as silent: their voice is stopped, the play-on-awake latch is cleared, and re-enabling lets a play-on-awake source start again. See [Audio](Audio) for components, listener rules, decoding and spectrum analysis.

## Settings

Settings are typed JSON files under `%AppData%\DivisionEngine\<ID>.json`.

| Type | Role |
| --- | --- |
| `ISettings` | `ID`, `Settings` dictionary, `OnLoad`, `OnSave` |
| `BaseSettings` | `Get<T>(key, fallback)`, `Set<T>(key, value)`, `MergeDefaults` |
| `SettingsManager` | `GetSettings<T>()`, `SaveSettings(ISettings)`, `SaveAll()` |

`EngineSettings.Instance` exposes the renderer/runtime settings:

| Group | Properties |
| --- | --- |
| Display | `ResolutionWidth 1920`, `ResolutionHeight 1080`, `Fullscreen false`, `VSync true`, `MaxFPS 0` |
| Rendering | `CheckerboardRendering true`, `VoxelSdfRendering false`, `VoxelGridResolution 96` (clamped 32-128), `VoxelUpdateCellBudget 2000000` (clamped 100000-8000000) |
| Input | `MouseSensitivity 0.5` (clamped 0.01-20) |
| Scripts | `AutoRecompileOnScriptChange true`, `ReloadWorldOnRecompile true` |

`OnLoad` clamps the resolution to at least 640x480 and migrates the old `VoxelSdfRendering` default with a `SettingsVersion` key. `VoxelRenderingChanged` fires when `VoxelSdfRendering` changes. `Set` marks the settings dirty through `SettingsSystem`; saving happens every 120 editor frames while dirty and on application exit.

The editor has its own internal settings classes in `DivisionEngine.Editor.Settings`:

| Type | Contents |
| --- | --- |
| `EditorSettings` | `AutoSave true`, `AutoSaveInterval 120`, `RecentProjects`, `MaxRecentProjects 10`, `ShaderCacheEnabled true`, `PrecompileShadersInBackground true`, `OptimizeSdfShaderInBackground false`, `ShowGridLines false`, `GridPlane 0`, `EditorHandleScale 0.2`, `AddRecentProject`, `ClearRecentProjects` |
| `LayoutSettings` | User-level named layouts (`CustomLayouts`), stored in `%AppData%\DivisionEngine\EditorLayouts.json` and available across projects |

Add your own settings by deriving from `BaseSettings` and calling `SettingsManager.GetSettings<T>()`. `SettingsManager` writes JSON with enum-string conversion; missing keys are filled from a fresh instance by `MergeDefaults()`.

## Time

`DivisionEngine.Systems.TimeSystem` is a read-only clock:

| Member | Meaning |
| --- | --- |
| `Time` / `TimeF` | Seconds accumulated by the render pipeline; continues across world reloads |
| `DeltaTime` / `DeltaTimeF` | Seconds since the previous rendered frame |
| `FrameCount` | Frames rendered in this world; reset in `Awake` |
| `FPS` | Frames per second, recomputed every 20 frames on the next `Render` call |

The renderer advances time on its own loop; systems read it during `Update` or `Render`. Use `DeltaTimeF` for frame-rate-independent movement and `TimeF` for oscillators. `Time` is renderer lifetime, not world lifetime, so a reloaded world does not restart it.

## Logging

`DivisionEngine.Debug` is the shared log sink used by the engine, renderer and scripts:

```csharp
Debug.Info("Loaded");
Debug.Warning("Texture missing");
Debug.Error("Compile failed", exception);
Debug.Log("custom", LogLevel.Info);
```

Members: `Info`, `Warning`, `Error`, `Log`, `Logs`, `OnLogUpdate`, `ClearLogs`, `ClearLog(LogEntry)`, `GetLogFilePath()`, `GetLogDirectory()`, `OpenLogFile()`, `OpenLogDirectory()`, `FileLoggingEnabled`.

Logs also go to `%LocalAppData%\DivisionEngine\Logs`, rotate at 50 MB with five files kept, and keep 5,000 entries in memory. The editor Console shows the same stream with filtering and search.

## Events

Useful subscription points:

| Event | Fires when |
| --- | --- |
| `EngineCore.PlayModeChanged` | Play mode enters, exits or resets |
| `ProjectManager.ProjectLoaded` / `ProjectClosing` / `ProjectClosed` | Project lifecycle |
| `AssetDatabase.FolderChanged` / `AssetsUpdated` | Asset metadata changes |
| `AssetDatabase.AssetMoved` / `AssetRenamed` | An asset file is moved or renamed (the argument is its GUID) |
| `AssetManager.AssetLoadStateChanged` | An asset starts/finishes loading |
| `ScriptCompilationPipeline.ManifestBuilt` / `CompilationStarted` / `CompilationProgress` / `CompilationCompleted` / `ScriptsLoaded` | Script compile lifecycle |
| `TextureSystem.StartedLoadingTextureData` / `UpdatedTextureData` | Texture buffer rebuild |
| `TerrainSystem.UpdatedTerrainData` | Terrain buffer update |
| `EngineSettings.VoxelRenderingChanged` | The voxel SDF rendering toggle changes |
| `SettingsSystem.ApplySettings` | Assigned callback; runs each editor frame while settings are dirty (editor-internal type) |
| `AudioVoice.Finished` | A voice reaches the end |
| `Debug.OnLogUpdate` | A log entry is added |
| `NodeGraph.Changed` | A node, connection or the whole graph changed |

## Example: audio-reactive component

```csharp
using DivisionEngine;
using DivisionEngine.Audio;
using DivisionEngine.Components.Audio;
using DivisionEngine.Components.SDFs;
using DivisionEngine.Systems;

public class PulseWithBass : SystemBase
{
    public override void Update()
    {
        AudioSystem? audio = W.GetSystem<AudioSystem>();
        if (audio is null) return;

        uint? source = null;
        foreach (var (id, _) in W.QueryData<AudioSource>()) { source = id; break; }
        if (source is null) return;

        AudioSpectrum? spectrum = audio.GetSpectrum(source.Value);
        if (spectrum is null) return;

        foreach (var (id, material) in W.QueryData<SDFMaterial>())
            material.reflectance = 1f + spectrum.Bass * 4f;
    }
}
```

## Limits

- `InputSystem` has no rebinding, gamepad or touch API.
- Settings has no general migration framework; a settings class can version keys inside `OnLoad` and clamp or rewrite old values, as `EngineSettings` does for `VoxelSdfRendering`.
- `Debug` logging is synchronous on the calling thread; avoid logging per pixel or per particle.
- Audio analysis is per voice; there is no master-mix spectrum.
- These services are process-wide singletons; they are not scoped per world. In particular, `TimeSystem.Time` is renderer lifetime and is not reset when a world reloads.
