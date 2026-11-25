Audio uses an OpenAL backend with a managed mixer, WAV and Ogg Vorbis decoding, 3D attenuation and per-voice FFT analysis. It is driven by ECS components: an `AudioSource` plays a clip, and an `AudioListener` (or the active gameplay camera) defines the ear.

## Components

### AudioSource

| Field | Default | Meaning |
| --- | --- | --- |
| `clip` | none | `AssetRef<AudioAsset>` to play |
| `playOnAwake` | true | Start automatically when the world starts |
| `volume` | 1 | 0–1 |
| `pitch` | 1 | Playback speed and pitch, 0.1–3 |
| `loop` | false | Restart at the end on the clip |
| `mute` | false | Silence without stopping |
| `spatial` | true | Attenuate and pan in 3D; false is 2D |
| `minDistance` | 1 | Full volume inside this distance |
| `maxDistance` | 50 | Attenuation stops here |
| `rolloff` | `Inverse` | `Linear`, `Inverse`, `Exponent` or `None` |

An `AudioSource` needs a `Transform`; the entity's position is the emitter position and its velocity is derived from frame-to-frame movement.

### AudioListener

| Field | Default | Meaning |
| --- | --- | --- |
| `volume` | 1 | Master volume while this listener is active |

The listener position and orientation come from the listener entity's `Transform`.

## Listener selection

`AudioSystem` picks the listener each frame:

1. The first entity with an `AudioListener` component wins.
2. Otherwise it uses the first active camera that is not the editor camera, preferring a camera with a `Player` component.
3. If neither exists, it logs a warning once and leaves 3D audio unpositioned.

This means a camera-only scene still gets sensible 3D audio, and the editor camera never becomes the listener while playing.

## Playback API

`DivisionEngine.Systems.AudioSystem` is the ECS-facing service:

```csharp
AudioSystem audio = W.GetSystem<AudioSystem>()!;

audio.Play(entityId);                       // play now, even if playOnAwake is false
audio.Stop(entityId);
bool playing = audio.IsPlaying(entityId);
AudioVoice? voice = audio.GetVoice(entityId);
AudioSpectrum? spectrum = audio.GetSpectrum(entityId, fftSize: 2048, bands: 32);
```

`AudioSystem` has priority 100, so it runs after gameplay systems have moved transforms. It starts `playOnAwake` sources once, loads clip assets on demand, applies per-frame volume/pitch/position changes, disposes voices for deleted entities, and calls `AudioEngine.Update()`.

For audio outside the ECS, use `DivisionEngine.Audio.AudioEngine` directly:

```csharp
AudioEngine.Initialize();
AudioVoice voice = AudioEngine.Play(clip, volume: 0.8f, loop: true);
AudioVoice positioned = AudioEngine.PlayAt(clip, new float3(4, 1, 0), volume: 1f,
    minDistance: 1f, maxDistance: 30f, rolloff: AudioRolloff.Inverse);
AudioEngine.MasterVolume = 0.7f;
AudioEngine.StopAll();
```

`AudioEngine` exposes `IsInitialized`, `IsAvailable`, `BackendName`, `ActiveVoiceCount`, `CreateVoice`, `PlayGenerator`, `PlayGeneratorAt`, `SetListener`, `Update` and `Shutdown`. `AudioVoice` exposes `Volume`, `Pitch`, `Loop`, `Spatial`, `Position`, `Velocity`, `MinDistance`, `MaxDistance`, `Rolloff`, `Time`, `SampleRate`, `Channels`, `Play`, `Stop`, `Pause`, `Update` and `Finished`.

## Procedural audio

`IAudioGenerator` supplies float samples on demand through an `AudioSourceProvider`. The engine includes a `SineGenerator` and the `AudioEngine.PlayGenerator`/`PlayGeneratorAt` helpers, so tones, drones and custom synthesizers can be played without an asset.

```csharp
public interface IAudioGenerator
{
    int SampleRate { get; }
    int Channels { get; }
    void Generate(Span<float> destination, int frameCount);
    void Reset();
}
```

Custom decoders follow the same pattern through `IAudioDecoder` and `AudioDecoderRegistry.Register`, which inserts a decoder ahead of the built-ins.

## Spectrum analysis

Per-voice analysis is built in:

- `AudioVoice.GetSpectrum(fftSize, bands)` returns an `AudioSpectrum`.
- `AudioSpectrum` exposes `Bands`, `Magnitudes`, `FftSize`, `SampleRate`, `Rms`, `Peak`, `LoudnessDb`, `DominantFrequency`, `Bass`, `Mid`, `Treble`, `GetRange(startFraction, endFraction)`, and an indexer.
- `AudioAnalyzer.Analyze` works on raw interleaved samples; `AudioAnalyzer.AnalyzeClip` analyzes a clip at a time offset.
- The FFT uses a Hann window by default, 2,048 samples and 32 log-spaced bands normalized from -80 dB.

This is what the Fourier analysis feature exposes: drive emissive intensity, shader uniforms or scale animation from `spectrum.Bass` without writing a DSP pipeline.

## Audio assets

WAV and Ogg Vorbis files are decoded into interleaved float clips (`AudioClip`). The asset loader reads the file bytes and asks `AudioDecoderRegistry` for a decoder based on the file extension. MP3 files are recognized as audio assets but have no decoder in this build, so they fail to load.

Clips carry `Name`, `SampleRate`, `Channels`, `Samples`, `FrameCount`, `Duration` and optional loop points. `AudioAsset.Duration` is available before playback once the clip is loaded.

## Diagnostics and lifecycle

- The backend falls back to a silent `NullAudioBackend` if OpenAL cannot initialize, so the editor still runs without an audio device.
- `AudioSystem.Instance` points at the most recently woken world's audio system for editor tooling.
- Voices are disposed when their clip ends, when their entity is destroyed, on `Unload`, and on `AppExit`.
- Changing `AudioListener.volume` updates the master gain; `AudioSource.volume` is per voice.

## Example: a 3D ambience emitter

1. Add an entity with **Audio Source** from the Add menu.
2. Assign a `.wav` or `.ogg` asset to `clip`.
3. Leave `spatial` enabled and set `minDistance`/`maxDistance` to the audible range.
4. Add an entity with **Audio Listener** to the world, or rely on the active gameplay camera.
5. Press Play. `AudioSystem` starts the source, attenuates it by distance and pans it relative to the listener.

For reactive visuals, query `GetSpectrum(entityId)` each frame and feed `Bass`, `Mid`, `Treble` or individual bands into your own components.
